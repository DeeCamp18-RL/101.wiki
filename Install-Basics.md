

### Anaconda

[Download](https://www.anaconda.com/download/)

```bash
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
```

### Tensorflow

[Documentation](https://www.tensorflow.org/install/install_linux?hl=zh-cn#installing_with_anaconda) |
[TF Binary URL](https://www.tensorflow.org/install/install_linux?hl=zh-cn#the_url_of_the_tensorflow_python_package)

```bash
conda create -n tensorflow pip python=3.6
source activate tensorflow
pip install --ignore-installed --upgrade tfBinaryURL
```

### OpenAI Gym

### Check CUDA

```bash
nvcc -V

```
