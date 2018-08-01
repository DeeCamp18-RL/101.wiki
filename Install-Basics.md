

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
pip install --upgrade pip
```

### Tensorflow

[Documentation](https://www.tensorflow.org/install/install_linux?hl=zh-cn#installing_with_anaconda) |
[TF Binary URL](https://www.tensorflow.org/install/install_linux?hl=zh-cn#the_url_of_the_tensorflow_python_package)

```bash
conda create -n tensorflow pip python=3.6
source activate tensorflow
# gpu version
pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.9.0-cp36-cp36m-linux_x86_64.whl
# cpu version
pip install --ignore-installed --upgrade https://download.tensorflow.google.cn/linux/cpu/tensorflow-1.9.0-cp36-cp36m-linux_x86_64.whl
```
#### Tensorflow with GPU
[Documentation](http://www.tensorfly.cn/tfdoc/how_tos/using_gpu.html)
```
# 新建一个graph.
with tf.device('/cpu:0'):
  a = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[2, 3], name='a')
  b = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[3, 2], name='b')
c = tf.matmul(a, b)
# 新建session with log_device_placement并设置为True.
sess = tf.Session(config=tf.ConfigProto(log_device_placement=True))
# 运行这个op.
print sess.run(c)
```
You can see result below:
```
MatMul: (MatMul): /job:localhost/replica:0/task:0/device:GPU:2
2018-08-01 14:44:44.944607: I tensorflow/core/common_runtime/placer.cc:886] MatMul: (MatMul)/job:localhost/replica:0/task:0/device:GPU:2
a: (Const): /job:localhost/replica:0/task:0/device:GPU:2
2018-08-01 14:44:44.944632: I tensorflow/core/common_runtime/placer.cc:886] a: (Const)/job:localhost/replica:0/task:0/device:GPU:2
b: (Const): /job:localhost/replica:0/task:0/device:GPU:2
2018-08-01 14:44:44.944643: I tensorflow/core/common_runtime/placer.cc:886] b: (Const)/job:localhost/replica:0/task:0/device:GPU:2
[[22. 28.]
 [49. 64.]]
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

### OpenAI Gym

