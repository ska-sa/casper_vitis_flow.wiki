To begin working with and developing for the Alveo cards, you will need the following:

* A server/host machine running a supported OS (we recommend Ubuntu 18.04 LTS - download available [here](https://releases.ubuntu.com/18.04.5/)
* An Alveo card plugged into a server/host machine
* Xilinx Runtime (XRT) - a low level communication layer between the host machine and card, installed on the host machine
* Deployment Target Platform - the communication layer both installed on the host machine and physically implemented and flashed into the card. As far as I can tell, this is also installed on the host machine for emulation purposes
* Development Target Platform - required if you are developing your own applications, contains the block design details of the card used by Vivado to build the rest of the hardware design around custom kernels
* Vitis Unified Software Platform - a tool that combines all Xilinx software development tools into a single environment

Links to downloads for XRT, target platforms and Vitis for two Alveo cards (U280 and U50) can be found below:
* [U280](https://www.xilinx.com/products/boards-and-kits/alveo/u280.html#gettingStarted)
* [U50](https://www.xilinx.com/products/boards-and-kits/alveo/u50.html#gettingStarted)

The currently recommend version for deployment and development target platforms is _*.201920.3-2789161_18.04.deb._

This section details the installation of the Alveo cards and host machine setup to begin deploying pre-compiled accelerated applications. For details on setting up the tools needed to develop your own custom applications please see the [Vitis Development Installation and Setup](https://github.com/ska-sa/casper_vitis_flow/wiki/Vitis-Development-Installation-and-Setup) section of this wiki.

# Card Installation
The Xilinx Alveo installation guide (UG1301) can be found [here](https://www.xilinx.com/support/documentation/boards_and_kits/accelerator-cards/1_7/ug1301-getting-started-guide-alveo-accelerator-cards.pdf). An overview of the instructions is given below.

## Recommended System Requirements:
* OS - Ubuntu 18.04 LTS 
* PCIe 3.0 - compatible with one dual-width x16 slot
* 225W via PCIe slot connection and 8-pin PCIe Auxiliary Power
cable
* System memory: 16GB (deployment installations only), 64-80GB (development installations)

1. Install the Alveo card in the host machine, as detailed in **pages 13-19** of UG1301 above
2. Run the following command to ensure that it has been physically installed correctly:
`$ sudo lspci -vd 10ee:`

# XRT and Deployment Target Platform Installation

1. Download XRT and the Deployment Target Platform files for your card from the Xilinx website (download links for two cards given above already)
2. Follow the installation guide on **pages 25-27** of UG1301 above
3. Set up your environment to use XRT by running:
`$ source /opt/xilinx/xrt/setup.sh`
4. Run the validation commands detailed on **pages 29-35** of UG1301 above to bring up card information and validate the installed firmware

# Deployment Target Platform and Vitis Installation
Please see [Vitis Development Installation and Setup](https://github.com/ska-sa/casper_vitis_flow/wiki/Vitis-Development-Installation-and-Setup) for details




