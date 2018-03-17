
```
./ffmpeg -s 320x240 -f v4l2x -r 24 -i /dev/video0  \
        -map 0:0   \
        -f mpjpeg -vcodec mpeg1video -b:v 100k -q:v 1 \
        -filter:v "setpts=1*PTS" \
        http://192.168.1.196:8100/video/555ada050757f8140300000/send/320/240
```