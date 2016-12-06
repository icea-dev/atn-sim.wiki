# Table of Contents
1. [Simulation Area](#simulation-area)
2. [Aircraft](#aircraft)
3. [1090 MHz Datalink](#1090-mhz-datalink)
4. [Surveillance Sensors](#surveillance-sensors)
    1. [ADS-B](#adsb)
    2. [Radar](#radar)
5. [Aircraft Kinematics](#aircraft-kinematics)

## Introduction

First, be sure that the core-emu daemon has been initialized:

```
$ sudo service core-daemon restart
```

Then, open the simulation GUI:

```
$ core-gui
```


### Simulation Area

To define the simulation area, go to **Canvas > Size/Scale...** and adjust the parameters accordingly. The main attributes are:

- Scale
- Reference point

The _Scale_ parameter maps screen pixels to real world distance (in meters). For simulations covering a small area, we recommend to use *12000.0* m, but you can adjust according to your experiment needs.

The _Reference Point_ parameter includes the reference pixels on screen (usually X=0 and Y=0), and the corresponding latitude and longitude in decimal degrees.
The _altitude_ parameter refers to the default/initial altitude of all nodes for the simulation. After these settings, press _Apply_ to confirm the new parameters. 

In the example below, the simulation area was set to be on the São Paulo region.

![Simulation Area](https://github.com/icea-dev/atn-sim/wiki/figs/sim_area.png)


### Aircraft

> ![Aircraft node](https://github.com/icea-dev/atn-sim/wiki/figs/aircraft.png) 

To create aircraft nodes to the simulation and configure their data link, 
click on _network layer virtual nodes_ toolbar and select _aircraft_.
Then, just click on the canvas to create a new aircraft node.

![Add aircraft node](https://github.com/icea-dev/atn-sim/wiki/figs/aircraft_toolbox.png)

By default, aircraft nodes come with _GPSd_ and _AdsbOut_ services enabled.
The _GPSd_ service provides a GPS device to the node, which can be read using `cgps` command on node's console (during the simulation).
The _AdsbOut_ service adds an ADS-B Out transmitter to the node.

### 1090 MHz Datalink

In order to enable the ADS-B communication between aircraft nodes and ground stations and/or other aircraft, 
it is necessary to create a _wireless LAN_ and link all aircraft and ground stations to it.

![Wireless LAN Toolbox](https://github.com/icea-dev/atn-sim/wiki/figs/wlan_toolbox.png)

This can be done by clicking on _link layer nodes_ toolbox, select _wireless LAN_, then click on any area on the canvas to create the
wireless LAN node in the simulation (e.g., wlan12). Then, you have to adjust it to match
a 1090 MHz channel (the one used for ADS-B communication).

Double click on the wireless LAN. It will display an image like the one below:

![Wireless LAN  config](https://github.com/icea-dev/atn-sim/wiki/figs/wlan_config.png)

Change IPv4 subnet to /24 or /16 network, depending on the number of aircraft on your simulation. For instance, a _/24_ network can cover up to 252 aircraft, and a _/16_ up to 65534.
Then, click on _EMANE_ tab and select the _rfpipe_ EMANE model. 

![RF Pipe](https://github.com/icea-dev/atn-sim/wiki/figs/wlan_rfpipe.png)

After, click on _rfpipe options_ button. This will display another configuration window. Click on _Universal PHY Parameters_ and adjust the following parameters
as presented below:
- _rf bandiwidth (Hz)_: 1M
- _frequency (Hz)_: 1.090G
- _frequency of interest (Hz)_: 1.090G
- _transmit power (dBm)_: 50
- _antenna gain (dBi)_: 5.5
- _path loss mode_: freespace

You configuration should look as follows:

![EMANE](https://github.com/icea-dev/atn-sim/wiki/figs/wlan_emane.png)

Press_Apply_ to save the new configuration. Finally, click on _link tool_ and drag a line from the nodes to the _wireless LAN_ (represented by a cloud).
 
![Link nodes to WLAN](https://github.com/icea-dev/atn-sim/wiki/figs/wlan_alllinked.png)

### Surveillance Sensors

According to DoD, air surveillance is defined as
> "The systematic observation of airspace by electronic, visual or other means, primarily for the purpose of identifying and determining the movements of aircraft and missiles, friendly and enemy, in the airspace under observation."

The simulator comes with two surveillance sensors: radar and ADS-B. In the following sections, it is presented how to configure both sensors for your experiment.

#### ADS-B

> ![ADS-B](https://github.com/icea-dev/atn-sim/wiki/figs/basestation.png)

The ADS-B technology is divided in two submodules: ADS-B Out and ADS-B In. The ADS-B Out refers to the ADS-B transmitter, usually located on aircraft or airport ground vehicles. The ADS-B In submodule refers to the receiver, usually located on ground stations that forwards the received messages to the Air Traffic Control (ATC) center.

In the simulator, the _ground station_ node is the one that comes with _AdsbIn_ service enabled, which plays the role of an ADS-B In device (receiver), capturing and forwarding all received ADS-B messages to one or more custom destinations.

There are three different supported destinations to which the _ground station_ can forward the received messages to:
- DUMP 1090 (`type=dump1090`)
- MySQL database (`type=database`)
- Asterix Server (`type=asterix`)

The _AdsbIn_ service requires an input configuration file called _adsbin.cfg_, which is automatically created with 
default parameters. The following sections present how to adjust the _adsbin.cfg_ file according to your
desired experiment.

![ADS-B Config](https://github.com/icea-dev/atn-sim/wiki/figs/adsb_config.png)

##### Dump 1090

Dump 1090 is a popular ADS-B decoder and visualizer especially designed to work with RTLSDR devices (IPTV receivers).

In order to send data to Dump 1090 software, there are three mandatory parameters: _type_, _server_, and _port_. The _type_ should be set to `dump1090`,
which instructs the _ground station_ to encode the received messages in a format compatible with the Dump 1090 software.
The _server_ parameter must contain the IP address of the Dump 1090 server. The _port_ parameter is the TCP port where
Dump 1090 is listening incoming connections.

```
[General]
id = n4
destinations = dumpsrv

[dumpsrv]
type = dump1090
server = 10.0.2.10
port = 30001
```

##### Database

For _database_ type, there are four mandatory parameters: _type_, _server_, _dbname_, _dbuser_, and _dbpass_. 
The _type_ should be set to `database`, which instructs the _ground station_ to encode the received messages in SQL 
format. The _server_ parameter is the IP address of the MySQL server. The _dbname_ parameter is the database name where the
_ground station_ will connect to. The _dbuser_ and _dbpass_ are, respectively, the user name and password to connect
to the database.

```
[General]
id = n4
destinations = mysqlsrv

[mysqlsrv]
type = database
server = 172.17.255.254
dbname = atn_sim
dbuser = atn_sim
dbpass = atn_sim
```

All received messages will be stored in a table called `adsb_messages`, holding the following attributes:
- message: the raw message received by the ADS-B In device.
- sensor: the sensor identification tag, usually the node name of the _ground station_.
- time of arrival: the clock time a signal has reached the receiver's antenna.
- time of creation: the time a message was recorded in the database.

During installation script, a MySQL server is configured on your host machine, and a database called _atn_sim_ is created.
In the virtual environment, the _ground station_ can access your host's MySQL server through the IP 172.17.255.254. 

##### Asterix Cat 21

For _asterix_ type, there are three mandatory parameters: _type_, _server_, and _port_. The _type_ should be set to `asterix`.
The _server_ is the IP address of the _Asterix Server_, which translates Mode S ES 1090 messages into Asterix Cat. 21.
The _port_ is the UDP port that the _Asterix Server_ is awaiting messages.

```
[General]
id = n4
destinations = asterixsrv

[asterixsrv]
type = asterix
server = 127.0.0.1
port = 40004
```

You need to enable the _AsterixServer_ service on the _ground station_ node to be able to forward Asterix Cat 21 messages to air traffic control center.
This service has another configuration file called _asterixserver.cfg_, which has four mandatory parameters: _sic_, 
_port_, _txport_, and _net_.

```
; asterixserver.cfg
[General]
sic = 4
port = 40004
txport = 50004
net = 172.16.0.255
```
The _sic_ parameter is the _system identification code_ of the ADS-B sensor. The _port_ parameter is the UDP port where
the server is waiting for incoming ADS-B messages in Mode S ES 1090 format. Be sure that the _port_ parameter on 
_asterixserver.cfg_ is the same that the _port_ parameter on _adsbin.cfg_. The _net_ and _txport_ parameters are,
respectively, the IP address and port of the destination where to forward the Asterix Cat 21 messages.

##### Multiple Destinations

It is possible to forward messages to several destinations usin a single instance of _ground station_. To do so, just add new targets to `destinations`
parameter, separated by a blank space.

```
[General]
id = n4
destinations = dst01 dst02 dst03

[dst01]
type = dump1090
server = 10.0.2.10
port = 30001

[dst02]
type = database
server = 172.17.255.254
dbname = atn_sim
dbuser = atn_sim
dbpass = atn_sim

[dst03]
type = asterix
server = 10.0.1.2
port = 40005
```

##### Topic on ADS-B Security

The ADS-B technology is easily spoofed. To see that, click on _network layer virtual nodes_ toolbox
and select the PC node. Then, click on the canvas to create the new node.

During the simulation, double click on this PC node to open its console and execute the `adsb_ghost` script:
 
```
cd /opt/atn-sim/bin/
./adsb_ghost --rewrite-icao24 --flood
```

Then, just wait to see ghost aircraft popping up on DUMP 1090 screen.
 
![Radar](https://github.com/icea-dev/atn-sim/wiki/figs/ghost_dump1090.png)
 
#### Radar

> ![Radar](https://github.com/icea-dev/atn-sim/wiki/figs/radar.png)

The _radar_ node comes with _Radar_ service enabled, which implements primary and secundary surveillance radar.
This service demands a configuration file called `radar.cfg`. It is divided in three sections: _Location_, _PSR_, _Network_.

The _Location_ section has three parameters: _latitude_, _longitude_, _altitude_. 
The _latitude_ and _longitude_ are the coordinates in decimal degrees where the radar should be precisely located.
When the simulation starts, the radar will be placed automatically on the _latitude_ and _longitude_ location set on those fields.
The _altitude_ is the altitude in meters of the radar.

```
[Location]
latitude = -15.8708333
longitude = -47.9169444
altitude = 10

[PSR]
psr_horizontal_coverage = 80
ssr_horizontal_coverage = 200
vertical_coverage = 60000
min_angle = 0
max_angle = 85
sweep_time = 4.0

[Network]
destination = 172.16.0.255
port = 20004
mode = broadcast
protocol = asterix
```

The _PSR_ section has six parameters: _ssr_horizontal_coverage_, _psr_horizontal_coverage_, _vertical_coverage_, _min_angle_, _max_angle_, _sweep_time_. Below there are the explanation of each parameter:

- _psr_horizontal_coverage_: the coverage radius in Nautical Miles (NM) of the primary surveillance radar (PSR). Any aircraft outside this range will not be detected by the PSR.
- _ssr_horizontal_coverage_: the coverage radius in NM of the secondary surveillance radar (SSR). Any aircraft beyond this range will not be detected by the SSR.
- _vertical_coverage_: the maximum height in feet an aircraft should be to be detected by the radar.
- _min_angle_: The minimun angle between the aircraft and the radar, so that the aircraft is detected.
- _max_angle_: The maximum angle between the aircraft and the radar, so that the aircraft is detected.
- _sweep_time_: the rotation time (in sec) of the radar.

 
The _Network_ section has four parameters: _destination_, _port_, _mode_, and _protocol_. The _destination_ is the IP address to which the detected tracks will be forwarded to.
Likewise, the _port_ is the transport layer port used to delivery the tracks. The _mode_ parameter can assume two values: `unicast` or `broadcast`. 
The protocol can also assume two values: `asterix` or `icea`. If _asterix_ is chosen, the radar will forward messages
in Asterix Cat. 34 and Cat. 48. If _icea_ is chosen, then it will forward messages in ICEA protocol format.


### Aircraft Kinematics

To fly around the aircraft nodes, there is sub module called _ptracks_ that handles all the kinematics and provides
an interface to control the aircraft nodes (take off, landing, route change, etc.). Then, it is necessary to tell
which _exercise_ is going to be executed, and also to map the nodes to the tracks generated by _ptracks_.

To do so, it is required to create a special node in the simulation called _Track Server_. Click on _network layer virtual nodes_ toolbox,
select _host_ and click on the canvas. Then, select the _link tool_ and connect the new host to any wireless LAN node.

After, double click on the host, click on \[_Services...\]_ button, and enable the _TrackServer_ service. This service requires a configuration
file called _track_server.cfg_, which is divided in two sections: _Database_ and _Tracks_.

```
[Database]
db_host = 172.17.255.254
db_name = atn_sim
db_user = atn_sim
db_pass = atn_sim

[Tracks]
server = 172.17.255.254
port = 5006
exercise = SPRINT5
n1 = 1
n2 = 2
n3 = 5
...

```

The _Database_ section contains four parameters: _db_host_, _db_name_, _db_user_, and _db_pass_. The _TrackServer_ reads the track evolution from the _ptracks_ and record it to a shared memory in the MySQL server.

The _Tracks_ section contains the following parameters: _server_, _port_, and _exercise_. The _server_ and _port_ parameters informs where ptracks is broadcasting the tracks information. The _exercise_ is the name of the exercise to be initialized by the ptracks, so that the aircraft can move automatically.  

In addition, you need to map the nodes to track numbers in the ptracks. To do so, just add the `node name = track number` to section _Tracks_ (e.g., `n3=5`). This way, the simulator will instruct the node to listen and obey commands of a specific track.

Below there is a brief overview of the architecture of _Track Server_.
 
![Track Server Architecture](https://github.com/icea-dev/atn-sim/wiki/figs/trackserver.jpg)

For more information about how to build new exercises on ptracks, please refer to the proper documentation [here](https://github.com/icea-dev/ptracks/wiki/Creating-Air-Traffic).
