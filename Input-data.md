### Input
Program interacts with user through Windows Forms Application GUI. The program itself enforces limits on input data, be it during their assignment, or when simulation ought to start. Even if user doesn't respect these limits, the program will kindly let them know. It is still worth to discuss the form and structure of input data, as they might not be completely obvious.

`int.MaxValue` = 2147483647

`ulong.MaxValue` = 18446744073709551615

#### Network / Devices
Inputs related to the modeled network.

- Devices - at least 2 computers (PCs), at most `int.MaxValue` devices in total can be added (removing a device doesn't affect this)
- Time to transfer packet (over link between two devices) - [0, `int.MaxValue`]
- Time to process packet (by router) - [0, `int.MaxValue`]
- Time to process packet (by firewall) - [0, `int.MaxValue`]

Another thing to note is that every computer in network has to be reachable from every other computer in network (doesn't need to hold for routers). That means that if we draw a graph with devices as nodes and links between them as edges (there is a link between devices if they are connected) then for each computer there exists a path to every other computer, such that the path consists only of routers (except source and destination nodes, which are computers).

#### Simulation
Set of simulation parameters.

- Total number of packets - [0, `ulong.MaxValue`]
- Send packets until - [0, `ulong.MaxValue`-1]
- Probability of being malicious - [0, 1]
- Number attempts to send packet - [1, 100]
- Packet timeout - [1, `ulong.MaxValue`]
- Random seed - [0, `int.MaxValue`]

#### Save folder
When no folder is specified, file with results isn't saved. Otherwise any folder without limited write permissions is OK. Even if the folder specified isn't valid, the program will carry out the simulation and at the end prompt user with the error that occured.