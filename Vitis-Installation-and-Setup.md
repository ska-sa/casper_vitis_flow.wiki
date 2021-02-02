# Vitis Installation and Setup

When developing with the CASPER Vitis design flow it is recommended to use the **Ubuntu 18.04**  OS with **Vitis 2020.2**

1. Download and install Ubnutu 18.04 LTS <https://releases.ubuntu.com/18.04.5/>
2. Download and install Vitis 2020.2 <https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vitis.html>
3. source $XILINX_PATH/xrt/setup.sh
4. source $XILINX_PATH/Vitis/2020.1/settings64.sh
5. Start vitis using: $*vitis*




## Issues

### Vitis IDE issues:

If vitis cant find **libxilinxopencl.so.2** when building make sure you have sourced xrt’s setup.sh

***source /opt/xilinx/xrt/setup.sh***
