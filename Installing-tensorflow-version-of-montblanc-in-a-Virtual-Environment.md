# Setting up the Virtual Environment

If you want to access python packages installed by apt (e.g. meqtrees or pyqt4), use the `--system-site-packages` option. Also upgrade pip setuptools and wheel.

```bash
     $ cd $HOME
     $ virtualenv --system-site-packages $HOME/venv/mb
     $ source $HOME/venv/mb/bin/activate
(mb) $ pip install -U pip setuptools wheel
```

# Install TensorFlow in the venv

Download a (CPU or GPU) ``.whl`` from https://www.tensorflow.org/get_started/os_setup and install it with

```
$ pip install -I -U filename.whl
```


# Checkout out the rime-tf branch

```bash
(mb) $ git clone https://github.com/ska-sa/montblanc
(mb) $ cd $HOME/montblanc
(mb) $ git checkout rime-tf
```

# Install montblanc in development mode

This means that the montblanc install in the virtual environment points back to the `$HOME/montblanc` source folder rather than hosting a fresh copy. Also install the GPU version of tensorflow. The CPU version can be found at [this](https://www.tensorflow.org/get_started/os_setup) link.

```bash
(mb) $ python setup.py develop
(mb) $ pip install -I -U https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-0.12.0rc1-cp27-none-linux_x86_64.whl
```

# Build the tensorflow RIME ops

Try testing one

```bash
(mb) $ cd $HOME/montblanc/montblanc/impl/rime/tensorflow/rime_ops
(mb) $ make clean && make -j 8
(mb) $ python test_sum_coherencies.py
```

The above test will fail if the GPU version is not installed