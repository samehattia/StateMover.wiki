## Counter Design Example
* This section presents an example session where we use a simple counter to show StateMover in action.
* The design files of this tutorial are located under `tutorials/counter_tutorial`
* Make sure that StateMover is installed before proceeding (See [link](https://github.com/samehattia/StateMover/wiki/Getting-Started#installation))

### Design Description
* This design contains a counter (count out) that increments every second by using another counter (count reg) as a rate divider, and runs on a 125 MHz clock. 
* The counter state is connected to the LEDs of an FPGA board
* In this example session, we start a ModelSim simulation of this design, and after the counter is incremented by three, which took
around 12 minutes in simulation, we move its state to the FPGA.
* The hardware counter state is connected to the LEDs on the FPGA board so the updated
count state is visible as shown in the following figure.

<p align="center" width="100%">
    <img width="80%" src="https://user-images.githubusercontent.com/33555659/177414701-314e6725-4bf2-4a3f-91ae-9d35568344f8.png"> 
</p>

* After one minute of running on the FPGA, we stop the design and move it back to the simulation.
* The simulation can continue starting from this loaded checkpoint as displayed in ModelSim’s waveform shown in the previous figure.
* This example session shows one of the advantages of StateMover which is the ability to fast forward the simulation in uninteresting periods.


### Step 1: Go to the design directory `tutorials/counter_tutorial` and implement the design using Vivado
* The following command will create the Vivado project under the "counter" directory
```shell
bash$ make hardware_create_project # executes the "vivado_create_project" tcl script
```
* The following command will generate the bitstreams, the logic and ram location files, and the implementation netlist under the "counter" directory
```shell
bash$ make hardware_implement # executes the "vivado_implement" tcl script
```

### Step 2: Open StateMover (SM) Console and program the FPGA with the design
* The following command will open a Vivado tcl console and source our StateMover tcl script
```shell
bash$ StateMover
```
	
* The following command will program the FPGA with the bitstream
```tcl
SM% program
```

### Step 3: Compile and run the simulation on Modelsim
* The following commands will compile the design files and open Modelsim
```shell
bash$ make compile # compiles the design file using "vlog"
bash$ make run_gui # opens a Modelsim simulation using "vsim"
```

* The following command will run the simulation for 3.5s (hardware time)
```tcl
vsim> run 3500ms 
```

### Step 4: Dump the simulation state
* The following command will interrupt the task and create the `sim_state.dump` file containing the task simulation state
```tcl
vsim> force sys_tb.dump 1, 0 10
vsim> run 10us
```

### Step 5: Write back the simulation state to the FPGA
* The following command will write back the simulation state
```tcl
SM% writeback sim_state.dump
```

* Since we are not using breakpoints in this tutorial, the following command will disable breakpoints
```tcl
SM% set_breakpoint FFFF_FFFF
```

* The following command will resume the design
```tcl
SM% run
```

### Step 6: Stop the task after one minute and read back the hardware state
* The following command will disable the task's clock
```tcl
SM% stop
```

* The following command will read back the task state and will generate a partial readback file `counter/inst_count.rdbk` and the `hw_state.dump` file containing the task hardware state
```tcl
SM% readback_partial
```

### Step 7: Load the hardware state in Modelsim and resume the simulation
```tcl
vsim> force sys_tb.load 1,0 10
vsim> run -all
```

## Memcached Design Example
* This section presents an example session where we use a Memcached System to show StateMover and StateLink in action.
* The design files of this tutorial are located under `tutorials/memcached_tutorial`
* Make sure that StateMover and StateLink are installed before proceeding (See [link](https://github.com/samehattia/StateMover/wiki/Getting-Started#installation))

### Design Description
* The Memcached system is a complex design with multiple interfaces and multiple clocks. 
* The system, shown in the following figure, consists of a Memcached server from Xilinx, a DRAM controller, and an Ethernet sub-system. 
* The Memcached server has an AXI-MM interface to communicate with the DDR memory, which stores the hash table and the values. 
* The server has also two AXI-ST interfaces to receive Memcached requests and to send Memcached responses from/to the Network
* In this tutorial, these Memcached requests are coming from a Memcached client running on an Intel x86 CPU. 
* The SL-AXI wrapper is placed on the AXI-MM interface and the SL-AXIS wrapper is connected to the two AXI-ST interfaces.

<p align="center" width="100%">
    <img width="80%" src="https://user-images.githubusercontent.com/33555659/178353310-05e3879a-6e1d-416f-b5a3-6caa5fd9a9bf.svg"> 
</p>

* In this tutorial, we start running the Memcached server (the task) on the FPGA.
* Then, we use StateMover to set a breakpoint at which the task is safely stopped and its state is read out. 
* After loading the task state into the simulator, we use StateLink to keep the simulation task connected to the system.
* The Memcached client received all the responses correctly, where some of the responses were sent from the hardware
task before stopping it, and the rest of the responses were sent from the simulation task after the task state was moved to
the simulator.

### Step 1: Go to the design directory `tutorials/memcached_tutorial` and implement the design
* You can implement the design in the same way as described in Step 1 in the counter tutorial. 
* But if you intend to use StateMover to move the design state back and forth between the FPGA and the simulator, follow the following steps which leverage the StateReveal tool to be able to create complete checkpoints by capturing the buried state in the hard blocks

#### Step 1.A: Synthesize the design and generates a synthesized netlist
* The following command will create a Vivado project under the "memcached_syn" directory, synthesize it, and generate a synthesized netlist `memcached_syn_netlist.v` for the Memcached server (the task)
```shell
bash$ make hardware_syn # executes the "vivado_syn" tcl script
```

#### Step 1.B: Invoke StateReveal to add capture registers to the netlist
* Before invoking StateReveal, you need to concatenate the rest of the design files to the synthesized netlist of the task. Concatenate `memcached_syn/memcached.srcs/sources_1/bd/memcached/synth/memcached.v` (without the `DUT_imp_1OCIMA7` module) and `top.v` to the `memcached_syn_netlist.v` file

* Invoke StateReveal on the concatenated netlist, which creates a modified netlist `memcached_syn_netlist_new.v`
```shell
bash$ make StateReveal # invokes the "StateReveal.py" python script
```

#### Step 1.C: Implement the modified netlist and generate the required files
* The following command will generate the bitstreams, the logic and ram location files, and the implementation netlist under the "counter" directory
```shell
bash$ make hardware_impl # executes the "vivado_impl" tcl script
```

### Step 2: Open StateMover (SM) Console and program the FPGA with the design
* The following command will open a Vivado tcl console and source our StateMover tcl script
```shell
bash$ StateMover
```
	
* The following command will program the FPGA with the bitstream
```tcl
SM% program
```

### Step 3: Set a breakpoint and run the design using SM Console
* The following command will set a breakpoint which will interrupt the task after receiving 2000*2 packets
```tcl
SM% set_breakpoint 0000_0FA0
```

* The following command will enable the task clocks and run the design
```tcl
SM% run
```

### Step 4: Compile and open the simulation on Modelsim
* The following commands will compile the design files and open Modelsim
```shell
bash$ make compile_statelink # compiles the design files of the `task` using "vlog"
bash$ make run_gui # opens a Modelsim simulation using "vsim", enables the clocks and resets the design
```

### Step 5: Run StateLink
* The following command will run StateLink<sub>HW</sub>
```shell
bash$ StateLink -ethernet
```

### Step 6: Start the Memcached client
* The following commands will start the Memcached client which sends 3060 Memcached requests and wait for responses
```shell
bash$ cd client
bash$ sudo ./memcached_mac_client.py # the requests are sent as RAW packets which require sudo access
```

### Step 7: Readback the hardware state
* Once the task is stopped (the client stopped receiving responses), read back the task state
```tcl
SM% readback_buried_2
```

### Step 8: Load the hardware state in Modelsim and resume the simulation
```tcl
vsim> force sys_tb.load 1,0 10
vsim> run -all
```

### Step 9: Compare the received responses with the golden one
* After all the responses are received by the client, check if they are correct using the following command
```shell
bash$ cd client
bash$ python memtest_compare.py ALLSEQS-pkt.out.txt pkt.out.txt
```



