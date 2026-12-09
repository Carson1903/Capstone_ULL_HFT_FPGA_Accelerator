# Capstone_ULL_HFT_FPGA_Accelerator
This is a repository centered around my research and learnings from my final year Capstone project.

Core Goals for this project:

1. Be able to take in complete MoldUDP64 packets, parse and filter, risk analyse, log order book, execute, feedback to risk, repeat. Tick-to-trade in <1us.
2. Measure accurately the <1 us process
3. Sub-350 ns wire-to-wire using RX-recovered clock domain alignment (removing RX CDC FIFOs) and hardware-timed latency histograms.

Here are a few lines from my overleaf document where I am collecting information so I can formulate a nice proposal.

These are initial descriptions, my knowledge is growing daily.


Regarding the pipeline of the fpga:

The packets are recieved from the respective exchange, the data is then parsed and filtered by a single filter. My previous thought was to add a filter for each latter operation, however this leads to unnecessary complexity. From this hardware filter output, only the required parts of data are present.
My initial thought was for this filter then to feed into the static risk checks, order book but I did not understand that there is inter dependencies within each of these processes that requires a previous part or piece of data to proceed.
Which brings me to my next point, the critical path is the longest essential run from RX to TX, and with this being the longest essential run, if there are more than 1 run, there will be shorter runs. It is imperative that these shorter runs include Cycle Alignment or Pipeline Balancine. If my risk takes 4 clock cycles, but my order book to trade takes only 2 cycles, my order book to trade will show up 2 cycles early, therefore 2 1-bit delay flip-flops need to be added as to delay the order book to trade by 2 clocks.
A data bus must be fed directly into the execute block, delayed by the critical path as to keep in phase, so the execute block knows what to execute on.
Some control systems theory is showing up in my planning, as I learnt that from the execute block, there needs to be a feedback loop to risk which updates live exposure and future risk, ensuring we do not double trade a security, and 100 clocks later, ensures we dont trade something else with more money than we are now comfortable with outlaying.

Multi message ethernet CRC Paradox, Collars and Fault Halt

Okay so my understanding here is not quite as clear as the points before, but off the top of my head, we have 2 choices, we take the entire packet which takes 1120ns to process, wait until the final 4 bytes where we know if the data is corrupt or not. We also have the option to only read the first ~2-300 ns of data, but with this path, we don't have the option of shutting the trade down if the system decides to trade, we are simply too late. So we need to fix this. We can either trust our hardware that data is rarely corrupted, or use IPv4 header checksum (What is this??),  if any of the existing data given in the first 200ns or so is different to what we accept, kill the rest of the packet. Regarding the hardware value collars, is this implemented by setting a maximum price swing, say a packet should be ignored if the price changes by more than 2% against the last 10 packets?
Why are we implementing a latch here? Also with layer 3.2, this occurance should be very rare, so there should be an instant stop or fault which pauses trading, what does this mean.
This Lutram undo fifo is like a hash map? or pigeonhole, a few bits deep, 64 wide, only stores recent data?
Also how many messages are there within a full packet of MoldUDP64

Understanding the job of an FPGA Engineer in this use case

I believe I have now started to understand a few of the fundamental considerations for a HFT FPGA Engineer when designing this system, or the Researcher whos strategy it is. When this packet arrives, and Andy wants to buy 100 shares at \$100, and 50 shares of his order are filled in a few milliseconds, we are not too late to act on the the original 100 share sale, however 50 shares still exist and are up for grabs, when this data is compared to the order book, we can see that the sell side has an offering of 50 shares at \$100, but the next best option when this is sold is \$99.98 at however many shares.

Whether to use UDP (User Datagram Protocol) or TCP (Transmission Control Protocol)

There is the question of whether to use TCP (Transmission Control Protocol) vs UDP (User Datagram Protocol), due to the simplicity of UDP when compared with TCP, I plan to follow through with UDP. A full TCP stack would likely take me an entire year to complete in the first place, and while it does provide a lossless byte stream, there are communication protocols, tracking SYN and ACK handshakes, header sizes are up to 60 bytes, compared to UDP which is 8, and the complexity is very high.

Definitions I have learnt:

The Physical Layer is made up of the Physical Medium Attachment (PMA), SerDes (Serialiser/Deserialiser) and Physical Coding Sublayer (PCS).

Based on this figure the MAC (Media Access Control) starts transmitting a signal. 

Question: What type of data does MAC send, and what does it do.

The PMA generates required clocks and converts data from parallel to serial and vice versa. It supports SGMII, 10GBase-KR and up to PCIe Gen4 as well as PMA Direct. (EFINIIX, AN 063: High-Speed Transciever Design Guidelines, https://www.efinixinc.com/docs/an063-high-speed-transceiver-design-guidelines-v1.2.pdf)

The actual rate at which 10Gbps data is transmitted over the medium after encoding is 10.3125 Gbps. $\frac{10~Gbps~\times 66}{64} =10.3125~Gbps$

Furthermore the 10Gbase-R/KR interface operates at a clock frequency of $\frac{10312.5}{66}=156.25~$MHZ 

SFP+ stands for Small Form-factor Pluggable Plus, also Enhanced Small Form-factor Pluggable, this is essential for 10Gbs, as older SFP "modules, an SFP+ module shifts signal conditioning and clock recovery onto the host FPGA itself, allowing developers to implement high-speed protocols like 10 Gigabit Ethernet or Xilinx Aurora directly inside the FPGA logic."

GT stands for Gigabit Transceiver, GTH is current, up to 16Gbps.

For this project, with regards to GTH, it essentially takes the 10.3125 Gbps and converts it into 64 bits that are readble and can be computed with.

% --- Clocking, Timing & Signal Integrity ---
It it important to consider the fact that in a modern FPGA many different parts run on different clock frequencies, and ensuring reliable function across the board is a key consideration. For this look into clock domain.

Clock domain crossing.

Metastability is important to understand, it is when a signal changes at the same time as a rising edge, it leaves a flip flop in an in between state. Neither 0 or 1. This single flip flop can lead to flow on effects through the system and lead to crashes or data corruption. 

Jitter -- Very important consideration, too much means you lose the deterministic nature of your FPGA.

Look into differential pairs? To avoid data corruption

% --- General Hardware Terms ---
Width refers to bit width.

DDR Memory is Double Data Rate Memory.

PCIe stands for Peripheral Component Interconnect Express

CRC is Cyclic Redundancy Check

BCD is Binary Coded Decimal

RTL is Register Transfer Level

TCP is Transmission Control Protocol

NIC is Network Interface Card

UDP stands for User Datagram Protocol 

CAM stands for Content-Addressable Memory

BRAM stands for Block Random Access Memory

FSM stands for Finite State Machine

ITCH is exchanges ultra low latency binary outbound market data protocol

PCS is Physical Coding Sublayer

SRAM stands for Static RAM

CDC stands for Clock Domain Crossing


