# Ultra-Low-Latency FPGA Pipeline (Capstone Project)

This repository documents the architecture, research, and RTL implementation for my final-year Electrical Engineering (Honours) capstone project: designing, verifying, and benchmarking a deterministic, sub-microsecond (`< 1 µs`) FPGA hardware pipeline targeting high-frequency trading (HFT) execution gateways and real-time defence/sensor processing.

Rather than optimizing trading strategy math, the project focuses on the deterministic hardware datapath—ingesting packed **MoldUDP64** binary streams, parsing and filtering on the fly, updating on-chip state, enforcing parallel risk/safety interlocks, and executing or aborting responses in silicon with zero OS or external DDR jitter.

---

## Project Goals

* **MVP (Core Verified Pipeline):** Parse multi-message **MoldUDP64** packets (carrying a subset of NASDAQ ITCH 5.0), maintain an on-chip BRAM order book, run zero-penalty parallel risk checks with closed-loop exposure feedback, and achieve verified core-to-core execution well under `1 µs`.
* **Target (Hardware-in-the-Loop Benchmark):** Deploy on 10GbE SFP+ hardware achieving deterministic **sub-1 µs wire-to-wire** tick-to-trade latency, measured accurately via an on-chip hardware packet generator, cycle-accurate stopwatch, and BRAM latency histograms (cross-checked on an oscilloscope).
* **Stretch (Physical-Layer Optimization):** Push toward **sub-350 ns wire-to-wire** latency by enabling RX-recovered clock domain alignment (bypassing transceiver elastic buffers and RX CDC FIFOs) and quantifying the latency vs. timing/resource trade-off.

---

## System Architecture

### 1. Shared Cut-Through Filtering & Pipeline Balancing
Incoming exchange packets pass through **one shared hardware parser and filter** rather than duplicating separate filters for every downstream block (which adds unnecessary LUT overhead and routing congestion). Once the required fields are extracted on the fly, they fan out simultaneously to downstream modules (Order Book, Trigger/Trade logic, and parallel Risk checks).

Because downstream modules have sequential data dependencies (for example, an Order Book update must resolve before the Trigger engine evaluates the new top-of-book state), parallel branches complete in different numbers of clock cycles. Total pipeline latency is therefore bounded by the **latency-bounding branch** (the longest pipeline depth in clock cycles—distinct from the combinational *critical path* between flip-flops that limits $F_{\max}$).

To keep all branches synchronized at the final Commit `AND` gate ("execute only if all checks output `1`"):
* **Pipeline Balancing (Cycle Alignment):** Shorter branches are padded with flip-flop delay stages to match the latency-bounding branch (e.g., adding 2 cycles of register delay to a 2-cycle branch to align with a 4-cycle branch) so every approval bit arrives on the exact same clock edge.
* **Phase-Aligned Payload Bus:** A parallel sideband data bus routes the parsed order parameters directly into the `Execute` block, delayed by the same cycle depth so `Execute` immediately has the corresponding payload when the Commit gate fires.

### 2. Closed-Loop Risk Feedback
Applying closed-loop control principles to hardware risk management, a direct feedback path runs from the **Commit / Execute stage back into the Risk engine**. Updating live exposure and rate-limit state immediately upon commit prevents back-to-back double-trading on packed multi-message packets and ensures subsequent triggers cannot exceed capital limits. To eliminate loop dead-time on consecutive messages inside a single MoldUDP64 frame, stateful risk checks (exposure accumulator and token-bucket rate limiter) sit directly at the Commit stage for a single-cycle feedback loop.

### 3. Live Order Book Motivation
An ITCH market data feed is a public real-time broadcast of every order-book event, not a private offer list. For example, if a resting limit order sits on the **bid (buy) side** for 100 shares at `$100.00`, and an execution message arrives microseconds later showing 50 shares filled, we cannot intercept those 50 traded shares—but updating our on-chip book immediately shows that **50 shares remain available on the bid at `$100.00`**, and that once cleared, the next best bid drops to `$99.98`. Maintaining this exact live map in hardware allows the trigger engine to react deterministically to the next liquidity shift.

### 4. Transport Protocol Scope: MoldUDP64 (RX) & UDP vs. TCP (TX)
* **Inbound Market Data (RX):** Exchange market data feeds (MoldUDP64) natively use multicast **UDP**.
* **Outbound Order Entry (TX):** While production exchanges typically mandate **TCP** for order entry (e.g., OUCH/FIX), implementing a full hardware TCP Offload Engine (managing SYN/ACK handshakes, sequence tracking, sliding windows, retransmissions, and up to 60-byte headers vs. UDP's 8 bytes) is a multi-year effort on its own. To keep this 1-year capstone focused on the deterministic datapath, outbound execution frames use **UDP**.

### 5. The Multi-Message Ethernet CRC Paradox & Integrity Safeguards
Standard 1,500-byte Ethernet MTU frames can pack roughly **38 to 69+ NASDAQ ITCH messages** (up to 1,452 bytes of payload; the 16-bit MoldUDP64 count header theoretically supports up to 65,534) into a single datagram. At 10 Gbps (`0.8 ns/byte`), a full ~1,400-byte packet takes **~1,120 ns** to finish arriving on the wire—meaning the trailing 4-byte Ethernet CRC-32 arrives hundreds of nanoseconds *after* Message #1 can trigger an outbound trade (~300–450 ns):

* **Store-and-Verify (Baseline):** Buffer the entire frame until the trailing CRC-32 passes. Guarantees integrity before acting, but violates the `< 1 µs` budget on packed packets.
* **Cut-Through + Layered Defenses (Fast Path):** Continue streaming the entire packet while acting optimistically on Message #1 under `1 µs`, protected by four hardware layers:
  1. **Early Header & Structural Validation:** Verify the 20-byte **IPv4 header checksum** by byte 34 (`~27 ns`), validate the 10-byte MoldUDP64 `Session` ID, and check `(Message Type, Message Length)` consistency per message to drop malformed frames before they mutate state.
  2. **Hardware Value Collars:** Reject anomalous or bit-flipped prices in a single clock cycle using pre-loaded static min/max bounds or power-of-2 bit-shift thresholds (e.g., `last_price >> 5` for a 3.125% band) against the last valid BRAM price—avoiding slow division or multi-packet moving averages.
  3. **Synchronous Sticky Fault Halt:** Because the MAC's `rx_bad_crc` flag pulses for only a single clock cycle at `TLAST`, it feeds a synchronous sticky status flip-flop (`fault_halt`). On a rare CRC error, `fault_halt` locks high and forces the Commit `AND` gate to `0`, immediately pausing all outbound trading until host software inspects the fault and clears the register.
  4. **LUTRAM Transactional Undo Stack (LIFO):** A shallow on-chip LUTRAM stack (~64 entries deep, storing `{bram_addr, old_data}`) records every BRAM mutation during the current packet. On a clean `TLAST`, the stack pointer resets in 1 cycle; on `rx_bad_crc`, it unwinds in reverse (LIFO) order to restore exact pre-packet Order Book state.

---

## Documentation
* [Engineering Research Notes & Hardware Reference](docs/research_notes.md) — Physical layer math, clocking/CDC notes, and protocol glossary.
