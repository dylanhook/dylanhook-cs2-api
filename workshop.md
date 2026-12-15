# Workshop scripts

A workshop script is one you subscribed to on the site and loaded from the Lua
manager. The site compiles every upload, so your machine never holds its source,
and nothing of it is written to disk. It runs with the same API as a local
script, with the differences below.

## Permissions

A workshop script gets the permissions its version was published with and
nothing else. A call to anything it was not granted raises the same error a
local script gets without **allow unsafe scripts**.

A script does not declare them. The site works them out when it is uploaded:

- `http` and `clipboard` come from the code alone. A script that calls `http.`
  or `websocket.` gets `http`, and one that calls `clipboard.` gets
  `clipboard`, through `?.` as well (`http?.get`). The author picks nothing for them.
- The four reviewed ones, `loadstring`, `ffi`, `hooks` and `panorama`, are
  boxes the author ticks on the upload's second page, which opens with the
  ones the code uses already ticked. One left unticked is not granted, so the
  code that needs it fails when it runs.

| Permission | Unlocks | Also needs **allow unsafe scripts** |
| --- | --- | --- |
| `http` | [HTTP](api/http.md) and [WebSocket](api/websocket.md), to the hosts written in its code only | no |
| `clipboard` | [Clipboard](api/clipboard.md) read and write | no |
| `loadstring` | [`loadstring`](api/std.md#loadstring) | yes |
| `ffi` | [FFI](api/memory.md), the [game memory](api/memory.md#game-memory) helpers, [`entity:address`](api/entity.md#entityaddress), schema writes and saving, deleting, renaming or importing configs | yes |
| `hooks` | [`memory.hook`](api/memory.md#memoryhook) | yes |
| `panorama` | [`panorama.run`](api/panorama.md#panoramarun) | yes |

A version holding any of the last four goes live only with staff approval, every
update as well as the first upload. The four also need your own **allow unsafe scripts** setting
when the script loads, so turning the setting off keeps them closed for every
workshop script.

An `http` script reaches only the hosts of the web addresses its code writes
whole in a string, at most 16: `"https://api.example.com/v1"` gives
`api.example.com`, and an address put together with `..` gives none. Nothing
is listed at upload. The URL's host must match one of them exactly, ignoring
ASCII case. Any other host raises:

```text
host is not granted to this workshop script
```

A URL that does not read as an `http(s)://` address, or `ws(s)://` for a
WebSocket, raises this instead:

```text
url could not be read for its host
```

## Execution mode

A workshop script runs in unsafe mode when **allow unsafe scripts** is on when
it loads, whatever permissions it holds. With the setting off it runs in
standard mode. See [Limits](limits.md).

Unsafe mode lifts the execution limits only. It grants no permission the
version was not published with.

## Files and modules

[Assets](api/resources.md) come from the uploaded package. `require` loads the
script's helper modules from the package, with the same names and limits as a
local helper. Script data is kept in `lua\data\workshop\<item id>\`.

A workshop script is not watched for edits. Load it again from the Lua manager
to run a newer version. Unloading it releases the package.

If the site stops answering for a while, the workshop keeps the list it last
had and asks again, and nothing you loaded is unloaded. If the workshop is
turned off for the rest of the session -- the site refused it, or an answer
could not be trusted -- a workshop script you loaded keeps running and stays
listed under **workshop** in the Lua manager with only **unload**. It cannot be
loaded again or unsubscribed from until the game is started again. A script
whose item you unsubscribed from, or that staff removed, is unloaded on the
next library answer.

Errors name the script as `workshop:<name>`. Uploaded code has no line numbers.

## Profiles

A profile saves a loaded workshop script by its item. Loading the profile
restores it while you are still subscribed to the item, the way a local script
is restored. A script you already loaded this session starts at once. One you
did not is downloaded, and starts when it arrives with the control values and
binds the profile saved for it. A script you are no longer subscribed to is
skipped with a console message, like a missing local file, and so is one whose
download fails.

A profile loaded before the workshop has answered with your library waits for
that answer, for as long as the game keeps asking for it (about two minutes
from the start), and then starts or skips its workshop scripts as above. Until
the answer comes, and for the rest of a session the workshop was turned off in,
a profile stops no workshop script: the ones already running keep running, and
its local scripts load as usual. With the workshop turned off, a profile's
workshop scripts are skipped with a console message.

Loading another profile, resetting, or unloading or unsubscribing from the item
while its script is still on the way cancels it. Saving a profile while a
script is still on the way saves only the scripts that are running.

A config you didn't save on this machine (a workshop config, a pasted export,
an imported file or a script's `config.import`) brings its workshop scripts
with it. Each one you're subscribed to starts with the settings and keybinds
the config saved for it, the same way your own profile starts it. One that's
already running takes the config's settings. One you aren't subscribed to is
skipped with a console message: loading a config never subscribes you to
anything. If a script was updated since the config was saved and one of its
saved settings no longer fits, that script keeps its own settings (or doesn't
start) and the rest of the config still loads. Workshop scripts the config
doesn't name are stopped, as loading your own profile stops them. Scripts from
the author's lua folder never start, and your own lua folder scripts keep
running as they are.

A workshop config is never changed in place. With one selected, **save** writes
your own profile under its name, and you stay subscribed, so the workshop entry
keeps the author's newest version.
