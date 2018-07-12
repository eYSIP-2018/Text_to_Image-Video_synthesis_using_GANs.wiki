 ## First You must ensure that you have a Cuda enabled Nvidia GPU in your system. <br/>
If you have a cuda enabled GPU follow  <br/>
## Installing Nvidia Graphics Driver via apt-get   <br/>
`$ sudo apt-get install nvidia-384 nvidia-modprobe` <br/>
, and then you will be prompted to disable Secure Boot. Select Disable. <br/>
Reboot your machine but enter BIOS to disable Secure Boot. <br/>
Afterwards, you can check the installation with the `$ nvidia-smi` command.  <br/>
## Install CUDA 9.0 via Runfile  <br/>
The CUDA runfile installer can be downloaded from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads) <br/>
What you download is a package the following three components: <br/>
1 an NVIDIA driver installer, but usually of stale version; <br/>
2 the actual CUDA installer; <br/>
3 the CUDA samples installer;  <br/> <br/>
To extract them, execute the runfile installer
`$ chmod +x cuda_9.0.176_384.81_linux-run` <br/>
`$ ./cuda_9.0.176_384.81_linux-run --extract=$HOME`  <br/>
You should have unpacked three components:  <br/>
1 `NVIDIA-Linux-x86_64-384.81.run` (1. NVIDIA driver that we ignore),  <br/>
2 `cuda-linux.9.0.176-22781540.run` (2. CUDA 9.0 installer), and  <br/>
3 `cuda-samples.9.0.176-22781540-linux.run` (3. CUDA 9.0 Samples).  <br/> <br/>
Execute the second one to install the CUDA Toolkit 9.0: <br/>
`$ sudo ./cuda-linux.9.0.176-22781540.run` <br/>
Scroll to the bottom by hitting 'd' and enter 'accept' to accept the license. <br/>
Next select all defaults.  <br/>To verify our CUDA installation, install the sample tests by <br/>
`$ sudo ./cuda-samples.9.0.176-22781540-linux.run`  <br/> <br/>
After the installation finishes, configure the runtime library. <br/>
`$ sudo bash -c "echo /usr/local/cuda/lib64/ > /etc/ld.so.conf.d/cuda.conf"` <br/>
`$ sudo ldconfig`  <br/>It is also recommended for Ubuntu users to append string `/usr/local/cuda/bin` to system file `/etc/environment` so that `nvcc` will be included in `$PATH`. This will take effect after reboot. To do that, you just have to <br/>
`$ sudo vim /etc/environment` <br/>
and then add `:/usr/local/cuda/bin` (including the ":") at the end of the PATH="/blah:/blah/blah" string (inside the quotes). <br/><br/><br/>
After a reboot, let's test our installation by making and invoking our tests: <br/>
`$ cd /usr/local/cuda-9.0/samples` <br/>
`$ sudo make` <br/>
It is a long process. <br/>
After it completes, run `deviceQuery` and `p2pBandwidthLatencyTest`: <br/>
`$ cd /usr/local/cuda/samples/bin/x86_64/linux/release` <br/>
`$ ./deviceQuery`  <br/>
Cleanup: if `./deviceQuery` works, remember to `rm` the 4 files (1 downloaded and 3 extracted).  <br/>
 <br/>