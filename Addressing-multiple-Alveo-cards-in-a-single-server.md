This section details how to modify example host.cpp code supplied by Xilinx to address a specific card in a multi-card system on a single server. Many host application source code examples are available for the Vitis flow, both within a library downloadable through Vitis, and the [Vitis-Tutorials repo on GitHub](https://github.com/Xilinx/Vitis-Tutorials). 

If you don't want to go digging through example code, a very basic addressing_host.cpp file exists [here](https://github.com/ska-sa/casper_vitis_flow/blob/devel/examples/addressing_host.cpp) that takes care of device setup admin when addressing a specific card.

The modifications are as follows:
1. Accept a device ID as a command line argument when running the application
2. Modify the device selection section of the code to create a device using the device ID, instead of selecting device 0 by default
3. Pass the device as an appropriately sized vector list to the OpenCL program object

### Adding a device ID argument
The example code already accepts an argument to specify the xclbin file with which to program the board. Add a line that also accepts a device ID when running the application from the terminal:

    int deviceID = std::stoi(argv[1]);
    char* xclbinFilename = argv[2];

### Modifying device selection

The following code snippet is the point in a program where OpenCL iterates through available platforms to find the Xilinx platform, finds all Xilinx devices within the platform, loads them into a vector called “devices” and then selects the specific device (in this case, it’s hard-coded to select device 0).

    std::vector<cl::Device> devices;
    cl::Device device;
    std::vector<cl::Platform> platforms;
    bool found_device = false;

    cl::Platform::get(&platforms);
    for(size_t i = 0; (i < platforms.size() ) & (found_device == false) ;i++){
        cl::Platform platform = platforms[i];
        std::string platformName = platform.getInfo<CL_PLATFORM_NAME>();
        if ( platformName == "Xilinx"){
            devices.clear();
            platform.getDevices(CL_DEVICE_TYPE_ACCELERATOR, &devices);
            if (devices.size()){
                // MB: If devices vector non-empty - list all available devices
                // and set device to specified device ID
                int device_id = 0;
                for(cl::Device device: devices){
                    std::cout << "\tDevice " << device_id++ << ": " << std::endl;
                    std::cout << "\t\tDevice Name: " << device.getInfo<CL_DEVICE_NAME>() << std::endl;
                }
                    device = devices[0];
                    found_device = true;
                    std::cout << "Using Device " << deviceID << ": " << device.getInfo<CL_DEVICE_NAME>() << "\n";
                    break;
            }
        }
    }

Modify the line in the above section that reads `device = devices[0];` to `device = devices[deviceID];`.

### Passing device as a vector list

A bit further on in the code, an OpenCL context is created using the device specified in line 21, as shown below:

    cl::Context context(device);
    cl::CommandQueue q(context, device, CL_QUEUE_PROFILING_ENABLE);

(From the Khronos documentation: “An OpenCL context is created with one or more devices. Contexts are used by the OpenCL runtime for managing objects such as command-queues, memory, program and kernel objects and for executing kernels on one or more devices specified in the context”)

In a typical Vitis example host code file, a program is created for the context, a vector list of devices and a per device list of binary objects, as shown below:
 
    cl::Program::Binaries bins;
    bins.push_back({buf,nb});
    devices.resize(1);
    cl::Program program(context, devices, bins);

The above code resizes the devices vector to a size of 1, so in this case only device 0 will ever be passed to the program creation. That's not an issue when you only have 1 device, but becomes a problem when you try to address any device other that device 0.

This can be fixed easily by simply passing the device variable through as a vector list:
    
    devices = {device} 
    cl::Program program(context, devices, bins);

When run, the application will now accept a device ID input argument and create a context and program for that device.

