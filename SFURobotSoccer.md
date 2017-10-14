# SFU Robot Soccer
## Goals and useful information

## Setup
1. Install [Robocup Soccer Simulator Server](https://sourceforge.net/projects/sserver/) - [HELP FORUM](https://sourceforge.net/p/sserver/discussion/) - Development happens on [Github](https://github.com/rcsoccersim)
  * On Ububtu 16.10, I had to `apt install libboost-all-dev bison boost`
  * Anything else you don't have will be detailed in config.log
2. 


## Goals
* Try training [Tensorflow](https://www.tensorflow.org/get_started/) with the [2D Simulation League] [(rules)](http://robocup.org/system/sub_leagues/rules_papers/000/000/024/original/RoboCup2016_SSL2D-Rules.pdf?1470243071) a la [this sweet video](https://www.youtube.com/watch?v=cP035M_w82s&feature=youtu.be).
* Plan higher level module structure for higher level games awareness.
  * Uncovered field areas
  * Chance of shot to area of field
  * Distance from teammates
  * Seeing scoring opportunity?
  * Chance of successful pass


## Todo/to explore
1. Figure out interface for [2D Simulation League]
2. Soccer Simulator - [RCSSServer version 15.3.0](https://sourceforge.net/projects/sserver/files/rcssserver/15.3.0/) and [RCSSServer Github](https://github.com/rcsoccersim/rcssserver)


## Open source teams
http://roboticopenplatform.org/

https://tigers-mannheim.de/download/release2014/

https://bitbucket.org/robofei/

https://github.com/roboime/



## SSL-Vision packets to parse
Passes location of ball and robots with confidence levels. Data-packets are encoded using [Google Protocol Buffers](https://developers.google.com/protocol-buffers/)

[ssl-vision/src/shared/proto/messages_robocup_ssl_detection.proto]

[2D Simulation League]:http://robocup.org/leagues/24
