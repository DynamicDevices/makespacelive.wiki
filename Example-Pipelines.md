
# Raspberry Pi

1. Show a test video pattern on the local display

`gst-launch-1.0 videotestsrc ! video/x-raw,width=1280,height=1024 ! fbdevsink`

2. Show video image from PiCam on local display (needs custom rpicamsrc plugin installed)

`gst-launch-1.0 -v rpicamsrc ! video/x-raw,width=1280,height=1024 ! fakesink`

2. Stream RTMP (h.264/FLV) test pattern to Restreamer.io. 720p seems standard streaming resolution

`gst-launch-1.0 rpicamsrc ! video/x-h264,width=1280,height=720,framerate=25/1 ! h264parse ! flvmux streamable=true name=mux ! queue ! rtmpsink location='rtmp://live.restream.io/live/re_929843_ff06cc0803dbf2b80d0d live=1 flashver=FME/3.0%20(compatible;%20FMSc%201.0)'`