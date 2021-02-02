To begin working with and developing for the Alveo cards, you will need the following:

* An Alveo card plugged into a server/host machine
* Xilinx Runtime (XRT) - a low level communication layer between the host machine and card, installed on the host machine
* Deployment Target Platform - the communication layer both installed on the host machine and physically implemented and flashed into the card. As far as I can tell, this is also installed on the host machine for emulation purposes
* Development Target Platform - required if you are developing your own applications, contains the block design details of the card used by Vivado to build the rest of the hardware design around custom kernels
* Vitis Unified Software Platform - a tool that combines all Xilinx software development tools into a single environment

This section details the installation of the Alveo cards and the setup of the host machine to begin deploying pre-compiled accelerated applications. For details on setting up the tools needed to develop your own custom applications please see the 

