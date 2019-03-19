Sometimes VLC skip's key-frames, if it comes too long. VLC think's this packet is old, and don't show it. To camera and all network equipment it's easier to transfer constant bandwidth - key-frames makes an additional load to camera CPU and network and needs more time to deliver.

And we may see pictures like this:

![VLC RTSP ghosts](https://user-images.githubusercontent.com/36440722/54423867-772f3f00-4733-11e9-9f54-a9405fcc7f45.jpg)

You can correct pictures like this (VLC ghosts) by VLC configuration.

All you need is to switch VLC from HTTP streaming to RTP/RTSP streaming:
- On the VLC media player Tools menu, click Preferences.
- In the Simple Preferences(1) dialog box, click "Input / Codecs"(2) in the contents panel.
- In the Network area, change the "Live555 stream transport" option from "HTTP (default)" to "RTP over RTSP (TCP)"(3).
- Click Save.

![VLC RTSP ghost fix settings](https://user-images.githubusercontent.com/36440722/54423868-772f3f00-4733-11e9-9161-d11f64ad3032.png)
