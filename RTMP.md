
## Features

| Video Streaming | Metadata Update | Read Comments | Write Comments  |
|-----------------|-----------------|---------------|-----------------|
| **Yes**         | No              | No            | No              |


## Details

The RTMP network module allows users to add arbitrary RTMP URLs as Accounts.
This allows users to push to any RTMP-enabled video service they would like,
but it does not support updating any metadata on any service.

## Configuration

Within the `networks` table of `config.lua`, set the `rtmp` key to something
truthy.

```lua

networks = {
  rtmp = true,
},
```
