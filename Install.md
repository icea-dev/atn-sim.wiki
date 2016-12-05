# Table of Contents

1. [Quick Install](#quick-install)
2. [Detailed Install](#detailed-install)

## Installation

This guide intended to help you to download and install the simulator, including all required softwares that are used in conjunction with it.

### Quick Install

The following procedures were tested on Ubuntu 12.04 and Ubuntu 14.04. If that is not your case, please refer to section [Detailed Install](#detailed-install).

```
git clone --recursive https://github.com/contemmcm/atn-sim
cd atn-sim
sudo make deps
make all
sudo make install
```

### Detailed Install

#### Requirements

##### Dump 1090
```
sudo apt-get install librtlsdr-dev librtlsdr0 rtl-sdr libusb-1.0-0-dev libusb-1.0-0
```

Please, refer to https://github.com/MalcolmRobb/dump1090 for more information on this project.

##### Common Open Research Emulator (CORE)
```
sudo apt-get install bash bridge-utils ebtables iproute libev-dev python tcl8.5 tk8.5 \
        libtk-img autoconf automake gcc make python-dev libreadline-dev pkg-config \
        imagemagick help2man python-sphinx
```

Please, refer to https://github.com/coreemu/core for more information on this project.

##### Extendable Mobile Ad-hoc Network Emulator (EMANE)
```
sudo apt-get install gcc g++ autoconf automake libtool libxml2-dev libprotobuf-dev \
    python-protobuf libpcap-dev libpcre3-dev uuid-dev libace-dev python-stdeb \
    debhelper pkg-config python-lxml python-setuptools protobuf-compiler
```

Please, refer to https://github.com/adjacentlink/emane for more information on this project.


##### General 
```
sudo apt-get install git ssh iperf tshark tcpdump nmap traceroute gpsd \
    gpsd-clients ircd-irc2 xchat python-geopy python-numpy python-pip \
    python-mysqldb python-mysql.connector mysql-server python-matplotlib \
    python-scipy python-netifaces python-ipcalc libnl1 quagga mysql-proxy \
    python-mpi4py python-qt4
```

Install _gps3_ using pip to ensure the usage of the lastest version of it.

```
sudo pip install gps3
```

For wireless routing, install the Mobile Routing variant of Quagga (`quagga-mr`):

```
wget http://downloads.pf.itd.nrl.navy.mil/ospf-manet/quagga-0.99.21mr2.2/quagga-mr_0.99.21mr2.2_amd64.deb
sudo dpkg -i quagga-mr_0.99.21mr2.2_amd64.deb
```

### Download and Setup

```
cd /opt
git clone https://github.com/contemmcm/atn-sim
```

Add the simulator to the Python PATH.

```
cd /opt/atn-sim
sudo ln -s /opt/atn-sim/atn/ /usr/local/lib/python2.7/dist-packages/atn
```

Configure CORE to load the custom services of the simulator:

```
sudo rm -rf /etc/core
rm -rf ~/.core
sudo ln -s `pwd`/configs/core/etc/ /etc/core
ln -s /opt/atn-sim/configs/core/home ~/.core
```

Setup the database

```
cd /opt/atn-sim/configs/db
sudo ./setup.sh
```

Enable boot-time startup:

```
$ sudo update-rc.d core-daemon defaults
$ sudo update-rc.d ptracks-net defaults
```


## Using ATN-SIM

First, initialize the core-emu service and _ptracks_ network listener:

```
$ sudo service core-daemon start
$ sudo service ptracks-net start
```

Finally, open the simulation GUI:

```
$ core-gui
```

You can give a try on the scenario `configs/scenarios/DEMO1970.imn`.