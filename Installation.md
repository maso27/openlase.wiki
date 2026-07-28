These instructions were made for a Raspberry Pi 2 running the Raspbian distro: Debian Bookworm Lite

### Install prerequisite software:

The following are needed to download the code:

`sudo apt-get install git`


The following are needed to get cmake to finish:
```
sudo apt-get install cmake gcc build-essential libjack-jackd2-dev python3 libavcodec-dev
sudo apt-get install ffmpeg libswscale-dev freeglut3-dev libasound2-dev libncurses5-dev yasm python3-dev
sudo apt-get install cython3 libxmu-dev libxi-dev
sudo apt-get install libavformat-dev libavdevice-dev
sudo apt-get install libhersheyfont-dev
```

### Download:

`cd ~/Desktop`

`git clone <open lase url or fork of choice>`

*For Mason's repo:*
`git clone https://github.com/maso27/openlase.git`

### Compile:
`cd openlase`

`mkdir build && cd build`

`cmake ..`
It will complain about Qt5 and Qt5 components.  That's okay, it just won't build a few components.

Scroll through the cmake output and make sure it found everything it was looking for. Once verified run the following.:

```
make -j4
sudo make install
sudo ldconfig
```

You should once again scroll through the output to verify everything built.