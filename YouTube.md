## Before you stream...

To livestream on YouTube, your account needs livestreaming
enabled. Go to https://www.youtube.com/live_dashboard and follow the instructions
there, otherwise your YouTube account won't work.

### Dashboard Settings

Here's a description of each item on your stream's dashboard:

| Setting Name | Description                                                  |
|--------------|--------------------------------------------------------------|
| Title        | Sets your video title when you start pushing video |
| Description  | Your video's description |
| Privacy      | The video's privacy setting |
| Resolution   | Choose your stream's resolution - 720p, 1080p, etc |
| Framerate    | Choose your stream's framerate - 30fps or 60fps |
| Category     | The video's category |
| Event        | Use a pre-created event instead of making a new one (see below).|

#### A note on events

YouTube supports a large amount of settings - I try to keep Multistreamer simple
by only supporting a handful of more common settings, such as the stream
title, description, and so on.

Additionally, some stream settings aren't available via the API - for example, YouTube doesn't
expose a way to set your current game via API, only with the web interface.

If you need to setup your stream with settings Multistreamer doesn't support, you
can create an event in the YouTube web interface, then tell Multistreamer to use
that event. You can access YouTube events by going into the Creator Studio, then
the "Live Streaming" section, then events (or just click here: https://www.youtube.com/my_live_events).

If you use an event, Multistreamer will use it instead of creating a new event, so Multistreamer
settings for the Title, Description, Privacy, and Category get ignored. It only uses the framerate
and resolution settings.

## Admin Settings

First, you'll need to register an app with Google.

To create a new Google app, login to [https://console.developers.google.com](https://console.developers.google.com),
and create a new project (there's a menu towards the top-left of the screen where you can create a new project).

Once the project's been created, go to the APIs Library and select the
YouTube Data API, then click "Enable." You'll also need the Google+ API.

The, create application credentials by clicking "Credentials," click
"Create Credentials," then "OAuth API," then move on to "Configure Consent
Screen."

Type in an application name and save, then you'll be able to create a client
ID - choose "Web Application" for the application type. Under "Authorized
Redirect URLs," type in the URL to your Multistreamer install, with
`/auth/youtube` appended to it, ie:

`https://example.com/auth/youtube`

or

`https://example.com/<some-prefix>/auth/youtube`

if you're running Multistreamer under some prefix.

Once you've gotten your Client ID and Secret, add them to the `youtube` key of the
`networks` table. You'll also need to set the `country` parameter to your country's
2-character country code. This is used to pull down YouTube categories.

For example:


```lua
...
networks = {
  youtube = {
    client_id = 'client_id_goes_here',
    client_secret = 'client_secret_goes_here',
    country = 'us',
  },
},
...
```










