# Vitis Installation and Setup

When developing with the CASPER Vitis design flow for Alveos, it is recommended to use the **Ubuntu 18.04**  OS with **Vitis 2020.2**

1. Download and install Ubnutu 18.04 LTS <https://releases.ubuntu.com/18.04.5/>
2. Download and install Vitis 2020.2 <https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vitis.html>
3. Download and install the Xilinx Runtime, ensuring to select the correect hardware platform and versions of Ubuntu and Vitis.<https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/alveo/u280.html>
3. From the same page download and install both the Development Target Platform and the Deployment Target Platform. Currently it is suggested to use versions *.201920.3-2789161_18.04.deb.
3. source $XILINX_PATH/xrt/setup.sh
4. source $XILINX_PATH/Vitis/2020.1/settings64.sh
5. Start vitis using: $*vitis*
6. Now you will need to install the opencl drives, this can be done with the following: sudo apt install opencl-headers ocl-icd-libopencl1 ocl-icd-opencl-dev


The above will get you to a point where you are able to open vitis, create and edit projects. But to build designs you will need to install a few other packages. These packages are dependent on whether you plan to build from the commandline with Makefiles or from the Vitis Eclipse IDE.

## IDE


## Commandline

## Issues

### Vitis IDE issues:

If vitis cant find **libxilinxopencl.so.2** when building make sure you have sourced xrt’s setup.sh

***source /opt/xilinx/xrt/setup.sh***
