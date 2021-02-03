This is still to be cleaned up...

I've added an example application that targets a specific device on stem10 to the server.
This can be found on stem10 in this directory: /home/kat/alveo_examples/addressing 

This is just a standard vector addition example that Xilinx has supplied, but I've modified it slightly to accept a Device ID input parameter from the terminal. I have added the source code files to the ./src folder within this directory so you can go through it and copy/paste the relevant addressing code to your own applications. I've also added some comments to try better explain some OpenCL concepts.

The application can be run from within the directory with the following usage:
$ source /opt/xilinx/xrt/setup.sh
$ ./device_addressing <device ID> <xclbin>

There are three Xilinx devices in the server currently. Devices 0 and 1 are U280s and device 2 is a U50. I have uploaded xclbin files for both card types so the application can be run both on the U280s and the U50 (just input the appropriate xclbin for the card you'd like to run the application on). 

As a specific example, to run the application on the U50:
$ source /opt/xilinx/xrt/setup.sh
$ ./device_addressing 2 u50_vadd.xclbin

Hope you find this useful!