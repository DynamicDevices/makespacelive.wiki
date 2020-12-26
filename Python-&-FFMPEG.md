Basic camera stream from PiCam outputs to stdin for ffmpeg

```
#!/usr/bin/env python3
## This Python script sends picamera video output to stout,
## it is intended to be called from a bash script which pipes

## the output into ffmpeg

## Bash script is startPythonStream.sh

import os
import time
import picamera
import sys
from signal import pause
from datetime import datetime

sys.stdout = os.fdopen(sys.stdout.fileno(), 'wb', 0)

#---------------------------------------------------------

## Start capturing video

with picamera.PiCamera() as camera:
  camera.resolution = (1280, 720)
  camera.framerate = 25
  camera.vflip = False
  camera.hflip = False
#  camera.annotate_background = picamera.Color('black')
#  camera.annotate_foreground = picamera.Color('yellow')
#  camera.annotate_text_size = 24
  camera.start_recording(sys.stdout, bitrate = 2500000, format='h264')
  while True:
#      i = datetime.now()
#      now = i.strftime('%d %b %Y - %H:%M:%S')
#      camera.annotate_text = ' BeeCam - ' + now + ' ' + 'Temp = ?'
#      camera.wait_recording(0.2)
     time.sleep(1)
```

Then simple FFMPEG stream

```
bash-5.0# cat test.sh 

WIDTH=1280
HEIGHT=720
FPS=25
BITRATE=2500000
POS_X=4
POS_Y=4
FONTFILE=Verdana.ttf

export LD_LIBRARY_PATH=/opt/vc/lib

python3 cameraStreamBash.py | \
    ffmpeg -f alsa -thread_queue_size 1024 -ac 1 -i hw:1 -f h264 -i - \
    -vf "drawtext=text='Tapestry BeeCam %{gmtime}': fontfile=${FONTFILE}: x=${POS_X}: y=${POS_Y}: fontsize=24:fontcolor=yellow@0.6: box=1: boxcolor=black@0.4" \
    -codec:v h264_omx -b:v ${BITRATE} -c:a aac -ar 44100 -b:a 128k -f flv rtmp://a.rtmp.youtube.com/live2/${STREAM_KEY}
```
