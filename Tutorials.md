## Counter Design Example
* This section presents an example session in which we use a simple counter to show StateMover in action.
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
bash$ make hardware_create_project
```
* The following command will generate the bitstreams, the logic and ram location files, and the implementation netlist under the "counter" directory
```shell
bash$ make hardware_implement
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
bash$ make compile
bash$ make run_gui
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