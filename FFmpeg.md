# Usage
FFmpeg is used to record and play back audio. Currently MP3 is being used but OGG and OPUS are being considered.

In software systems, reproducibility is important. Relying on system package managers and users to update dependencies outside of the control of software increases variability. Upon environment detection (OS and Architecture) the software will request known versions of dependencies so that it can run locally and under the full control of the software. 

# Targets
## Architecture
* Apple Silicon (M1)
* ARM (ARMv7-A)
* ARM64 (ARMv8-A)
* ia32 (Intel)
* x64

## OSes
* Darwin (OS X)
* Linux Variants
* Windows

# Commands
## Record
### Darwin (OS X)
`
ffmpeg -hide_banner -nostats -loglevel error -f avfoundation -i <input_device> -y <output_file>
`

### Linux
`
ffmpeg -hide_banner -nostats -loglevel error -f pulse -i <input_device> -y <output_file>
`

### Windows
`
ffmpeg -hide_banner -nostats -loglevel error -f dshow -i audio=<input_device> -y <output_file>
`

## Play
`
ffplay -hide_banner -nodisp -nostats -autoexit -ss <time_secs> <input_file>
`

## List Devices
### Darwin (OS X)
`
ffmpeg -hide_banner -nostats -f avfoundation -list_devices true -i ""
`

### Linux
`
pactl list short sources
`

### Windows
`
ffmpeg -hide_banner -nostats -f dshow -list_devices true -i dummy
`

Support FFmpeg v4.4, the newest version v5+ changed it output for Windows.

# Links
### FFmpeg
* https://github.com/FFmpeg/FFmpeg

### Directory Structure
* https://github.com/jessedp/ffmpeg-static-electron/tree/master/bin

### Builds
* https://ffbinaries.com/
* https://github.com/eugeneware/ffmpeg-static
* https://github.com/BtbN/FFmpeg-Builds
* https://www.johnvansickle.com/ffmpeg/
* https://evermeet.cx/ffmpeg/
* https://ottverse.com/ffmpeg-builds/
* https://github.com/iteufel/nwjs-ffmpeg-prebuilt
* https://gist.github.com/antheawu/6cabec814aadb2db603ce2ddcff6c615

### Compile
* https://trac.ffmpeg.org/wiki/CompilationGuide
* https://github.com/nwjs/nw.js/issues/4595

### Configure
* https://github.com/FFmpeg/FFmpeg/blob/master/configure
* https://stackoverflow.com/questions/8403229/ffmpeg-api-compiling-with-specific-formats

### Darwin (OS X)
* https://osxexperts.net/

### Linux
* https://github.com/markus-perl/ffmpeg-build-script
#### Arch
* https://web.archive.org/web/20140107072548/http://superninjaburger.com/wordpress/?p=97
#### Raspberry Pi
* https://forums.raspberrypi.com/viewtopic.php?t=53936

### Windows
* https://github.com/rdp/ffmpeg-windows-build-helpers
* https://github.com/m-ab-s/media-autobuild_suite
* https://superuser.com/questions/1425350/how-to-compile-the-best-version-of-ffmpeg-for-windows
* https://stackoverflow.com/questions/54750953/how-to-compile-ffmpeg-to-get-only-mp3-and-mp4-support

### Errors
* https://askubuntu.com/questions/713624/how-do-i-get-rid-of-ffmpeg-warning-library-configuration-mismatch-message
* https://superuser.com/questions/1273204/ffmpeg-library-configuration-mismatch