First set up development environment as guide by tensile [wiki] (https://github.com/ROCm/Tensile/wiki)
However this wiki kind of old ,therefore we need update those software.

Set up Ubuntu 22.04.03 ( windows not able to run due to lack of environment ,we will to tuning on our gpu host machine in linux )

1 , set up rocm .


```
sudo apt update && sudo apt install -y curl git vim ffmpeg gfortran libstdc++-12-dev cockpit openssh-server
sudo apt install "linux-headers-$(uname -r)" "linux-modules-extra-$(uname -r)"
sudo usermod -a -G render,video $LOGNAME # Adding current user to Video, Render groups. See prerequisites.
wget https://repo.radeon.com/amdgpu-install/6.1.1/ubuntu/jammy/amdgpu-install_6.1.60101-1_all.deb
sudo apt install ./amdgpu-install_6.1.60101-1_all.deb
sudo apt update
sudo apt install amdgpu-dkms
sudo apt install rocm

```
```
sudo reboot 
```
Then check info if the rocm correct install

```
rocminfo
```

2 , Now we use rocblas set up to get the set up .
by 
```
git clone -b release/rocm-rel-6.1.1 https://github.com/ROCm/rocBLAS.git

cd rocBLAS
```
run 
```
./install.sh -d
```
After done , we are basic set up the environment .
Now we move the the wiki guide .

Ubuntu: `sudo apt install python3 python3-yaml libomp-dev libboost-program-options-dev libboost-filesystem-dev libtinfo-dev`
* [joblib](https://joblib.readthedocs.io/en/latest/) library: `pip install joblib` (or possibly `pip3 install joblib`)

# Optional Dependency
* Ubuntu: `sudo apt install libmsgpack-dev` if you're using the msgpack backend
* Ubuntu: `sudo apt install libtinfo-dev` if you're using the YAML backend \

its better to download both .

`sudo apt install cmake`


Then , download llvm . we install llvm-17 which is compatible with rocm so far .

```

wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -
sudo add-apt-repository "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-17 main"
sudo apt-get update

```
sudo apt-get install -y clang-17 lldb-17 lld-17
```

if report error ,saying there is missing link for msgpack
```
pip install msgpack 

```

now , we set up the envrionment .

```
```
git clone https://github.com/ROCmSoftwarePlatform/Tensile

cd tensile 
```
A sample tuning file can be found in ./Tensile/Configs/rocblas_sgemm_example.yaml. 


This file generates a library for gfx1030. If you are running on a different architecture, you will first need to edit the line that says ArchitectureName: "gfx1030" at the bottom of the file. change Device ID to your gpu's Device ID . get it by `rocminfo` Then, you can run the benchmark as follows:

mkdir build
cd build
../Tensile/bin/Tensile ../Tensile/Configs/rocblas_sgemm_example.yaml ./

After about 1 minute of benchmarking, Tensile will output a yaml file with the winning kernels. This file contains the results of the winning kernels in the 3_LibraryLogic directory. Spreadsheets and yaml files with the Benchmark Data for all kernels are available in the 2_BenchmarkData directory.

if there is any erro



