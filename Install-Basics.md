

### Anaconda

[Download](https://www.anaconda.com/download/)

```bash
# download
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
# install
bash Anaconda3-5.2.0-Linux-x86_64.sh
# update h5py
conda install -c anaconda h5py -y
# update pip
pip install --upgrade pip -y
```

### Tensorflow

[Documentation](https://www.tensorflow.org/install/install_linux?hl=zh-cn#installing_with_anaconda) |
[TF Binary URL](https://www.tensorflow.org/install/install_linux?hl=zh-cn#the_url_of_the_tensorflow_python_package)

```bash
conda create -n tensorflow pip python=3.6
source activate tensorflow
# gpu version
pip install --ignore-installed --upgrade https://download.tensorflow.google.cn/linux/gpu/tensorflow_gpu-1.9.0-cp36-cp36m-linux_x86_64.whl
# cpu version
pip install --ignore-installed --upgrade https://download.tensorflow.google.cn/linux/cpu/tensorflow-1.9.0-cp36-cp36m-linux_x86_64.whl
```

### OpenAI Gym

### Check CUDA

```bash
# cuda
nvcc -V
# cudnn
cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2
```
