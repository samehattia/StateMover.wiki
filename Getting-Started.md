## Prerequisites
* Xilinx Vivado (See https://www.xilinx.com/support/download.html)
  * Needed for the StateMover Console
  * StateMover is tested with Vivado 2018.3
* Pyverilog (See https://github.com/PyHDI/Pyverilog)
  * Needed for the StateReveal tool

## Installation
The StateMover flow is tested on an Ubuntu machine on which the following commands are based.

* Clone the StateMover repo
```shell
cd ~
git clone https://github.com/samehattia/StateMover.git
```

* Compile CSR_SIM
```shell
cd ~/StateMover/CSR_SIM/
make
```

* Add StateMover to the path
```shell
export PATH="$PATH:/home/$USER/StateMover/Scripts"
```

## Infrastructure
StateMover consists of the following tools/IPs:
* StateMover console: the StateMover user interface
* StateConfig: the StateMover backend responsible for reading and writing the hardware state
* CSR-SIM: the StateMover backend responsible for reading and writing the simulator state
* Interruption Logic and TI wrappers: IPs for *safely* stopping the design
* StateReveal: a tool that detects the presence of *buried state* and adds the required capture logic

## Preparing the Design and Generating Required Files
This section describes the steps that need to be done before using StateMover. They include adding the interruption logic and TI wrappers that are needed for safely stopping the design, and using StateReveal for designs with *buried* state.

<p align="center" width="100%">
    <img width="20%" src="https://user-images.githubusercontent.com/33555659/174872454-1c9f335d-ad62-4a88-81cc-c18e9e57899e.svg"> 
</p>

### Adding Interruption Logic
* The interruption logic module is found under `IPs/IL`. 
* The `interruption_logic` module should be instantiated in the top module of the design. 
* It takes a system clock `sys_clk` and generates a task clock `task_clk` that should be connected to the *task*. The task is the part of the design that you want to stop/debug and can be the entire design without the I/O interfaces. 
* It is recommended to have the task in a partition (pblock) even if the partial reconfiguration flow is not used.
* There are 6 different versions of the `interruption_logic` module. Check https://github.com/samehattia/StateMover/blob/master/IPs/IL/README.md for more details.

### Adding TI wrappers
* If the task has interfaces (not a self-contained design), TI wrappers should be added on the task interfaces. 
* We currently support AXI memory-mapped and AXI streaming interfaces. 
* TI wrappers are available as IPs under `IPs/ti_trans_axis_wrapper_1.0` and `IPs/ti_transp_axi_wrapper_1.0`, and can be added to the design using Vivado IP integrator within a few clicks. 
* The wrappers have `stop_req` and `stop_ack` signals that should be connected to the `interruption logic` module.

### Invoking StateReveal Tool
* If the task has fully registered BRAMs or pipelined DSPs, StateReveal should be invoked before implementing the design
* After synthesiss is complete, generate a synthesized netlist (The synthesized netlist is automatically generated using the vivado_synth.tcl script described in the Examples section)
```tcl
# You can generate the synthesized netlist for the entire design
write_verilog -force $outputDir/${projName}_syn_netlist.v
# OR just the task (a must for partial reconfiguration)
write_verilog -force $outputDir/${projName}_syn_netlist.v -cell $taskName
```
* Invoke StateReveal
```shell
$(StateMover_PATH)/StateReveal/insert_capture_registers.py $(projName)_syn_netlist.v $(taskName) > StateReveal_report
```
* StateReveal generates a modified netlist named $(projName)_syn_netlist_new.v that should be resynthesized and implemented.
* Check the Examples section as it contain scripts that simplifies most of these previous steps

### Generating Required Files
* After implementing the design, we need to generate some files needed by StateMover (These files are automatically generated using the vivado_impl.tcl script described in the Examples section)
```tcl
# Generate the implementation netlist used ofr simulation
write_verilog -force ${projName}_impl_netlist.v -mode funcsim
# Generate the RL file
source $StateMoverPath/Scripts/get_ram_location.tcl > $outputDir/top.rl
# Generate the bitstream and the LL file
write_debug_probes -force $outputDir/top.ltx
write_bitstream -force -logic_location_file top.bit
```

