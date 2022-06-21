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
