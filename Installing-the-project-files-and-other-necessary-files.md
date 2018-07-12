 ## First You must ensure that you have a Cuda enabled Nvidia GPU in your system.
if you have a cuda enabled GPU follow

### Installing Nvidia Graphics Driver via apt-get 

`$ sudo apt-get install nvidia-384 nvidia-modprobe`
, and then you will be prompted to disable Secure Boot. Select Disable.
Reboot your machine but enter BIOS to disable Secure Boot.
Afterwards, you can check the installation with the `$ nvidia-smi` command.

### Install CUDA 9.0 via Runfile

The CUDA runfile installer can be downloaded from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads)
What you download is a package the following three components:
* an NVIDIA driver installer, but usually of stale version;
* the actual CUDA installer;
* the CUDA samples installer;

`$ chmod +x cuda_9.0.176_384.81_linux-run`
`$ ./cuda_9.0.176_384.81_linux-run --extract=$HOME`

You should have unpacked three components: 
* `NVIDIA-Linux-x86_64-384.81.run` (1. NVIDIA driver that we ignore), 
* `cuda-linux.9.0.176-22781540.run` (2. CUDA 9.0 installer), and 
* `cuda-samples.9.0.176-22781540-linux.run` (3. CUDA 9.0 Samples).

Execute the second one to install the CUDA Toolkit 9.0:
`$ sudo ./cuda-linux.9.0.176-22781540.run`
Scroll to the bottom by hitting 'd' and enter 'accept' to accept the license.
Next select all defaults.

To verify our CUDA installation, install the sample tests by
`$ sudo ./cuda-samples.9.0.176-22781540-linux.run`

After the installation finishes, configure the runtime library.
`$ sudo bash -c "echo /usr/local/cuda/lib64/ > /etc/ld.so.conf.d/cuda.conf"`
`$ sudo ldconfig`

It is also recommended for Ubuntu users to append string `/usr/local/cuda/bin` to system file `/etc/environment` so that `nvcc` will be included in `$PATH`. This will take effect after reboot. To do that, you just have to
`$ sudo vim /etc/environment`
and then add `:/usr/local/cuda/bin` (including the ":") at the end of the PATH="/blah:/blah/blah" string (inside the quotes).
After a reboot, let's test our installation by making and invoking our tests:
`$ cd /usr/local/cuda-9.0/samples`
`$ sudo make`
It is a long process.
After it completes, run `deviceQuery` and `p2pBandwidthLatencyTest`:
`$ cd /usr/local/cuda/samples/bin/x86_64/linux/release`
`$ ./deviceQuery`

The result of running `deviceQuery` should look something like this:
`./deviceQuery Starting...`
 `CUDA Device Query (Runtime API) version (CUDART static linking)`
`Detected 1 CUDA Capable device(s)`
`Device 0: "GeForce GTX 1060"`
  `CUDA Driver Version / Runtime Version          9.0 / 9.0`
  `CUDA Capability Major/Minor version number:    6.1`
  `Total amount of global memory:                 6073 MBytes (6367739904 bytes)`
  `(10) Multiprocessors, (128) CUDA Cores/MP:     1280 CUDA Cores`
  `GPU Max Clock rate:                            1671 MHz (1.67 GHz)`
  `Memory Clock rate:                             4004 Mhz`
  `Memory Bus Width:                              192-bit`
  `L2 Cache Size:                                 1572864 bytes`
  `Maximum Texture Dimension Size (x,y,z)         1D=(131072), 2D=(131072, 65536), 3D=(16384, 16384, 16384)`
  `Maximum Layered 1D Texture Size, (num) layers  1D=(32768), 2048 layers`
  `Maximum Layered 2D Texture Size, (num) layers  2D=(32768, 32768), 2048 layers`
  `Total amount of constant memory:               65536 bytes`
  `Total amount of shared memory per block:       49152 bytes`
  `Total number of registers available per block: 65536`
  `Warp size:                                     32`
  `Maximum number of threads per multiprocessor:  2048`
  `Maximum number of threads per block:           1024`
  `Max dimension size of a thread block (x,y,z): (1024, 1024, 64)`
  `Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)`
  `Maximum memory pitch:                          2147483647 bytes`
  `Texture alignment:                             512 bytes`
  `Concurrent copy and kernel execution:          Yes with 2 copy engine(s)`
  `Run time limit on kernels:                     Yes`
  `Integrated GPU sharing Host Memory:            No`
  `Support host page-locked memory mapping:       Yes`
  `Alignment requirement for Surfaces:            Yes`
  `Device has ECC support:                        Disabled`
  `Device supports Unified Addressing (UVA):      Yes`
  `Supports Cooperative Kernel Launch:            Yes`
  `Supports MultiDevice Co-op Kernel Launch:      Yes`
  `Device PCI Domain ID / Bus ID / location ID:   0 / 1 / 0`
  `Compute Mode:`
     `< Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >`
`deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 9.0, CUDA Runtime Version = 9.0, NumDevs = 1`
`Result = PASS`

Cleanup: if `./deviceQuery` works, remember to `rm` the 4 files (1 downloaded and 3 extracted).


