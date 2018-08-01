

## Anaconda

[Download](https://www.anaconda.com/download/)

```bash
# download
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
# install
bash Anaconda3-5.2.0-Linux-x86_64.sh
# update h5py
conda install -c anaconda h5py -y
# update pip
pip install --upgrade pip
```

## Tensorflow

[Documentation](https://www.tensorflow.org/install/install_linux?hl=zh-cn#installing_with_anaconda) |
[TF Binary URL](https://www.tensorflow.org/install/install_linux?hl=zh-cn#the_url_of_the_tensorflow_python_package)

```bash
conda create -n tensorflow pip python=3.6
source activate tensorflow
# gpu version
pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.9.0-cp36-cp36m-linux_x86_64.whl
# cpu version
pip install --ignore-installed --upgrade https://download.tensorflow.google.cn/linux/cpu/tensorflow-1.9.0-cp36-cp36m-linux_x86_64.whl
# if there's warn on numpy when import tensorflow
pip uninstall numpy
conda install -c anaconda numpy
```

[Check Tensorflow with GPU](http://www.tensorfly.cn/tfdoc/how_tos/using_gpu.html)

```
import tensorflow as tf
with tf.device('/gpu:0'):
  a = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[2, 3], name='a')
  b = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[3, 2], name='b')
c = tf.matmul(a, b)
sess = tf.Session(config=tf.ConfigProto(log_device_placement=True))
print(sess.run(c))
```

If you want to remove tensorflow environment

```bash
conda remove --name tensorflow --all
```

To filter out some warning

```python
import warnings
warnings.filterwarnings("ignore", message="numpy.dtype size changed")
warnings.filterwarnings("ignore", message="numpy.ufunc size changed")
```

## [OpenAI Gym](https://github.com/openai/gym)

minimal install

```bash
git clone git@github.com:openai/gym.git
cd gym
pip install -e .
```