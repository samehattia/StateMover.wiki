## Prerequisites
* Xilinx Vivado (See https://www.xilinx.com/support/download.html)
  * Needed for the StateMover Console
  * StateMover is tested with Vivado 2018.3
* Pyverilog (See https://github.com/PyHDI/Pyverilog)
  * Needed for the StateReveal tool
* ModelSim (or any other HDL simulator)
  * Needed for simulation
  * StateMover is tested with ModelSim 10.7a
  * For other simulators like VCS, the Makefiles under  StateMover/CSR_SIM/ and StateMover/StateLink/SIM/ need to be slighty changed.

## Installation
The StateMover flow is tested on an Ubuntu machine on which the following commands are based.

* Clone the StateMover repo
```shell
bash$ cd ~
bash$ git clone https://github.com/samehattia/StateMover.git
```

* Compile CSR_SIM
```shell
bash$ cd ~/StateMover/CSR_SIM/
bash$ make
```

* Compile StateLink<sub>SIM</sub> [Not needed for StateMover-only flow]
```shell
bash$ cd ~/StateMover/StateLink/SIM/
# The Makefile uses g++-5 to be compabtible with the libstdc++ library used in ModelSim 10.7a
# Install g++-5 or change the Makefile if a newer ModelSim version is used
bash$ make
```

* Add StateMover to the path
```shell
bash$ export PATH="$PATH:/home/$USER/StateMover/Scripts:/home/$USER/StateMover/StateReveal:/home/$USER/StateMover/StateLink"
```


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

### Adding TI/SL wrappers
* TI wrappers
  * If the task has interfaces (not a self-contained design) and StateLink will not be used, TI wrappers should be placed on the task interfaces. 
  * We currently support AXI memory-mapped and AXI streaming interfaces. 
  * TI wrappers are available as IPs under `IPs/ti_trans_axis_wrapper_1.0` and `IPs/ti_transp_axi_wrapper_1.0`, and can be added to the design using Vivado IP integrator within a few clicks. 
  * The wrappers have `stop_req`, `stop_ack`, and `decouple` signals that should be connected to the `interruption logic` module.
* SL wrappers
  * If StateLink will be used to connect the task running in the simulator to the rest of the system, SL wrappers should be placed on the task interfaces instead of the TI wrappers
  * We currently support AXI memory-mapped and AXI streaming interfaces
  * There are two versions of SL wrappers: JTAG-based and Ethernet-based
  * SL wrappers are available as IPs under `StateLink/IPs`: `SL_AXI_WRAP_JTAG`, `SL_AXIS_WRAP_JTAG`, `SL_AXI_WRAP_Ethernet`, and `SL_AXIS_WRAP_Ethernet`. You can also use the tcl scripts under the same directory to configure and generate SL wrappers (the tcl scripts generate a block design of the SL wrapper which can be configured).
  * SL wrappers also have `stop_req`, `stop_ack`, and `decouple` signals that should be connected to the `interruption logic` module.
  * Ethernet-based SL wrappers have extra ports to connect to the Ethernet IP. You can use the `Ethernet_AXI_Splitter` IP under `StateLink/IPs` to direct the Ethernet-AXI packets coming from the Ethernet RX port to the associated SL wrappers and pass on non-Ethernet-AXI packets to the system.


### Invoking StateReveal Tool
* If the task has fully registered BRAMs or pipelined DSPs, StateReveal should be invoked before implementing the design
* After synthesis is complete, generate a synthesized netlist (The synthesized netlist is automatically generated using the vivado_synth.tcl script described on the Tutorials page)
```tcl
# You can generate the synthesized netlist for the entire design
vivado% write_verilog -force $outputDir/${projName}_syn_netlist.v
# OR just the task (a must for partial reconfiguration)
vivado% write_verilog -force $outputDir/${projName}_syn_netlist.v -cell $taskName
```
* Invoke StateReveal
```shell
bash$ StateReveal.py $(projName)_syn_netlist.v $(taskName) > StateReveal_report
```
* StateReveal generates a modified netlist named $(projName)_syn_netlist_new.v that should be resynthesized and implemented.

### Generating Required Files
* After the design is implemented, generate files needed by StateMover (These files are automatically generated using the vivado_impl.tcl script described in the Tutorials page)
```tcl
# Generate the implementation netlist used ofr simulation
vivado% write_verilog -force ${projName}_impl_netlist.v -mode funcsim
# Generate the RL file
vivado% source $StateMoverPath/Scripts/get_ram_location.tcl > $outputDir/top.rl
# Generate the bitstream and the LL file
vivado% write_debug_probes -force $outputDir/top.ltx
vivado% write_bitstream -force -logic_location_file top.bit
```

### Configuring the StateMover Console
* Before starting the StateMover console, you can create the `SM_Param.tcl` file to configure it
* This file overwrites the default configuration of the StateMover Console
* Here is a snippet of the default configuration
```tcl
# Default Parameters
set DEVICE_NAME "xcku040_0"

set TASK_NAME ""
set DESIGN_PATH "."

set FULL_BITSTREAM "$DESIGN_PATH/top.bit"
set FULL_PROBES "$DESIGN_PATH/top.ltx"

set FULL_LOCAL_BITSTREAM "$DESIGN_PATH/top_modified.bit"

set PARTIAL_BITSTREAM [glob -nocomplain "$DESIGN_PATH/*_partial.bit"]
set PARTIAL_PROBES [glob -nocomplain "$DESIGN_PATH/*_partial.ltx"]

set PARTIAL_CLEAR_BITSTREAM [glob -nocomplain "$DESIGN_PATH/*_partial_clear.bit"]
set PARTIAL_CLEAR_PROBES [glob -nocomplain "$DESIGN_PATH/*_partial_clear.ltx"]

set LOGIC_LOCATION_FILE "$DESIGN_PATH/top.ll"
set RAM_LOCATION_FILE "$DESIGN_PATH/top.rl"

set READBACK_FILE "top.rdbk"

set USER_VIO_INSTANCE "inst_vio_1"
set USER_VIO_SIGNAL "valid_counter"

# A DRAM page is 2KB. PAGE_COUNT should be divisible by 16
set DRAM_START_ADDRESS 0
set DRAM_PAGE_COUNT 1024
```
* The user can overwrite any of the default parameters in the `SM_Param.tcl` file
* Here is a snippet from the SM_Param.tcl file used in the counter tutorial to change the path of the generated files and the task name
```tcl
set DESIGN_PATH "./counter"
set TASK_NAME "inst_count"
```

### Configuring CSR_SIM
* Before starting a simulation augmented with CSR_SIM, you should create the `param.txt` file
* The first line of the file should contain the name of the task
* The second and the third line should contain the signals that invoke saving and restoring the state which is defined in the ILC procedures added in the testbench
* Here is a snippet from the param.txt file used in the counter tutorial
```tcl
sys_tb.uut.inst_count
sys_tb.save
sys_tb.restore
```

### Configuring StateLink<sub>HW</sub>
* If StateLink will be used, you need to configure StateLink<sub>HW</sub> with the number of task interfaces
* This can be done by setting `AXI_LINK`, `AXIS_TX_LINK`, and `AXIS_RX_LINK` variables in the `SM_Param.tcl` file.
* For example:
```tcl
set AXI_LINK 1 # The task has one AXI-MM interface
set AXIS_TX_LINK 2 # The task has two AXI-ST TX interface
set AXIS_RX_LINK 3 # The task has three AXI-ST RX interface
```

### Configuring StateLink<sub>SIM</sub>
* There are some StateLink<sub>SIM</sub>'s parameters that can be **optionally** configured in the param.txt file
  * Current parameters: 
    * AXIS_RX_FIRST_PACKET_DELAY: the minimum number of cycles before feeding the first RX packet to the task
    * AXIS_RX_PACKET_DELAY: the minimum number of cycles between consecutive packets (not used in timestamp mode)
    * MAX_IDLE_CYCLES: Used in timestamp mode to speed up the simulation
* You can also provide the names of the AXI interfaces in the same order in which they are connected to the SL wrappers in hardware
  * Only needed for tasks with multiple interfaces of the same type


## Using the StateMover Flow
This section describes how to use the StateMover framework. This includes steps to set a breakpoint, move the design state from the hardware to a simulator, and move the design state from the simulator to the hardware.

### Starting the StateMover console
* Open StateMover Console 
```shell
bash$ StateMover
```
* This command should be run in the same directory that contains the SM_param.tcl file
* This command will open a Vivado tcl console and source our StateMover tcl script

### Programming the FPGA and setting a breakpoint
* Program the FPGA using the StateMover (SM) Console or using Vivado
```tcl
SM% program
```
* When the FPGA is programmed, the task is initially stopped (the task clocks are initially disabled by the IL)
* Before enabling the clocks, set a breakpoint so that the task will run until the breakpoint is reached
```tcl
SM% set_breakpoint XXXX_XXXX
```
* The set_breakpoint command takes an 8-digit hex number (32-bit)
* The default breakpoint logic in the IL is a simple counter that starts counting after the task clocks are enabled and can be controlled by a user-defined signal
* For example, `set_breakpoint 0000_000A` will stop the task after 10 cycles or 10 events (user-defined signal goes high for 10 cycles)
* If you do not want to set any breakpoints (i.e. let the task run freely), use
```tcl
SM% set_breakpoint FFFF_FFFF
```
* After setting the breakpoint (or using `set_breakpoint FFFF_FFFF`), enable the task clocks
```tcl
SM% run
```

### Reading and writing hardware state
* To readback the design state that has no buried state (no fully registered BRAMs or pipelined DSPs), use
```tcl
SM% readback_partial
```
* This generates a checkpoint (CP) file named `hw_state.dump` which contains the hardware state of the task
* If the design contains buried state and StateReveal has been used, use 
```tcl
SM% readback_buried_4
```
* To writeback back the design state, use
```tcl
SM% writeback xx_state.dump
```
* You can write back any CP file either `hw_state.dump` generated from earlier hardware read back or `sim_state.dump` generated by CSR_SIM
* The `writeback` command can only be used if partial reconfiguration is enabled, otherwise use
```tcl
SM% writeback_full xx_state.dump
```
* The `writeback_full` command reprograms the entire FPGA

### Starting the simulation
* To start a CSR-SIM augmented simulation, you need to run the simulation with the `pli` option. For Modelsim, use
```shell
bash$ vsim -pli $(StateMover_PATH)/CSR_SIM/csr_sim.sl sys_tb ...
```

### Reading and writing simulator state
* To dump the simulation state of the task, trigger the dump signal which is part of the ILC procedures
```tcl
vsim> force sys_tb.dump 1, 0 10
vsim> run 10 us
```
* This will interrupt the task and trigger the `sys_tb.save` signal
* Once the `sys_tb.save` signal is triggered, CSR_SIM generates the CP file named `sim_state.dump` which contains the simulation state of the task
* To load the hardware state into the simulation, trigger the load signal which is part of the ILC procedures
```tcl
vsim> force sys_tb.load 1, 0 10
vsim> run 10 us
```
* This will interrupt the task and trigger the `sys_tb.restore` signal 
* Once the `sys_tb.restore` signal is triggered, CSR_SIM loads the task state from the CP file named `hw_state.dump`
* If the design is already stopped (i.e. using the breakpoint logic), you can directly trigger the save and restore signals

## Using StateLink
* In order to simulate part of the design (i.e. task) and keep it connected to the rest of the system running on hardware, you need to use StateLink

### Starting StateLink<sub>HW</sub>
* If JTAG-based SL wrappers are added to the design, run
```shell
bash$ StateLink -jtag
```
* If Ethernet-based SL wrappers are added to the design, instead, run
```shell
bash$ StateLink -ethernet
```
* These commands should be run in the same directory that contains the SM_param.tcl file

### Starting a StateLink simulation
* To start a StateLink simulation (StateLink<sub>SIM</sub> augmented simulation) in which the simulation task is connected to the rest of the system,  you need to run the simulation with the `pli` option. For Modelsim, use
```shell
bash$ vsim -pli $(StateMover_PATH)/StateLink/SIM/StateLink.sl sys_tb ...
```
* The simulated design should be the task only (you do not need to simulate the entire system)
* In a StateLink simulation, you still can use all StateMover features discussed in the previous section