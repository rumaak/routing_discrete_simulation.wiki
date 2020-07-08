### Specification

A graphical user interface (GUI) is used for interaction with program. User is presented with several sets of input parameters, as well as some output variables.

#### Devices and Device Properties

These parameters describe the structure of network. User can add and remove devices to and from network - each time new device is added, it is initialized to default settings, each time device is removed, all of its' references are removed.

Each device has these properties:
- Connections - for each of the remaining devices, choose whether it is connected to this device and if it is, how long does it take to transfer packet between them
- Type - router or computer
- Time to process a packet - disabled for computers, for routers it describes how long does it take for router to process a packet
- Maliciousness - disabled for routers, for computers it tells us whether a computer is a potential source of 'harmful' packets
- Firewall - disabled for computers, for routers describes whether a firewall is running on router and how long does it take to check packet (firewall discards 'harmful' = malicious packets)

#### Simulation parameters
These are variables describing how should the network behave and how long the simulation will be run, namely:
- Total number of packets sent - the amount of packets that will be send from randomly chosen computers in network
- Maximum time of sending - computers will send packets between time 0 and this time
- Packet distribution - probability distribution of number of packets in time
- Probability of packet being malicious
- Number of attempts to send packet - because packet can time out, it is important to know whether it should be resent, and if yes, than how many times
- Packet timeout - how long to wait before packet times out and is discarded (counted from sending of packet from source computer)
- Random seed - enables reproducibility of runs with same set of inputs (packet generation is stochastic)

#### Output folder
User has the option to specify a folder where output of simulation will be stored. If none is specified, output is not saved to any file.

#### Simulation results
Variables describing the latest simulation run:
- Length of simulation - when did the simulation end
- Sent / delivered packets - how many packets were sent, how many were delivered
- Sent / delivered malicious packets - how many malicious packets were sent, how many were delivered
- Average time of packet delivery - how long on average does it take to deliver a packet from source computer to destination computer (both non-malicious and malicious computers)
- Average number of attempts to deliver packet - how many attempts did it take on average to deliver a packet (not including malicious packets, because they are resent after being discarded by firewall)
