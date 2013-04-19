### Summary
The **pvr.iptvsimple** is a PVR add-on for XBMC. It add support for Live TV watching and EPG TV Guide through IPTV provided by the Internet providers in exUSSR countries.

***
### Autor
Written by: Anton Fedchin. [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=UKGKDGLBRSHL8&lc=RU&item_name=PVR%20IPTV%20Simple%20Add%2don%20for%20XBMC&item_number=pvr%2eiptvsimple&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donate_SM%2egif%3aNonHosted)

Based on: XBMC PVR Demo Add-on by [Pulse-Eight](http://www.pulse-eight.com/)

***
### License
This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version. See the file COPYING for more information.

***
### Disclaimer
This is unstable software! The authors are in no way responsible for failed playings, incorrect EPG times, wasted hours, or any other undesirable effects.
***

### Download
The lastest public build you can find at the first page of thread [here](http://xbmc.ru/forum/showthread.php?t=3226) and [here](https://docs.google.com/folder/d/0B42OdYa12czTZ2huWjNIV0hYR0U/edit). There are versions for Window, Linux (32-bit and 64-bit). OSX (32-bit and 64-bit) and Raspberry PI.

***

### Description
The addon supports:

1. m3u playlist in format (take a look at below):
```bash
#EXTM3U tvg-shift=3
#EXTINF:-1 tvg-id="id1" tvg-name="Channel_1" tvg-logo="logo1" group-title="Group 1",Channel 1
http://STREAMURL
#EXTINF:-1 tvg-id="id2" tvg-name="Channel_2" tvg-logo="logo2" group-title="Group 2",Channel 2
udp://STREAMURL
...
```

* **tvg-id** is value of _channel id_ in EPG xml file. If the tag is absent then addon will use tvg-name for map channel to EPG;
* **tvg-name** is value of _display-name_ in EPG there all space chars replaced to _ (underscore char) if this value is not found in xml then addon will use the channel name to find correct EPG.
* **tvg-logo** is name of channel logo file without extension (.png). If this tag is absent then addon will use channel name to find logo.
* **tvg-shift** is value in hours to shift EPG time. This tag can be used in #EXTM3U for apply shift to all channels or in #EXTINF for apply shift only to current channel.
* **group-name** is channels group name. If the tag is absent then addon will use group name from the previous channel.
* **radio** is flag that indicate what group or cahnnel is radio. If the tag is absent then addon will use value from current group (if exists).

2. Addon supports the EPG in XMLTV format
```xml
<?xml version="1.0" encoding="utf-8" ?>
<tv>
  <channel id="id1">
      <display-name lang="en">Channel 1</display-name>
  </channel>
  <channel id="id2">
      <display-name lang="en">Channel 2</display-name>
  </channel>
...
  <programme start="20130215080000 +0100" stop="20130215081500 +0100" channel="id1">
      <title lang="en">News</title>
  </programme>
  <programme start="20130215080500 +0100" stop="20130215083500 +0100" channel="id2">
      <title lang="en">Movie</title>
  </programme>
...
</tv>
```

In the future releases will be implemented support timers and posibility to pause stream.

***

### Support
Official support on forums:
* [xbmc.org](http://forum.xbmc.org/showthread.php?tid=156218) (English)
* [xbmc.ru](http://xbmc.ru/forum/showthread.php?p=47053) (Russian)