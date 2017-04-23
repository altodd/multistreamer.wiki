## Features

| Video Streaming | Metadata Update | Read Comments         | Write Comments  |
|-----------------|-----------------|-----------------------|-----------------|
| **Yes**         | **Yes**         | **Yes**               | **Yes**         |


## Details

The Beam network module allows users to add one or more Beam accounts to
their profile.

It supports updating channel metadata when the user starts streaming - it
supports the `Title`, `Game`, and `Audience` fields.


### Client-Side Configuration

Here's a description of each item on the "Edit Metadata" screen.

| Setting Name | Description                                                  |
|--------------|--------------------------------------------------------------|
| Stream Title | Sets your stream title when you start pushing video |
| Game         | Sets your game title when you start pushing video |
| Target Audience  | Sets your stream's target audience |

## Server-Side Configuration

First, you'll need to register an app with Beam and get the Client ID and
Client Secret.

You can do this from the [Developer Lab](https://beam.pro/lab) - click "OAuth Clients",
and click the plus icon to register a new application.

In the "Hosts" field, you'll need to type in the hostname to your
Multistreamer install, ie

`example.com`

Be sure to check the "Use secret key" box.

Once you've gotten your Client ID and Key, add them to the `beam` key of the
`networks` table. You'll also want to add an ingest endpoint url with the
`ingest_server` key - choose a server located near your server.


```lua
...
networks = {
  beam = {
    client_id = 'client_id_goes_here',
    client_secret = 'client_secret_goes_here',
    ingest_server = 'rtmp://ingest-dal.beam.pro:1935/beam',
  },
},
...
```
