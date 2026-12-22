# Troubleshooting

## Log

The proxy writes its debug messages to the Enigma2 debug log with the prefix `SPC:`. To get them:

1. Set the log level to *DEBUG*, in **StreamProxyCockpit - Setup** (`config.plugins.streamproxycockpit.debug_log_level`) or in the setup of the plugin that uses the proxy.
2. Reproduce the problem and attach the Enigma2 debug log.
3. Set the level back afterwards: the debug log is large.

Lines of the plugin that provides the channel have their own prefix (`PTV:` for PlutoTVCockpit, for example).

## Reading a log

Every line of a channel starts with `<channel id>/<window>:`. The lines worth looking for:

| Line | Meaning |
|---|---|
| `window: media=... audio=... mux=... since_prev=...` | One per window: its length, the sizes that went in, how long the mux took, the distance to the window before |
| `Event: window cut ... audio_covered=False` | The window was muxed with silence because its audio was not there. A `late-audio window upgrade applied` line follows when the audio came later; `no audio ever covered this window` when it never did |
| `window start: ...` | How a window joins the one before it after a content switch: whether the continuity counters carry on and whether it starts on an IDR picture |
| `continuity counter JUMP without discontinuity flag` | A counter that does not carry on, without the flag that allows it |
| `playlist offered: segments a-b ...` | What the player was offered, and how old the newest window was |
| `cache hit ... age=... newer=... request=...` | The player asked for a window: how long ago it was published, how many windows are newer, and which request it is (more than 1 is a retry after a stall) |
| `fetch error ...` | A request to the stream server failed (the `jwt=` token is replaced in the log) |

To compare what the proxy delivers with what was recorded, play the same channel from a timeshift or a recording: it is written from the same windows.

## Common problems

| Problem | What to check |
|---|---|
| The channel does not start, `SPC: ... can't resolve` in the log | The plugin could not look up the stream address. Check its own log lines; the channel may be off air or blocked in your region |
| The channel played before an update and not now | Update the bouquet of the plugin so it gets the lazy addresses. A bouquet written by an older version holds addresses of the old kind |
| Distorted video for a few seconds when an ad starts | The channel is played without the proxy. Check that **Stream proxy** is on in the plugin's setup and that the bouquet was updated afterwards |
| A recording is cut at an ad break | The recording was made from the address of the stream, not through the proxy. Same checks as above |
| Nothing at all plays through the proxy | `ffmpeg` is missing on the receiver, or port 7654 on `127.0.0.1` is used by another program |
| A channel keeps being downloaded after you zapped away | A recording or timeshift of that channel is still running; it is closed when the last one is done |
