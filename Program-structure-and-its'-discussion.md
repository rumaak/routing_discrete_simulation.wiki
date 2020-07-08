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

#### Discussion
Most of the structure was pretty straightforward, except for division of responsibility between `Simulation` and `Model` classes, as their meaning was (at least at the beginning of project) ambiguous. In some cases it was a bit harder to determine whether the functionality is part of simulated model, or if it belongs to the simulation management itself.

`Simulation` was originally meant to be static class, but after some time of development it stopped making sense (an instance of simulation is completely legitimate concept). 
 