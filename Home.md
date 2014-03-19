## Installation
### Linux Requirements

* [Python 2.7](http://www.python.org/) or greater.
* [pyzmq 14.0.1](http://github.com/zeromq/pyzmq) or greater. Must have auth module.
* [libsodium 0.4.5](http://github.com/jedisct1/libsodium) or greater.
* [zeromq 4.0.3](http://zeromq.org) or greater.
 * Must be compiled with libsodium support for curve support.
* A good build enviroment, so you'll need your distro's equivalent of the following packages
 * **build-essential**
 * **python-dev**
* If you have an outdated version of cython, you'll also need the following packages
 * **python-pip**

Below is a command that will get all the dependicies you need on debian

    sudo apt-get build-essential python-dev python-pip

## Install Procedure 
You can follow the commands below to get TacoZMQ and all associated dependencies installed and running. This assumes you want TacoZMQ installed in your home directory, you can change the paths around if you want, or move it at the end of this process.

    git clone https://github.com/withorwithoutgod/tacozmq.git ~/tacozmq
    git clone https://github.com/zeromq/pyzmq.git ~/pyzmq-src
    cd ~/pyzmq-src
    python setup.py build --zmq=bundled
    cp -r ~/pyzmq/build/lib.linux-`uname -m`-2.7/zmq ~/tacozmq/zmq
    rm -rf ~/pyzmq-src #optional if you want to clean up this directory
    cd ~/tacozmq
    python tacozmq.py
If you get an error about your version of cython being out of date, you may need to install/update your verison of cython and your python development files. You can replace apt-get with your distro specific package manager.

    sudo pip install --upgrade cython 

## Running TacoZMQ 

You can run TacoZMQ while in the TacoZMQ directory with:

    python tacozmq.py

You can specify extra verbosity or for TacoZMQ to use a specific settings file like so:

    python tacozmq.py --verbose --config settings1.json

You can also utilize the help command for some general info on command line arguments:

    python tacozmq.py --help
