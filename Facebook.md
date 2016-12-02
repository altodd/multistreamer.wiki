## Features

| Video Streaming | Metadata Update | Read Comments | Write Comments  |
|-----------------|-----------------|---------------|-----------------|
| **Yes**         | **Yes**         | **Yes**       | No              |

## Details

The Facebook network module allows users to add one or more Facebook accounts to
their profile.

It supports creating and publishing a Live Video using saved metadata when
the user starts streaming.

It can also read comments made to the video. Right now, the Facebook Graph API
v2.8 does not support posting comments to live videos. See
[https://developers.facebook.com/docs/graph-api/reference/v2.8/live-video/comments](https://developers.facebook.com/docs/graph-api/reference/v2.8/live-video/comments)
for details.


## Configuration

First, you'll need to register an app with Facebook and get an App ID and
App Secret.

To create a Facebook app, login to [https://developers.facebook.com/](https://developers.facebook.com/), in the top-right, you can click "My Apps", then "Add a New App."

Once created, you'll be taken to a "Product Setup" screen. Find the entry for
"Facebook Login," then click "Get Started."

On the settings screen for Facebook Login, make sure "Client OAuth Login" and
"Web OAuth Login" are enabled. Under "Valid OAuth redirect URIs", you'll need
to type in the URL to your Multistreamer install, with `/auth/facebook` appended
to it, ie:

`https://example.com/auth/facebook`

or

`https://example.com/<some-prefix>/auth/facebook`

if you're running Multistreamer under some prefix.

Once you've gotten your App ID and Secret, add them to the `facebook` key of the
`networks` table, ie:


```lua
...
networks = {
  facebook = {
    app_id = 'app_id_goes_here',
    app_secret = 'app_secret_goes_here',
  },
},
...
```
