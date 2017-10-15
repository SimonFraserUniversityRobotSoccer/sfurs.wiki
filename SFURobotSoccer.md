# SFU Robot Soccer
## Goals and useful information

## Setup
**Reminder - when installing things from Github, check the "Releases" tab instead of just cloning the repo**

### Install:
1. [Robocup Soccer Simulator Server](https://github.com/rcsoccersim/rcssserver/releases)
  * Should install on the CSIL computers without issue.
  * On personal Ubuntu machine (16.10) I had to 'apt install libboost-all-dev bison boost'. Needs QT, C++ dev stuff.
2. [Robocup Soccer Simulator Monitor](https://github.com/rcsoccersim/rcssmonitor/releases)
  * Had issues installing on CSIL, will provide file to run to fix the dependencies.

* [HELP FORUM](https://sourceforge.net/p/sserver/discussion/)
* Development happens on [Github](https://github.com/rcsoccersim)


## Goals
* Try training [Tensorflow](https://www.tensorflow.org/get_started/) with the [2D Simulation League] [(rules)](http://robocup.org/system/sub_leagues/rules_papers/000/000/024/original/RoboCup2016_SSL2D-Rules.pdf?1470243071) a la [this sweet video](https://www.youtube.com/watch?v=cP035M_w82s&feature=youtu.be).
* Plan higher level module structure for higher level games awareness.
  * Uncovered field areas
  * Chance of shot to area of field
  * Distance from teammates
  * Seeing scoring opportunity?
  * Chance of successful pass


## Todo/to explore
1. Put together version to run on CSIL
1. Get server/monitor installed for [2D Simulation League] (the Robocup Soccer Simulator Server)
2. Run a test game on RCSS
2. ~~Soccer Simulator - [RCSSServer version 15.3.0](https://sourceforge.net/projects/sserver/files/rcssserver/15.3.0/) and [RCSSServer Github](https://github.com/rcsoccersim/rcssserver~~


## Open source teams
http://roboticopenplatform.org/

https://tigers-mannheim.de/download/release2014/

https://bitbucket.org/robofei/

https://github.com/roboime/



## SSL-Vision packets to parse
Passes location of ball and robots with confidence levels. Data-packets are encoded using [Google Protocol Buffers](https://developers.google.com/protocol-buffers/)

[ssl-vision/src/shared/proto/messages_robocup_ssl_detection.proto]

[2D Simulation League]: http://robocup.org/leagues/24
