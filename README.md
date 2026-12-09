# Capstone_ULL_HFT_FPGA_Accelerator
This is a repository centered around my research and learnings from my final year Capstone project.

Here are a few lines from my overleaf document where I am collecting information so I can formulate a nice proposal.

These are initial descriptions, my knowledge is growing daily.


Regarding the pipeline of the fpga:

The packets are recieved from the respective exchange, the data is then parsed and filtered by a single filter. My previous thought was to add a filter for each latter operation, however this leads to unnecessary complexity. From this hardware filter output, only the required parts of data are present.
My initial thought was for this filter then to feed into the static risk checks, order book but I did not understand that there is inter dependencies within each of these processes that requires a previous part or piece of data to proceed.
Which brings me to my next point, the critical path is the longest essential run from RX to TX, and with this being the longest essential run, if there are more than 1 run, there will be shorter runs. It is imperative that these shorter runs include Cycle Alignment or Pipeline Balancine. If my risk takes 4 clock cycles, but my order book to trade takes only 2 cycles, my order book to trade will show up 2 cycles early, therefore 2 1-bit delay flip-flops need to be added as to delay the order book to trade by 2 clocks.
A data bus must be fed directly into the execute block, delayed by the critical path as to keep in phase, so the execute block knows what to execute on.
Some control systems theory is showing up in my planning, as I learnt that from the execute block, there needs to be a feedback loop to risk which updates live exposure and future risk, ensuring we do not double trade a security, and 100 clocks later, ensures we dont trade something else with more money than we are now comfortable with outlaying."

Multi message ethernet CRC Paradox, Collars and Fault Halt

Okay so my understanding here is not quite as clear as the points before, but off the top of my head, we have 2 choices, we take the entire packet which takes 1120ns to process, wait until the final 4 bytes where we know if the data is corrupt or not. We also have the option to only read the first ~2-300 ns of data, but with this path, we don't have the option of shutting the trade down if the system decides to trade, we are simply too late. So we need to fix this. We can either trust our hardware that data is rarely corrupted, or use IPv4 header checksum (What is this??),  if any of the existing data given in the first 200ns or so is different to what we accept, kill the rest of the packet. Regarding the hardware value collars, is this implemented by setting a maximum price swing, say a packet should be ignored if the price changes by more than 2% against the last 10 packets?
Why are we implementing a latch here? Also with layer 3.2, this occurance should be very rare, so there should be an instant stop or fault which pauses trading, what does this mean.
This Lutram undo fifo is like a hash map? or pigeonhole, a few bits deep, 64 wide, only stores recent data?
Also how many messages are there within a full packet of MOLDUDP64
