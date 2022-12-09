# Clone the repository to your local development machine
Start using PiMulator and MEMulator by first cloning the repository to your machine. To make contributions, either create your own fork, or request to be added as a collaborator.

To clone the repository and its submodules first make sure you are using an ssh key. If you don't have one configured - you should [generate a new ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and then [add it to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

Clone the repository and its submodules:
```
git clone git@github.com:hplp/PiMulator.git
cd PiMulator
git submodule update --init --recursive
```
The `git submodule update --init --recursive` is _optional_ and will clone legacy dependencies and related projects.

# Simulate the Memory+PiM model
Create a Vivado or ModelSim project (or use Verilator), add the SystemVerilog files to it and run the provided testbenches.

## Simulation using Vivado
Open Vivado and create a project with default settings. Next, add **design sources** - these are the Verilog and SystemVerilog files that do not start with the prefix _testbench_. Next, add **simulation sources** - the testbench and waveform files. To simulate, select the desired testbench, and **Set as Top**, then **Run Simulation**. The provided waveform format files are provided for convenience but are entirely optional. Select the desired board or target device and define additional constraints to run an _out-of-context_ synthesis and implementation to obtain utilization and timing results.

## Simulation using ModelSim
Simulating using ModelSim (or other RTL simulation tool) will consist of similar steps as in Vivado.

## Simulation using Verilator
This is a start:
`verilator -Wall -cc -CFLAGS "-g" --trace -Wno-CASEINCOMPLETE -Wno-UNUSED -Wno-UNDRIVEN -Wno-PINCONNECTEMPTY -Wno-PINMISSING -Wno-EOFNEWLINE -Wno-TIMESCALEMOD WrappedDIMM.sv --exe sim_top.cpp`
