If you want to have Multistreamer pull from some video source, you can
define a puller here.

If you type anything into the `FFMPEG Pull Args` box, a "start puller"
button will appear on the stream dashboard.

Basically, Multistreamer will launch ffmpeg with a command line like:

```
ffmpeg (ffmpeg puller args) -f flv rtmp://mutlstireaer-private-url/multistreamer/streamkey
```

## Other Tabs

* [[Stream Dashboard]]
* [[Accounts Tab]]
* [[Permissions Tab]]
* [[Webhooks Tab]]
* [[General Tab]]
* Advanced Tab

## Advanced Tab Screenshot

![Advanced Tab Screenshot](advanced_tab_ss.png)

