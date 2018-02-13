### Building directly from OSCam-Emu patched sources

1. Get the latest OSCam-Emu sources from GitHub:
    `git clone https://github.com/oscam-emu/oscam-emu.git oscam-patched`  

1. Go to the oscam-patched directory:
    `cd oscam-patched`

1. Checkout to the oscam-patched branch:
    `git checkout oscam-patched`

1. Optionally you can put a SoftCam.Key file into the oscam-svn directory to integrate keys into the binary.  
Note: This does not apply for Mac OSX and Android. SoftCam.Key cannot be integrated on these systems at the moment.

1. Run `./config.sh -g` to choose the features you want.

1. Run `make` to compile OSCam with Emu support.


***

### Building from OSCam SVN sources using patch file

1. Get the latest OSCam sources from Streamboard:
    `svn checkout http://www.streamboard.tv/svn/oscam/trunk oscam-svn`

1. Get the latest oscam-emu.patch file from GitHub:
    `wget https://github.com/oscam-emu/oscam-emu/raw/master/oscam-emu.patch`

1. Go to oscam-svn directory:
    `cd oscam-svn`

1. Patch OSCam source code using:
    `patch -p0 < ../oscam-emu.patch` or `svn patch ../oscam-emu.patch`

1. Optionally you can put a SoftCam.Key file into the oscam-svn directory to integrate keys into the binary.
Note: This does not apply for Mac OSX and Android. SoftCam.Key cannot be integrated on these systems at the moment.

1. Run `./config.sh -g` to choose the features you want.

1. Run `make` to compile OSCam with Emu support.