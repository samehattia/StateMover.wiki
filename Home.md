## Welcome to the StateMover wiki!

**StateMover** is a checkpoint-based debugging framework for FPGAs. It allows the user to move the design state back and forth between an FPGA and a simulator. This enables a new style of debugging that combines the speed of hardware execution and the visibility and controllability of simulation.

StateMover consists of the following tools/IPs:
* StateMover console: the StateMover user interface
* StateConfig: the StateMover backend responsible for reading and writing the hardware state
* CSR-SIM: the StateMover backend responsible for reading and writing the simulator state
* Interruption Logic and TI wrappers: IPs for *safely* stopping the design
* StateReveal: a tool that detects the presence of *buried state* and adds the required capture logic
* StateLink: a transaction-based co-simulation framework for connecting the part of the design that is moved to a simulator to the rest of the system. It internally consists of StateLink<sub>SIM</sub>, StateLink<sub>HW</sub>, and SL wrappers.

## Resources
* [Getting Started](https://github.com/samehattia/StateMover/wiki/Getting-Started)
* [Tutorials](https://github.com/samehattia/StateMover/wiki/Tutorials)
* [Known Issues](https://github.com/samehattia/StateMover/wiki/Known-Issues)