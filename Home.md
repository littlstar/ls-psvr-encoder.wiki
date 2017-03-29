# Quick Start Guide (macOS)

## System Setup

macOS users will need to use `brew` in order to install the required software. If you do not have `brew`, getting it is as simple as running the following in your terminal:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Once this command has completed, go ahead and run these `brew` commands *in order*:

```bash

# Update brew's package repository so that we get the most up-to-date software

brew update


# Install FFmpeg and make sure to include all available build flags for full codec coverage

brew install ffmpeg --with-fdk-aac --with-ffplay --with-freetype --with-frei0r --with-libass --with-libvo-aacenc --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg --with-opus --with-theora --with-tools


# Install MP4Box, GPAC's MP4 authoring libraries

brew install mp4box


# Install Node/npm

brew install node
```

## Install the encoder

To use the encoder, simply run these commands from the terminal:

```bash

npm install littlstar/ls-psvr-encoder -g
```

This installs the `lspe` binary into your `/usr/local/bin`. To verify the install was successful, run `lspe -h`. If you get a help output like the one below, then you're gluten!

```man
Usage: lspe -i /path/to/video.mp4 [options]

Options:
  -i, --input            Input video path                             [required]
  -d, --degrees          Specify video degrees               [choices: 180, 360]
  -t, --type             Input video type         [choices: "sbs", "ou", "mono"]
  -o, --outputDirectory  Output directory (default: same as input path)
  -h, --help             Show help                                     [boolean]

Examples:
  lspe -i  encode myvideo.mp4 with default
  myvideo.mp4                               options (360 degrees, monoscopic,
                                            outputs to same dir as input)
  lspe -i  encode 180 degree over-under
  myvideo.mp4 -d 180 -t ou                  stereoscopic video
  lspe -i  encode 360 degree side-by-side
  myvideo.mp4 -d 360 -t sbs -o              stereoscopic video, output to
  /work/encodes                             /work/encodes directory

Email media@littlstar.com for assistance/accolades.

Copyright 2017 Little Star Media, Inc.
```

## Encode a Video!

Now, let's try encoding a video.

Say you have a monoscopic 360 video on your Desktop called `my360video.mp4`. To encode this video optimally for sideloading into the Littlstar VR Cinema app for PSVR, you may run the following:

```bash

lspe -i ~/Desktop/my360video.mp4
```

This will create the file `~/Desktop/my360video_psvr.mp4`. If you wanted to change the output directory (i.e. to a USB drive) you may do that with the `-o` flag:

```bash

lspe -i ~/Desktop/my360video.mp4 -o /Volumes/MyUSB
```

There are more options that you may invoke. Execute `lspe -h` to get a full help menu.

### More Examples

Encode a 180 degree side-by-side stereoscopic video by invoking the `-d` and `-t` flags:

```bash

lspe -i ~/Desktop/my180sbsvideo.mp4 -d 180 -t sbs
```

Encode a 360 degree over-under stereoscopic video like so:

```bash

lspe -i ~/Desktop/my360ouvideo.mp4 -d 360 -t ou
```