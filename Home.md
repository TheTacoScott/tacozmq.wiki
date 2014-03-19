## Installation
### Linux Requirements
TacoZMQ comes bundled with all dependencies (64bit version only) it needs to run, but if you want or need to do things manually here are the dependencies:
* [Python 2.7](http://www.python.org/) or greater.
* [pyzmq 14.0.1](http://github.com/zeromq/pyzmq) or greater. Must have auth module.
* [libsodium 0.4.5](http://github.com/jedisct1/libsodium) or greater.
* [zeromq 4.0.3](http://zeromq.org) or greater.
 * Must be compiled with libsodium support for curve support.

## Simple Install Procedure 
You can follow the commands below to get TacoZMQ and all associated dependencies installed and running. Make yourself a working directory, move into that directory and execute the commands below to clone the newest release and start it up.

    git clone https://github.com/withorwithoutgod/tacozmq.git ~/tacozmq
    git clone https://github.com/zeromq/pyzmq.git ~/pyzmq-src
    cd ~/pyzmq-src
    python setup.py build --zmq=bundled
    cp -r ~/pyzmq/build/lib.linux-`uname -m`-2.7/zmq ~/tacozmq/zmq
    rm -rf ~/pyzmq-src #optional if you want to clean up this directory
    cd ~/tacozmq
    python tacozmq.py

## Custom Installation Procedure
Here are the steps I took to get the required packages on debian 7.1 (Wheezy)

    wget http://download.zeromq.org/zeromq-4.0.3.tar.gz
    wget --no-check-certificate https://download.libsodium.org/libsodium/releases/libsodium-0.4.5.tar.gz

You will then want to untar/unzip those someplace reasonable. 

##### TacoZMQ install
Make yourself a directory for TacoZMQ to reside in, move into that directory and execute the command below to clone the newest release.

    git clone https://github.com/withorwithoutgod/taconet.git .

##### libsodium install
You should install libsodium first. Move yourself into it's untar'd directory and run the following

    ./configure  
    make install

By default it puts it in a reasonable place that other packages will find.

##### zeromq install
If you use something like saltstack, or another application that uses zeromq, you will NOT want to install the newer version of zeromq in the default location. Below are some reasonable locations.

    ./configure --prefix=/opt/zmq4.0.3 --with-libsodium=/usr/local/lib/
    make install

##### pyzmq install
If you have to custom compile pyzmq, chances are you'll have to upgrade your version of cython. This can be accomplished by the command below. A more detailed guide can be found on the [pyzmq wiki](https://github.com/zeromq/pyzmq/wiki/Building-and-Installing-PyZMQ)

    sudo apt-get install python-dev
    pip install --upgrade cython

You'll then want to git clone the newest version of pyzmq to a working directory. Then you should compile it, but I would not recommend using the setup installer if you use something like saltstack, as it uses the pyzmq bindings. The below commands will build pyzmq, but not install it.

    git clone https://github.com/zeromq/pyzmq.git .
    python setup.py configure --zmq=/opt/zmq4.0.3
    python setup.py build

You'll then have to move some libraries around so TacoNET can see them, but things like salt can't.

    cd tacozmq-directory
    ln -s /where-you-built-pyzmq/pyzmq/build/lib.linux-x86_64-2.7/zmq/

You can run the below command to check the version TacoZMQ will see:

    python -c "import zmq; print zmq.pyzmq_version()"

## Running TacoZMQ 

You can run TacoZMQ while in the TacoZMQ directory with:

    python tacozmq.py

You can specify extra verbosity or for TacoZMQ to use a specific settings file like so:

    python tacozmq.py --verbose --config settings1.json

You can also utilize the help command for some general info on command line arguments:

    python tacozmq.py --help
