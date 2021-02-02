What you need to get developing:

* An Alveo card plugged into a server/host machine
* Xilinx Runtime (XRT) - a low level communication layer between the host machine and card, installed on the host machine
* Deployment Target Platform - the communication layer both installed on the host machine and physically implemented and flashed into the card. As far as I can tell, this is also installed on the host machine for emulation purposes
* Development Target Platform - required if you are developing your own applications, contains the block design details of the card used by Vivado to build the rest of the hardware design around custom kernels
* Vitis Unified Software Platform - a tool that combines all Xilinx software development tools into a single environment

**Note: it is possible to develop applications without a physical card installed, just install all of the above, but skip the step that tells you to flash the deployment platform onto the card. You obviously won't be able to run the applications on hardware without hardware installed, **