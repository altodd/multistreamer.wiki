Network modules are just Lua tables with some predefined methods.

There's two kinds of modules - oauth, and non-oauth.

An OAuth module will expose a method to create the service's OAuth
registration URL, and a method for creating an account
after the user's hit "Authorize" on the external service.

A non-OAuth module exposes a method to create a simple registration
form, the module can request and save any pieces of data it needs. The
main app will handle saving all the pieces of data.

There's two skeleton network modules to serve as a starting point,
`networks/skeleton.oauth.lua` and `networks/skeleton.plain.lua`


All modules expose methods for:

* Creating a metadata-editing form (multistreamer handles saving the data).
* Updating any needed metadata and returning an RTMP URL when the user starts
  pushing video.

All modules also have a `displayname` field.

OAuth modules will have a `redirect_uri` field set by Multistreamer.

Most modules will begin with something like:

```lua
local config = require('lapis.config').get()
local encode_base64 = require('lapis.util.encoding').encode_base64
local decode_base64 = require('lapis.util.encoding').decode_base64
local encode_with_secret = require('lapis.util.encoding').encode_with_secret
local decode_with_secret = require('lapis.util.encoding').decode_with_secret
local Account = require'models.account'
local resty_sha1 = require'resty.sha1'
local str = require 'resty.string'
local http = require'resty.http'

local module = {}

module.displayname = 'Demo Module'

-- methods...

return module
```

## `module.displayname = string` (all modules)

The "display name" to be shown in the web UI.

## `module.allow_sharing = boolean` (all modules)

If a network module should allow accounts to be shared with other users,
this should be true. Right now, Facebook is the only account that doesn't
allow sharing.

## `url = module.get_oauth_url(user)` (oauth network modules only)

`user` is a User object

You'll need to make use of the `redirect_uri` field. Additionally, OAuth
services have some method of including a piece of data, you'll need to
include the `user.id` field in order to look up the user later.

```lua
function module.get_oauth_url(user)
  local encoded_user = encode_base64(encode_with_secret({ id = user.id }))
  return 'https://some/service?redirect_uri=' .. module.redirect_uri ..
         '&state=' .. encoded_user
end
```

## `account, err = module.register_oauth(params)` (oauth network modules only)

`params` will be the query parameters from the OAuth app.

The module will then register one Account with the Account
model. The network module is responsible for checking that the Account
is unique before saving. All accounts have a hex-encoded sha1 `network_user_id`
field.

Individual Account objects have a keystore for saving bits of data,
such as OAuth Access Tokens, and anything else you may need.

```lua
function M.register_oauth(params)
  local user, err = decode_with_secret(decode_base64(params.state))
  local httpc = http.new()

  -- make some requests, get the user id from your service
  local sha1 = resty_sha1:new()
  sha1:update(some-external-user-id)

  local network_user_id = str.to_hex(sha1:final())
  local some_user_name = -- somehow get a username to display

  local account = Account:find({
    network = module.name,
    network_user_id = network_user_id,
  })

  if not account then
    account = Account:create({
      user_id = user.id,
      network = module.name,
      network_user_id = network_user_id,
      name = some_user_name
    })
  else
    -- account already exists!
    -- check if this account belongs to the
    -- user, etc
  end

  account:set('some-field','something')

  return account , nil
end
```

## `table = module.create_form()` (non-oauth network modules)

For non-oauth modules, this will return a table describing a form for
adding a new account, or for editing an existing account.

This form is also used for verifying required data has been entered.

The documentation for `module.metadata_form` (further down) has more details
on what the returned table should look like.

```lua
function module.create_form()
  return {
    [1] = {
      type = 'text',
      label = 'Name',
      key = 'name',
      required = true,
    },
    [2] = {
      type = 'text',
      label = 'URL',
      key = 'url',
      required = true,
    },
  }
end
```

## `account, err = module.save_account(user, account, params)` (non-oauth network modules)

This is the function for saving an account.

* `user` - the authenticated user object
* `account` - account if this is an existing account, nil otherwise
* `params` - the params from the account creation form

The module is responsible for generating some type of unique identifier
for the account, when `account` is nil. If `account` is defined, the
module can just update the account.

```lua
function module.save_account(user,account,params)
  local account = account
  local err

  local sha1 = resty_sha1:new()
  sha1:update(params.something-that-should-be-unique)
  local key = str.to_hex(sha1:final())

  if not account then
    -- double-check that an account isn't being duplicated
    account, err = Account:find({
      network = M.network,
      network_user_id = key,
    })
  end

  if not account then
    -- looks like this is a new account
    account, err = Account:create({
      network = M.name,
      network_user_id = key,
      name = params.name,
      user_id = user.id
    })
    if not account then
        return false,err
    end
  else
    -- either account was already provided, or found with Account:find
    account:update({
      name = params.name,
    })
  end

  account:set('something',params.something-you-care-about)

  return account, nil
end
```

## `table = module.metadata_form(account,stream)` (all network modules)

This function returns a table describing a form for per-stream settings.
The `account` and `stream` parameters are keystores for the user's account
and stream, respectively. The `account` keystore should be
used for retrieving account-wide settings (OAuth access tokens, etc),
while the `stream` keystore is for per-stream settings, like the stream title.

Each entry in the table needs a `type`, `label`,`key` field. You can
include a `value` field to include a pre-filled value.

When the user submits the form, Multistreamer will save each of the
keys to the `stream` keystore.

Supported field types:

* `text` - generate a regular, single-line text field.
* `textarea` - generates a multiline text area
* `select` - generate a dropdown

The `select` field type requires another field - `options`, which
should be a table of objects, like:

`options = { { value = 1, label = 'first' }, { value = 2, label = 'second' } }`

```lua
function module.metadata_form(account, stream)
  local oauth_token = account:get('oauth-token')

  -- make some http requests, do some things, etc
  return {
    [1] = {
        type = 'text',
        label = 'Title',
        key = 'title',
        value = stream:get('title'),
    },
    [2] = {
        type = 'text',
        label = 'Game',
        key = 'game',
        value = stream:get('title'),
    },
    [3] = {
        type = 'select',
        label = 'Mature',
        key = 'mature',
        value = stream:get('mature'),
        options = {
            { value = 0, label = 'No' },
            { value = 1, label = 'Yes' },
        },
    },
  }
end
```

## `table = module.metadata_fields()` (all modules)

This function should return a table describing the required and optional
per-stream settings. This is used by multistreamer to actually save the
keys from the `metadata_form` function.

If the module doesn't require/accept any per-stream settings, just return
something false-y.

All that's needed for each table entry is a `key` field and an optional
`required` field. All other fields are ignored.

```lua
function module.metadata_fields()
  return {
    [1] = {
        key = 'title',
        required = true,
    },
    [2] = {
        key = 'game',
        required = true,
    },
    [3] = {
        key = 'hashtags',
        required = false,
    },
  }
end
```


## `function = module.publish_start(account, stream)` (all network modules)

This function is called when the user starts streaming data. `account`
and `stream` are keystores to account-wide settings and per-stream 
settings.

The module should return a function with the following signature:

`function(dict_prefix,err_key)`

The module should pull in any needed keys from the keystores *before*
returning the function. I seemed to have problems with using
keystores inside the returned function.

The returned function should take whatever actions it needs to create a
video, update channel metadata, and get or generate an RTMP URL.

Any needed data (video ID) can be saved into shared memory.

It should then save the RTMP URL to the `stream_storage` shared dictionary.

If available, it should also save a shareable HTTP URL to `http_url` - this
URL is used for sending out notifications/tweets/etc.

Example:

```lua
ngx.shared.stream_storage:set(dict_prefix .. 'http_url', (http_url))
ngx.shared.stream_storage:set(dict_prefix .. 'rtmp_url', (rtmp url))
```

In the case of an error, call `rpush` or `lpush` on `err_key`, ie:

```lua
ngx.shared.stream_storage:rpush(err_key,'Failed to get RTMP URL')
```

Some example code

```lua
function module.publish_start(account,stream)
  local title = stream:get('title')

  return function(dict_prefix, err_key)
    -- do something with title, like make an http request to the service
    local rtmp_url = make_rtmp_url_somehow()
    ngx.shared.stream_storage:set(dict_prefix .. 'rtmp_url', rtmp_url)
  end
end
```

## `ok, err = module.publish_started(account, stream, dict_prefix)` (all network modules)

This is run after the function from `publish_start` has finished. If a module
has some actions it needs to take that can't be done inside the nginx thread,
this is the time to do it - like copying data from shared memory to the
keystore.

## `ok, err = module.notify_update(account, stream)` (all network modules)

This function is called every 30 seconds while a stream is active.

If you need to make some type of request *after* streaming has started,
this is where you'd do it. For example, the YouTube module has to
'transition' a live broadcast to 'live' after video has started, so it's
done within this module.

The module should return a function with the following signature:

`function(dict_prefix,err_key)`

The module should pull in any needed keys from the keystores *before*
returning the function. I seemed to have problems with using
keystores inside the returned function.

If streaming needs to be stopped for some reason, push a value onto
`err_key`.

```lua
function module.notify_update(account, stream)
  local stream_id = stream:get('stream_id')

  return function(dict_prefix, err_key)
    -- do some things
    return true, nil
  end
end
```

## `nil = module.publish_stop(account, stream)` (all network modules)

This function is called when the user stops streaming data. `account`
and `stream` are keystores to account-wide settings and per-stream 
settings.

The module should return a function with the following signature:

`function(dict_prefix)`

The module should pull in any needed keys from the keystores *before*
returning the function. I seemed to have problems with using
keystores inside the returned function.

```lua
function module.publish_stop(account,stream)
  return function(dict_prefix)
    -- do whatever you need to do
    return
  end
end
```

## `err = module.check_errors(account)` (all network modules)

This function is called everytime the user pulls up the main index page.
It provides an opportunity to check if any keys are out-of-date, refresh
metadata, etc.

It should either return some error text to display next to the account,
or something false-y/nil if there's nothing to display.
