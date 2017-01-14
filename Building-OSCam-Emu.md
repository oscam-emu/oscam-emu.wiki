## Building OSCam-Emu

1. Get the lastest oscam sources from SVN:
    `svn checkout http://www.streamboard.tv/svn/oscam/trunk oscam-svn`

1. Get the oscam-emu.patch file:
    `wget https://github.com/oscam-emu/oscam-emu/raw/master/oscam-emu.patch`

1. Go to oscam-svn directory:`cd oscam-svn`

1. Patch source code with: `patch -p0 < ../oscam-emu.patch` or `svn patch ../oscam-emu.patch`
    
1. Optionally you can put a SoftCam.Key file into the oscam-svn directory to integrate keys into the binary.  
Note: This does not apply for Mac OSX and Android. SoftCam.Key cannot be integrated on these systems at the moment.

1. Run `./config.sh -g` to choose the features you want.

1. Run `make` to compile OSCam with Emu support.
