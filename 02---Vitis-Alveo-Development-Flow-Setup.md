When developing with the CASPER Vitis Design Flow, it is recommended to use the **Ubuntu 18.04**  OS with **Vitis 2020.2**

1. Download and install **Ubnutu 18.04** LTS <https://releases.ubuntu.com/18.04.5/>
2. Download and install **Vitis 2020.2** <https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vitis.html>
3. Download and install the **Xilinx Runtime**, ensuring to select the correct hardware platform and versions of Ubuntu and Vitis. <https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/alveo/u280.html>
4. From the same page download and install both the **Development Target Platform** and the **Deployment Target Platform**. Currently it is suggested to use versions *.201920.3-2789161_18.04.deb. Once downloaded these can be installed from the shell using: <code>sudo dpkg -i xilinx-u280-xdma-dev-201920.3-2789161_18.04.deb</code>
5. Now you will need to install the **opencl drives**, this can be done with the following command:  
<code>sudo apt install opencl-headers ocl-icd-libopencl1 ocl-icd-opencl-dev</code>
6. <code>source $XILINX_PATH/xrt/setup.sh</code>
7. <code>source $XILINX_PATH/Vitis/2020.1/settings64.sh</code>
8. Start vitis using: $*vitis*

The above will get you to a point where you are able to open Vitis, create and edit projects. But you may encounter some of the errors listed below.

## Issues

1. When building for hardware emulation: caught Tcl error:  ./elaborate.sh: line 20: LIBRARY_PATH: unbound variable

<code>export LIBRARY_PATH=/usr/lib/x86_64-linux-gnu</code>


2. If vitis cant find **libxilinxopencl.so.2** when building make sure you have sourced xrt’s setup.sh

<code>source /opt/xilinx/xrt/setup.sh</code>
  
  
  
  
  
## Misc notes

At times I have had to export one or more of the following to get things working:  
<code>export PLATFORM_REPO_PATHS="/opt/xilinx/platforms/xilinx_u280_xdma_201830_2/"</code>  
<code>export XILINX_VIVADO=/opt/xilinx/Vivado/2020.2</code>
<code>export XILINX_VITIS=/opt/xilinx/Vitis/2020.2</code>  
<code>export XILINX_XRT=/opt/xilinx/xrt</code>  
<code>export LD_LIBRARY_PATH=/opt/xilinx/xrt/lib</code>  
<code>export XCL_EMULATION_MODE=hw_emu</code>  
<code>export PYTHONPATH=/opt/xilinx/xrt/python</code>  
<code>export PATH=/opt/xilinx/xrt/bin</code>  
