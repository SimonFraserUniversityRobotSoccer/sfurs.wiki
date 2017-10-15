# SFU Robot Soccer

## 2D Simulator Setup
**Reminder - when installing things from Github, check the "Releases" tab instead of just cloning the repo**

### Install:
1. ***SERVER*** [Robocup Soccer Simulator Server](https://github.com/rcsoccersim/rcssserver/releases)
  * To install on CSIL, we don't have admin permissions to install it system-wide, of course.
  * **Install with './configure --prefix="/home/$USER/rcss"' to put the binary into rcss folder in your home directory.**
  * On personal Ubuntu machine (16.10) I had to 'apt install libboost-all-dev bison boost'. Also needs QT, C++ dev stuff if you don't have it.
2. ***MONITOR*** [Robocup Soccer Simulator Monitor](https://github.com/rcsoccersim/rcssmonitor/releases)
  * Had issues installing on CSIL. Use [csil_rcss_monitor_install.sh](https://github.com/djlrevic/mishmash/blob/master/csil_rcss_monitor_install.sh) to install. Download the source, download this file into the source directory, run 'chmod +x csil_rcss_monitor_install.sh' if neccessary and then './csil_rcss_monitor_install.sh' to install. It runs ./config, changes some library dependencies, then make and make install's to your home directory (/home/$USER/rcss) which is where I'd recommend you install the server software too, if you're doing so.

* [HELP FORUM](https://sourceforge.net/p/sserver/discussion/)
* Development happens on [Github](https://github.com/rcsoccersim)


## Goals
* Try training [Tensorflow](https://www.tensorflow.org/get_started/) with the [2D Simulation League] [(rules)](http://robocup.org/system/sub_leagues/rules_papers/000/000/024/original/RoboCup2016_SSL2D-Rules.pdf?1470243071) a la [this sweet video](https://www.youtube.com/watch?v=cP035M_w82s&feature=youtu.be).
* Investigate higher-level modular gameplay nets


## Todo/to explore
~~1. Put together version to run on~~
1. Get server/monitor installed for [2D Simulation League] (the Robocup Soccer Simulator Server)
2. Run a test game on RCSS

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
