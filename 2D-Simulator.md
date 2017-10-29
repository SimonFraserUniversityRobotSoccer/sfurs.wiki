# Setup

## Install:
There are a few hiccups installing this. I highly recommend putting all your downloaded source files in a rcss folder somewhere, and using the `./configure --prefix="/home/$USER/rcss` notation below to install things to a single folder, keeping your binaries all in one place and off the system path.

1. ***[Robocup Soccer Simulator Server](https://github.com/rcsoccersim/rcssserver/releases)***
  * To install on Ubuntu:
    1. Download the latest release from above. 
    2. Untar with 'tar -xf *filename*'
    3. Run ' ./configure --prefix="/home/$USER/rcss" ' (Sets it up to install into rcss folder in your home directory)
    4. Run 'make' and then 'make install' - you should have the server runnable in ~/home/$USER/rcss/bin
  * On personal Ubuntu machine (16.10) I had to 'apt install libboost-all-dev bison boost'. 

  * To install on OSX:
    1. Use [Homebrew](www.brew.sh)  to install Boost C++ library (`brew install boost')
    2. ./configure && make
    3. make install

2. ***[Robocup Soccer Simulator Monitor](https://github.com/rcsoccersim/rcssmonitor/releases)***
  * A little bit of tweaking needed to install on CSIL machines.
    1. Download latest release from above link, untar it and navigate to directory.
    2. Download [csil_rcss_monitor_install.sh](https://github.com/djlrevic/mishmash/blob/master/csil_rcss_monitor_install.sh) into that source directory. 
    3. Run 'chmod +x csil_rcss_monitor_install.sh' if neccessary and then './csil_rcss_monitor_install.sh' to install. 
      *It runs ./configure --prefix="/home/$USER/rcss", points some libraries at the versions installed in CSIL, then make and make install's to your home directory (file to run is in /home/$USER/rcss/bin) 
    4. Personal machines will need QT4, C++ dev packages. 

  * To install on OSX:
    1. brew install cartr/qt4/qt
    2. ./configure && make

3. ***[RCTools](https://osdn.net/projects/rctools/releases/)*** - basic AI agent to play a test game
  * Download the latest librcsc above, librcsc-4.1.0.tar.gz at time of writing
  * Untar and install librcsc first, via `./configure && make && sudo make install`

  * Download the latest agent2d package above, agent2d-3.1.1.tar.gz
  * Untar and install, via `./configure && make && make install`
  * It actually installs into the `src` subdirectory, I renamed this to `agent2d` and moved it to the rcss folder.

## Running the server, monitor, and test team
  * ```bash
    rcssserver &
    rcssmonitor &
    ```
  * Then load the teams. Navigate to your agent2d folder and run: `./start.sh -t teamName &` and again for the opposing team.
  * Kickoff with CTRL-k in the rcssmonitor window!

## Other links
  * [Sourceforge Help Forum](https://sourceforge.net/p/sserver/discussion/)

---
# Planning
## Goals
  * Set up a basic [Tensorflow](https://www.tensorflow.org/get_started/) NN with the [2D Simulation League] [(rules)](http://robocup.org/system/sub_leagues/rules_papers/000/000/024/original/RoboCup2016_SSL2D-Rules.pdf?1470243071) a la [this sweet video](https://www.youtube.com/watch?v=cP035M_w82s&feature=youtu.be).

## Todo 
- [x] Get server/monitor installed for [2D Simulation League] (the Robocup Soccer Simulator Server)
- [x] Run a test game on RCSS
- [ ] Find open source team and try their AI on rcss
- [ ] Vote on software license (Probably GPLv3?)

[2D Simulation League]: http://robocup.org/leagues/24
