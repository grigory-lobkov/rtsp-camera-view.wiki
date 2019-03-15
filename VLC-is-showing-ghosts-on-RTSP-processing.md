Problem example

![VLC RTSP ghosts](https://user-images.githubusercontent.com/36440722/54423867-772f3f00-4733-11e9-9f54-a9405fcc7f45.jpg)

You can correct pictures like this by VLC configuration.

All you need is to switch VLC from HTTP streaming to RTP/RTSP streaming:
- On the VLC media player Tools menu, click Preferences.  
- In the Simple Preferences dialog box, click Input / Codecs in the contents panel.  
- In Input & Codecs Settings, in the Network area, change the Live555 stream transport option from HTTP (default) to RTP over RTSP (TCP).  
- Click Save.

![VLC RTSP ghost fix settings](https://user-images.githubusercontent.com/36440722/54423868-772f3f00-4733-11e9-9161-d11f64ad3032.png)
