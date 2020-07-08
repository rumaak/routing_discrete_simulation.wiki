### Program structure
Main program parts, functionality they implement and their communication.

#### Form1
Class `Form1` implements event handlers for GUI. All the data acquired from user is stored in controls themselves, including devices, although these are saved in `ListBox` using instances of `FormDevice`. It also starts a simulation, that is it creates instance of `Simulation` and delegates data and controls to it through its' `Run` function.

#### Simulation
Main entry point of class `Simulation` is `Run` function. `Run` initializes instances of `Scheduler`, `Statistics`, `Routing` and `Model`, runs the simulation loop and publishes results.

#### Model
Class `Model` initializes and fills instances of `Packet`, `Computer`, `Link`, `Firewall`, `Router` according to data delegated by `Simulation`, sets up generated packets for sending and provides data to processes during simulation.

#### Scheduler
Class `Scheduler` manages events.

#### Processes
There are several processes - `Link`, `Firewall`, `Computer`, `Router`. These serve events executed during simulation loop according to their policies. Every `Firewall` instance is in one-to-one correspondence with some `Router` instance. Each `Device` has a set of `Link`s responsible for management of transmission medium for sending packets between devices.

 