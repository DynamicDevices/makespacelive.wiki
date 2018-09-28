
# Raspberry Pi

1. Show a test video pattern on the local display

`gst-launch-1.0 videotestsrc ! video/x-raw,width=1280,height=1024 ! fbdevsink`

2. Show video image from PiCam on local display (needs custom rpicamsrc plugin installed)

`gst-launch-1.0 -v rpicamsrc ! video/x-raw,width=1280,height=1024 ! fakesink`

