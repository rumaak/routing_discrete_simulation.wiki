### Output
Here we will discuss what the output the program is and what does it represent. Program itself has two types of output - one displayed on GUI and one potentially written into a file. Their structure is virtually same, so we will discuss them together.

`ulong` = integer between 0 and 18446744073709551615

`ulong.MaxValue` = 18446744073709551615

`double` = decimal from ±5.0 × 10−324 to ±1.7 × 10308

- Length of simulation - `ulong`, when did last event in simulation occur (example of events would be packet timing out, packet being delivered to destination computer etc.)
- Sent / delivered packets - `ulong`, how many packets were sent and how many packets reached destination computer before timeout, respectively
- Sent / delivered malicious packets - `ulong`, how many malicious packets were sent and how many malicious packets reached destination computer before timeout, respectively
- Average time to deliver packet - `double` from interval [0, `ulong.MaxValue`], how much time on average did it take for packet to reach destination computer (starting with first attempt to send it), includes malicious packets
- Average number of attempts to deliver packet - `double` from interval [1, 100], how many times computer had to send packet before it reached destination computer, doesn't include malicious packets

Each line of output file is formatted such that each line starts with name of output variable (eg. Simulation length), which is followed by colon, whitespace and the measured value of variable.