# FPGA Capstone Project

This is a repository centered around my research and learnings from my final year Capstone project.

## Core Goals
1. Be able to take in complete MoldUDP64 packets, parse and filter, risk analyse, log order book, execute, feedback to risk, repeat. Tick-to-trade in `< 1 µs`.
2. Measure accurately the `< 1 µs` process.
3. *(Stretch goal)* Sub-350 ns wire-to-wire using RX-recovered clock domain alignment (removing RX CDC FIFOs) and hardware-timed latency histograms.

Here are a few lines from my Overleaf document where I am collecting information so I can formulate a proposal. These are initial descriptions, and my knowledge is growing daily.

---

## Regarding the Pipeline of the FPGA
The packets are received from the respective exchange, and the data is then parsed and filtered by a single filter. My previous thought was to add a filter for each latter operation, however this leads to unnecessary complexity. From this hardware filter output, only the required parts of data are present.

My initial thought was for this filter to feed directly into the static risk checks and order book in parallel, but I did not initially account for inter-dependencies within each of these processes that require a previous piece of data to proceed (for example, the order book updating before the trade logic evaluates).

Which brings me to my next point: the **latency-bounding branch** is the longest essential pipeline run (in clock cycles) from RX to TX *(distinct from the combinational critical path between adjacent flip-flops, which sets max clock speed)*. With this being the longest run, if there is more than one parallel path, there will be shorter runs. It is imperative that these shorter runs include **Cycle Alignment / Pipeline Balancing**. If my risk takes 4 clock cycles, and my order book to trade takes only 2 cycles, my order book to trade will show up 2 cycles early—therefore 2 cycles of delay flip-flops need to be added to delay it by 2 clocks so both arrive at the commit gate on the same clock edge.

A data bus must also be fed directly into the execute block, delayed by the same cycle depth as the latency-bounding branch to keep in phase, so the execute block knows what to execute on.

Some control systems theory is showing up in my planning, as from the execute block there needs to be a feedback loop back to risk which updates live exposure and future risk. Placing the stateful risk checks right at the commit stage gives a single-cycle feedback loop, ensuring we do not double trade a security on back-to-back messages inside a packed packet, and 100 clocks later ensures we don't trade something else with more money than we are comfortable outlaying.

---

## Multi-Message Ethernet CRC Paradox, Collars and Fault Halt
A standard 1,500-byte Ethernet MTU frame leaves 1,452 bytes of payload after headers, which can pack roughly 38–69+ ITCH messages into a single MoldUDP64 packet. At 10 Gbps, a full packed packet takes ~1,120 ns to finish arriving, which creates two choices:
1. Wait for the entire packet (~1,120 ns) until the final 4 bytes (the Ethernet CRC-32) arrive so we know whether the data is corrupt or not—which blows past our `< 1 µs` target.
2. Start acting cut-through on the first message within ~200–300 ns while the rest of the packet is still streaming in—meaning if the system decides to trade, we cannot shut that trade down if a bad CRC shows up hundreds of nanoseconds later.

To manage this trade-off on the cut-through path, we rely on layered hardware checks:
* **Early header & sanity checks:** Verify the **IPv4 header checksum** (which validates the 20-byte IP header by byte 34, ~27 ns in, though it does not cover the payload), check the MoldUDP64 `Session` ID, and verify that each message's `Message Type` matches its expected `Message Length`. If anything disagrees early, kill the rest of the packet immediately.
* **Hardware value collars:** Reject anomalous or bit-flipped prices in a single clock cycle using pre-loaded static min/max bounds or a power-of-2 bit-shift threshold against the last valid price (e.g., `last_price >> 5` for ~3.1%), avoiding slow division or moving averages.
* **Synchronous sticky fault flag (fail-safe pause):** Because the MAC's `rx_bad_crc` signal only pulses for 1 clock cycle at the end of a corrupted packet, we capture it in a synchronous sticky flip-flop *(not a combinational Verilog latch)* wired into the commit `AND` gate. On a rare CRC error, it locks trading off immediately until software investigates and clears the fault.
* **LUTRAM undo stack (LIFO):** A small on-chip LUTRAM stack (~64 entries deep, storing `{bram_addr, old_data}`) logs every order book write made during the current packet. If the CRC passes at the end, the pointer resets in 1 cycle; if the CRC fails, it rewinds the writes in reverse order to restore clean pre-packet state.

---

## Understanding the Job of an FPGA Engineer in This Use Case
I believe I have now started to understand a few of the fundamental considerations for an HFT FPGA Engineer when designing this system, or the Researcher whose strategy it is. When a packet arrives where Andy wants to buy 100 shares at `$100`, and 50 shares of his order are filled a few microseconds later, we are too late for the 50 shares that already traded—however 50 shares still exist and are up for grabs. When this data is updated in the order book, we can see that the **bid (buy) side** still has 50 shares sitting at `$100`, and once those are sold, the next best bid drops to `$99.98` at however many shares.

---

## Whether to Use UDP or TCP
For outbound order entry, there is the question of whether to use TCP (Transmission Control Protocol) vs UDP (User Datagram Protocol) *(inbound MoldUDP64 market data is already multicast UDP)*. Due to the simplicity of UDP when compared with TCP, I plan to follow through with UDP. A full TCP stack would likely take me an entire year to complete in the first place, and while it does provide a lossless byte stream, there are communication protocols, tracking SYN and ACK handshakes, header sizes are up to 60 bytes compared to UDP which is 8, and the complexity is very high.

---

## Definitions I Have Learnt

### Physical Layer & Networking
* The **Physical Layer (PHY)** is made up of the **Physical Medium Attachment (PMA)**—which contains the **SerDes** (Serialiser/Deserialiser)—and the **Physical Coding Sublayer (PCS)**.
* The **MAC (Media Access Control)** sits at Layer 2 right above the PCS. On TX it takes frame bytes from our logic, prepends the Ethernet preamble/SFD, appends the 4-byte Ethernet CRC-32 checksum, and enforces the inter-frame gap. On RX it strips the preamble, verifies the CRC-32, flags corrupt frames, and hands clean Ethernet frame bytes to our parser.
* The **PMA** generates required clocks and converts data from parallel to serial and vice versa. It supports SGMII, 10GBASE-KR, and up to PCIe Gen4 as well as PMA Direct *(Efinix, AN 063: High-Speed Transceiver Design Guidelines)*.
* The actual rate at which 10 Gbps data is transmitted over the medium after 64b/66b encoding is 10.3125 Gbps:
  $$\frac{10\text{ Gbps} \times 66}{64} = 10.3125\text{ Gbps}$$
* Furthermore, the 10GBASE-R/KR 64-bit interface operates at a clock frequency of:
  $$\frac{10312.5\text{ Mbps}}{66} = 156.25\text{ MHz}$$
* **SFP+** stands for Small Form-factor Pluggable Plus (Enhanced Small Form-factor Pluggable). This is essential for 10 Gbps, as compared to older SFP modules, an SFP+ module shifts signal conditioning and clock recovery onto the host FPGA itself, allowing developers to implement high-speed protocols like 10 Gigabit Ethernet or Xilinx Aurora directly inside the FPGA.
* **GT** stands for Gigabit Transceiver (`GTH` supports up to ~16 Gbps; `GTY` up to ~32 Gbps). For this project, `GTH` (paired with the PCS) essentially takes the 10.3125 Gbps serial stream and converts it into 64-bit words at 156.25 MHz that are readable and can be computed with.

### Clocking, Timing & Signal Integrity
* It is important to consider that in a modern FPGA, many different parts run on different clock frequencies, and ensuring reliable function across **clock domains** (**CDC** — Clock Domain Crossing) is a key consideration.
* **Metastability** occurs when a signal changes during a flip-flop's setup or hold time window around a rising clock edge, leaving the flip-flop in an indeterminate state—neither `0` nor `1`. This single flip-flop can cause flow-on effects through the system and lead to crashes or data corruption.
* **Jitter** comes in two forms worth separating:
  * *Electrical clock jitter:* Picosecond-level wobble on clock edges that eats into timing margin and increases SerDes bit errors.
  * *Latency jitter:* Variance in packet-to-response time—too much means you lose the deterministic nature of your FPGA.
* **Differential pairs** *(to investigate further)* — used on high-speed serial links for noise immunity and avoiding data corruption.

### General Hardware Terms
* **Width** — bit width of a bus or register
* **DDR** — Double Data Rate Memory
* **PCIe** — Peripheral Component Interconnect Express
* **CRC** — Cyclic Redundancy Check
* **BCD** — Binary Coded Decimal
* **RTL** — Register Transfer Level
* **TCP** — Transmission Control Protocol
* **UDP** — User Datagram Protocol
* **NIC** — Network Interface Card
* **CAM** — Content-Addressable Memory
* **BRAM** — Block Random Access Memory
* **SRAM** — Static RAM
* **FSM** — Finite State Machine
* **ITCH** — NASDAQ's ultra-low-latency binary outbound market data protocol
* **PCS** — Physical Coding Sublayer
* **CDC** — Clock Domain Crossing

---

## References

### Industry Docs, Benchmarks & Open-Source IP
* [alexforencich/taxi — AXI, AXI-Stream, Ethernet, and PCIe components in SystemVerilog](https://github.com/alexforencich/taxi)
* [STAC-T0 Report: Exegy nxFramework & nxTCP-UDP-10g-ULL on AMD Alveo UL3524](https://docs.stacresearch.com/AMD240422)
* [AMD UG1399 — How AXI4-Stream Works](https://docs.amd.com/r/en-US/ug1399-vitis-hls/How-AXI4-Stream-Works)
* [AMD UG1399 — Registered AXI4-Stream Interfaces](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Registered-AXI4-Stream-Interfaces)
* [Efinix AN 063 — High-Speed Transceiver Design Guidelines](https://www.efinixinc.com/docs/an063-high-speed-transceiver-design-guidelines-v1.2.pdf)
* [Product Reference Document (Manuals+)](https://manuals.plus/m/2ce8affc153f46d2332bfc184c3174430a5be18157913bdf8a5305d727520369)

### Academic Projects & Papers
* [Columbia CSEE 4840 — Market Data Parser Proposal (2026)](https://www.cs.columbia.edu/~sedwards/classes/2026/4840-spring/proposals/Market-Data-Parser.pdf)
* [MIT 6.111 — Final Project Report (Endrias, 2019)](https://web.mit.edu/6.111/volume2/www/f2019/projects/endrias_Project_Final_Report.pdf)
* [UTS Library — FPGA Based Digital Signal Processor for TIMS](https://search.lib.uts.edu.au/discovery/fulldisplay?docid=alma991007049843205671&context=L&vid=61UTS_INST:61UTS&lang=en&adaptor=Local%20Search%20Engine&query=any,contains,FPGA)

### Architecture Articles, Videos & Discussions
* [Anatomy of an FPGA HFT System: from Photon to Order — JuiYuHung](https://www.juiyuhung.com/posts/fpga-hft-system)
* [FPGA Acceleration in HFT: Architecture and Implementation — Shailesh Nair (Medium)](https://medium.com/@shailamie/fpga-acceleration-in-hft-architecture-and-implementation-68adab59f7af)
* [Inside a Real High-Frequency Trading System | HFT Architecture (YouTube)](https://www.youtube.com/watch?v=iwRaNYa8yTw)
* [r/FPGA — Learning FPGA for HFTs](https://www.reddit.com/r/FPGA/comments/1gm0oqh/learning_fpga_for_hfts/)
* [r/FPGA — Best Tick-to-Trade Latency People Are Operating At in FPGA for HFT](https://www.reddit.com/r/FPGA/comments/1x2klvz/best_tick_to_trade_latency_people_are_operating/)
