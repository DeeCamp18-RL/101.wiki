### Pre-install

[install doc](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)

```bash
# check cuda device
lspci | grep -i nvidia
gcc --version
sudo apt-get install linux-headers-$(uname -r)
```

### Install

```bash
sudo dpkg -i cuda-repo-<distro>_<version>_<architecture>.deb
sudo apt-key add /var/cuda-repo-<version>/7fa2af80.pub
sudo apt-get update
sudo apt-get install cuda
```

### Post

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}

sudo apt-get install g++ freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev
```

### Cudnn

```bash
sudo cp cuda/include/cudnn.h /usr/local/cuda/include
sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64
sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
```

### Check

```bash
# cuda
nvcc -V
# cudnn
cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2
```
