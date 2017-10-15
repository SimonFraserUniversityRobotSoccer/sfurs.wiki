## 2D Simulator Setup

### Install:
1. ***[Robocup Soccer Simulator Server](https://github.com/rcsoccersim/rcssserver/releases)***
  * To install on CSIL:
    1. Download the latest release from above. 
    2. Untar with 'tar -xf *filename*'
    3. Run ' ./configure --prefix="/home/$USER/rcss" ' (Sets it up to install into rcss folder in your home directory)
    4. Run 'make' and then 'make install' - you should have the server runnable in ~/home/$USER/rcss/bin
  * On personal Ubuntu machine (16.10) I had to 'apt install libboost-all-dev bison boost'. 
2. ***[Robocup Soccer Simulator Monitor](https://github.com/rcsoccersim/rcssmonitor/releases)***
  * A little bit of tweaking needed to install on CSIL machines.
    1. Download latest release from above link, untar it and navigate to directory.
    2. Download [csil_rcss_monitor_install.sh](https://github.com/djlrevic/mishmash/blob/master/csil_rcss_monitor_install.sh) into that source directory. 
    3. Run 'chmod +x csil_rcss_monitor_install.sh' if neccessary and then './csil_rcss_monitor_install.sh' to install. 
      *It runs ./configure --prefix="/home/$USER/rcss", points some libraries at the versions installed in CSIL, then make and make install's to your home directory (file to run is in /home/$USER/rcss/bin) 
    * Personal machines will need QT4, C++ dev packages. 

* [Sourceforge Help Forum](https://sourceforge.net/p/sserver/discussion/)
* Development happens on [Github](https://github.com/rcsoccersim)


## Goals
* Set up a basic [Tensorflow](https://www.tensorflow.org/get_started/) NN with the [2D Simulation League] [(rules)](http://robocup.org/system/sub_leagues/rules_papers/000/000/024/original/RoboCup2016_SSL2D-Rules.pdf?1470243071) a la [this sweet video](https://www.youtube.com/watch?v=cP035M_w82s&feature=youtu.be).


## Todo 
- [x] Get server/monitor installed for [2D Simulation League] (the Robocup Soccer Simulator Server)
- [ ] Run a test game on RCSS
- [ ] Vote on software license (Probably GPLv3?)


## Small Size League (SSL) Links and Info

### Open source teams
http://roboticopenplatform.org/

https://tigers-mannheim.de/download/release2014/

https://bitbucket.org/robofei/

https://github.com/roboime/

### SSL-Vision - Provided computer vision system
Passes location of ball and robots with confidence levels. Data-packets are encoded using [Google Protocol Buffers](https://developers.google.com/protocol-buffers/)

[Example SSL-Vision information packet we need to parse](ssl-vision/src/shared/proto/messages_robocup_ssl_detection.proto)

[2D Simulation League]: http://robocup.org/leagues/24
