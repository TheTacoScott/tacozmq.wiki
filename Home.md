## Installation
### Linux
To install TacoNET you will will need to have the following dependencies met:
* [Python 2.6.6](http://www.python.org/) or greater.
* [pyzmq 14.0.1](http://github.com/zeromq/pyzmq) or greater. Must have auth module.
* [libsodium 0.4.5](http://github.com/jedisct1/libsodium) or greater.
* [zeromq 4.0.3](http://zeromq.org) or greater.
 * Must be compiled with libsodium support for curve support.

#### Debian Install
Here are the steps I took to get the required packages on debian 7.1 (Wheezy)
* pip install --upgrade cython
 * This may be required if you need to rebuild pyzmq.
* wget https://pypi.python.org/packages/source/p/pyzmq/pyzmq-14.0.1.tar.gz
* wget http://download.zeromq.org/zeromq-4.0.3.tar.gz
* wget --no-check-certificate https://download.libsodium.org/libsodium/releases/libsodium-0.4.5.tar.gz
* untar all
* libsodium ./configure
* zeromq ./configure --prefix=/opt/zmq4.0.3 --with-libsodium=/usr/local/lib/
* pyzmq git clone https://github.com/zeromq/pyzmq.git .
* python setup.py configure --zmq=/opt/zmq4.0.3
* python setup.py build
* cd working dir of taconet or whatever needs new version of zmq
* mkdir -p ~/.local/lib/python2.7/site-packages
* cd ~/.local/lib/python2.7/site-packages
* ln -s ~/github/pyzmq/build/lib.linux-x86_64-2.7/zmq/
