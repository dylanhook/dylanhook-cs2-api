# Notify

Put a short message in the screen notification feed or the HUD chat.

## notify.screen

```text
notify.screen(text: string | number) -> true | nil
```

Adds a message at the top left of the screen. Available in every callback. A call during source loading raises an error. A zero-delay timer can announce a completed load.

```lua
timer.after(0, function()
    notify.screen("layout loaded")
end)
```

`text` must contain 1-160 bytes. Numbers are converted to text. Bytes 0-31 and 127, including newlines, tabs, and NUL, raise an argument error. Extra arguments are ignored.

The feed holds 6 messages shared with other scripts and Dylanhook notifications.
Adding another removes the oldest. A message lasts 5 seconds and fades over its
final 0.5 seconds. Leaving a level clears the feed. This call does not write to
the game console or Dylanhook log.

Notifications and [`console` messages](console.md#message-limits) share 8 output
calls per callback and a 256-call burst, refilling at 64 calls per second.
Reloading the script starts a fresh burst.

Success returns `true`. Output throttling and delivery failures return `nil` and set [`why.last()`](why.md#whylast) to one of these reasons:

| Reason | Meaning |
| --- | --- |
| `callback_limit` | This callback has used its 8 output calls. |
| `rate_limit` | The shared burst is temporarily empty. It refills with time. |
| `output_unavailable` | The notification feed could not accept the message. |

An unavailable feed still uses one allowance. These failures do not disable
the callback. Invalid arguments and unavailable callback contexts still raise
errors.

## notify.chat

```text
notify.chat(...: string | number | color) -> true | nil
```

Adds a line to the HUD chat, shown only to the player. Strings and numbers are
the line's text. A [`color`](../types/color.md) colors the text after it, up to
the next color. Text before the first color is white. Alpha is ignored.
Available in every callback. A call during source loading raises an error.

```lua
local gray = color(150, 150, 150)
local white = color(255, 255, 255)
notify.chat(gray, '[', white, 'john', color(110, 160, 255), 'hook', gray, '] ', white, 'round started')
```

The line takes 1-255 bytes of text and at most 32 arguments. Numbers are
converted to text. Bytes 0-31 and 127 raise an argument error, and so does an
argument of any other type.

The line is shown on the next client frame. A line not shown within one second
is discarded, which is what happens while no map is loaded. Leaving a level
discards lines not yet shown. Up to 16 lines from all scripts and Dylanhook can
wait.

`notify.chat` shares the output allowance of `notify.screen` and the
[`console` messages](console.md#message-limits).

Success returns `true`: the line is queued. Output throttling and delivery
failures return `nil` and set [`why.last()`](why.md#whylast) to one of these
reasons:

| Reason | Meaning |
| --- | --- |
| `callback_limit` | This callback has used its 8 output calls. |
| `rate_limit` | The shared burst is temporarily empty. It refills with time. |
| `output_unavailable` | The HUD chat could not be found when the game started. |
| `output_queue_full` | 16 lines are waiting for the next client frame. Retry later. |

An unavailable chat or a full queue still uses one allowance. These failures do
not disable the callback. Invalid arguments and unavailable callback contexts
still raise errors.
