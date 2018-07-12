 ## First You must ensure that you have a Cuda enabled Nvidia GPU in your system. <br/>
If you have a cuda enabled GPU follow <br/>

 <br/>### Installing Nvidia Graphics Driver via apt-get  <br/>

 <br/>`$ sudo apt-get install nvidia-384 nvidia-modprobe` <br/> <br/>
, and then you will be prompted to disable Secure Boot. Select Disable. <br/>
Reboot your machine but enter BIOS to disable Secure Boot. <br/>
Afterwards, you can check the installation with the `$ nvidia-smi` command. <br/>

 <br/>### Install CUDA 9.0 via Runfile <br/>

 <br/>The CUDA runfile installer can be downloaded from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads) <br/>
What you download is a package the following three components: <br/>
* an NVIDIA driver installer, but usually of stale version; <br/>
* the actual CUDA installer; <br/>
* the CUDA samples installer; <br/>

 <br/>`$ chmod +x cuda_9.0.176_384.81_linux-run` <br/>
`$ ./cuda_9.0.176_384.81_linux-run --extract=$HOME` <br/>

 <br/>You should have unpacked three components:  <br/>
* `NVIDIA-Linux-x86_64-384.81.run` (1. NVIDIA driver that we ignore),  <br/>
* `cuda-linux.9.0.176-22781540.run` (2. CUDA 9.0 installer), and  <br/>
* `cuda-samples.9.0.176-22781540-linux.run` (3. CUDA 9.0 Samples). <br/>

 <br/>Execute the second one to install the CUDA Toolkit 9.0: <br/>
`$ sudo ./cuda-linux.9.0.176-22781540.run` <br/>
Scroll to the bottom by hitting 'd' and enter 'accept' to accept the license. <br/>
Next select all defaults. <br/>

 <br/>To verify our CUDA installation, install the sample tests by <br/>
`$ sudo ./cuda-samples.9.0.176-22781540-linux.run` <br/>

 <br/>After the installation finishes, configure the runtime library. <br/>
`$ sudo bash -c "echo /usr/local/cuda/lib64/ > /etc/ld.so.conf.d/cuda.conf"` <br/>
`$ sudo ldconfig` <br/>

 <br/>It is also recommended for Ubuntu users to append string `/usr/local/cuda/bin` to system file `/etc/environment` so that `nvcc` will be included in `$PATH`. This will take effect after reboot. To do that, you just have to <br/>
`$ sudo vim /etc/environment` <br/>
and then add `:/usr/local/cuda/bin` (including the ":") at the end of the PATH="/blah:/blah/blah" string (inside the quotes). <br/>
After a reboot, let's test our installation by making and invoking our tests: <br/>
`$ cd /usr/local/cuda-9.0/samples` <br/>
`$ sudo make` <br/>
It is a long process. <br/>
After it completes, run `deviceQuery` and `p2pBandwidthLatencyTest`: <br/>
`$ cd /usr/local/cuda/samples/bin/x86_64/linux/release` <br/>
`$ ./deviceQuery` <br/>

 <br/>The result of running `deviceQuery` should look something like this: <br/>
`./deviceQuery Starting...` <br/>
 `CUDA Device Query (Runtime API) version (CUDART static linking)` <br/>
`Detected 1 CUDA Capable device(s)` <br/>
`Device 0: "GeForce GTX 1060"` <br/>
  `CUDA Driver Version / Runtime Version          9.0 / 9.0` <br/>
  `CUDA Capability Major/Minor version number:    6.1` <br/>
  `Total amount of global memory:                 6073 MBytes (6367739904 bytes)` <br/>
  `(10) Multiprocessors, (128) CUDA Cores/MP:     1280 CUDA Cores` <br/>
  `GPU Max Clock rate:                            1671 MHz (1.67 GHz)` <br/>
  `Memory Clock rate:                             4004 Mhz` <br/>
  `Memory Bus Width:                              192-bit` <br/>
  `L2 Cache Size:                                 1572864 bytes` <br/>
  `Maximum Texture Dimension Size (x,y,z)         1D=(131072), 2D=(131072, 65536), 3D=(16384, 16384, 16384)` <br/>
  `Maximum Layered 1D Texture Size, (num) layers  1D=(32768), 2048 layers` <br/>
  `Maximum Layered 2D Texture Size, (num) layers  2D=(32768, 32768), 2048 layers` <br/>
  `Total amount of constant memory:               65536 bytes` <br/>
  `Total amount of shared memory per block:       49152 bytes` <br/>
  `Total number of registers available per block: 65536` <br/>
  `Warp size:                                     32` <br/>
  `Maximum number of threads per multiprocessor:  2048` <br/>
  `Maximum number of threads per block:           1024` <br/>
  `Max dimension size of a thread block (x,y,z): (1024, 1024, 64)` <br/>
  `Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)` <br/>
  `Maximum memory pitch:                          2147483647 bytes` <br/>
  `Texture alignment:                             512 bytes` <br/>
  `Concurrent copy and kernel execution:          Yes with 2 copy engine(s)` <br/>
  `Run time limit on kernels:                     Yes` <br/>
  `Integrated GPU sharing Host Memory:            No` <br/>
  `Support host page-locked memory mapping:       Yes` <br/>
  `Alignment requirement for Surfaces:            Yes` <br/>
  `Device has ECC support:                        Disabled` <br/>
  `Device supports Unified Addressing (UVA):      Yes` <br/>
  `Supports Cooperative Kernel Launch:            Yes` <br/>
  `Supports MultiDevice Co-op Kernel Launch:      Yes` <br/>
  `Device PCI Domain ID / Bus ID / location ID:   0 / 1 / 0` <br/>
  `Compute Mode:` <br/>
     `< Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >` <br/>
`deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 9.0, CUDA Runtime Version = 9.0, NumDevs = 1` <br/>
`Result = PASS` <br/>

 <br/>Cleanup: if `./deviceQuery` works, remember to `rm` the 4 files (1 downloaded and 3 extracted). <br/>

