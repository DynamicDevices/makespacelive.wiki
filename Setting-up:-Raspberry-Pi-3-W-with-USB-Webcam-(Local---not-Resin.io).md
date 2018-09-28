
# List of needed components

## Hardware

- Raspberry Pi 3 W 

This is the wireless variant. You can use the wired only variant but may need to add a supported wifi dongle [TBD]

- Logitech C270 HD webcam.

You can use an alternative webcam but to date this is the only test and known working webcam [TBD]

- Fisheye lense [optional, TBD]

We are currently evaluating the 180 degree lense from ModMyPi [here](https://www.modmypi.com/raspberry-pi/camera/camera-lenses/magnetic-fisheye-lens)

## Software

- Raspbian Image
- GStreamer

# Procedure

## Raspbian setup

Download the latest Raspbian image from [here](https://www.raspberrypi.org/downloads/raspbian/)

- Follow the instructions to write the image to a uSD card and boot the RPi from this card.
- Go through the configuration setup and connect to your local Wifi network
- Run `sudo rasp-config` and choose `Interfacing Options` to enable the SSH server (useful if you want to continue setup with remote access). Login is `pi` with password `raspberry` unless you changed it during initial setup.
- Optionally set "Full KMS" under `raspi-config` advanced options->OpenGL to improve OpenGL rendering performance [TBD: Should help support Fisheye dewarping in future]

## GStreamer 1.0 setup

Either continue in a local command shell or open a shell, obtain the IP address with `ifconfig` and use an SSH client (`ssh` on Linux or `putty` on Windows) to connect to the IP address. Login is `pi` with password `raspberry` unless you changed it during initial setup.

To install needed gstreamer1.0 dependencies run

    sudo apt-get update
    apt-get install gstreamer1.0-tools

## Testing

### GStreamer

To test that gstreamer is working, first run

    export DISPLAY=:0
    gst-launch-1.0 videotestsrc ! autovideosink

### Webcam

To test the webcam is present, run

    lsusb

You should see something like

    Bus 001 Device 004: ID 046d:0825 Logitech, Inc. Webcam C270

If you then run

   ls /dev/video0

You should see this file is present, which means the webcam is persent and the driver is working

Then launch a gstreamer pipeline to see the webcam image locally

   gst-launch-1.0 v4l2src ! 'video/x-raw,width=1280, height=720' ! videoconvert ! fbdevsink

## Restream.io

We stream A/V up to the Restream platform at present as this enables us to live stream on from Restream to Youtube, Twitch, Facebook and many other end points.

Go to the Restream.io website and setup a free account [here](https://restream.io/channel)

(You may also need to set up a channel to Twitch, Youtube or other)

You will then see a STREAM URL and a STREAM KEY on your Restream dashboard. Note these down

(Click on the stream key to see it)

## Live stream video to Restream.io

Run this gstreamer pipeline to stream from your webcam to Restream using RTMP (h.264/FLV)

    export STREAM_URL=...
    export STREAM_KEY=...
    gst-launch-1.0 v4l2src ! omxh264enc ! video/x-h264,width=1280,height=720,framerate=25/1 !\
                   h264parse ! flvmux streamable=true name=mux ! queue ! \
                   rtmpsink location=${STREAM_URL}/${STREAM_KEY}' live=1 flashver=FME/3.0%20(compatible;%20FMSc%201.0)'

You should then see your webcam image appear on the Restream.io dashboard

## Stream with audio

    export STREAM_URL=...
    export STREAM_KEY=...
    gst-launch-1.0 alsasrc device=hw:1 ! audio/x-raw, format=\(string\)S16LE, \
                   endianness=\(int\)1234, signed=\(boolean\)true, width=\(int\)16, \
                   depth=\(int\)16, rate=\(int\)16000, channels=\(int\)1 ! queue ! \
                   voaacenc bitrate=128 ! aacparse ! audio/mpeg,mpegversion=4,stream-format=raw ! \
                   queue ! mux. v4l2src ! omxh264enc ! video/x-h264,width=1280,height=720,framerate=25/1 ! \
                   h264parse ! flvmux streamable=true name=mux ! queue ! rtmpsink location=${STREAM_URL}/${STREAM_KEY}' \
                   live=1 flashver=FME/3.0%20(compatible;%20FMSc%201.0)'