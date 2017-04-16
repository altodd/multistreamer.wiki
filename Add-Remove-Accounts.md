# Add/Remove Accounts Page

This page is where the user can associate accounts with their stream.
You can also decide where a preview is required before going live,
and setup an ffmpeg puller if they'd like.

The ffmpeg puller is used to pull video from sources that can't push
RTMP. If enabled, the Metadata Page will have an extra button for
starting/stopping the ffmpeg puller. You'll generally have arguments
like `-i /some/source.mp4 -c:v libx264 -c:a aac` - make sure to
specify some inputs, codecs, and filters.

![Add/Remove Accounts Page Screenshot](add_remove_accounts_ss.png)
