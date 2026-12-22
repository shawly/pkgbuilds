# openwhispr-wakeword

Hands-free trigger for [OpenWhispr](https://github.com/OpenWhispr/openwhispr).
Say "OK Claude", talk, stop talking: Claude Desktop comes to the front,
OpenWhispr records and cleans up, and the text lands in Claude's input. End
with "send it" and it is sent too.

openWakeWord listens for the wake word. On a match the daemon raises the
Claude Desktop window through a one-shot KWin script, runs
`openwhispr --start-dictation`, watches the microphone with Silero VAD, and
runs `--stop-dictation` once you have been quiet for `silence` seconds
(`--cancel-dictation` if you never started talking). Both programs read the
microphone at the same time through PipeWire.

OpenWhispr then copies the cleaned-up text. The daemon reads it through
Klipper, removes a trailing send word, raises Claude again, pastes with
Ctrl+V through ydotool and presses Enter if the send word was there.

## Setup

```bash
systemctl --user enable --now ydotool.service openwhispr-wakeword.service
journalctl --user -u openwhispr-wakeword -f
```

OpenWhispr itself has to be running (its tray is enough), with auto-paste
turned off in its settings so that it only copies to the clipboard. Left on,
OpenWhispr pastes through its own RemoteDesktop portal helper, which KDE
reports as "Remote Control Started" from an unidentifiable application, and
the text arrives twice. Klipper has to be running too. Pasting and the
Enter key go through ydotool, which needs write access to `/dev/uinput`;
the `uaccess` udev rules that KDE Connect and others ship cover the active
session, otherwise join the `input` group.

Copy `/usr/share/doc/openwhispr-wakeword/config.toml.example` to
`~/.config/openwhispr-wakeword/config.toml` to pick a microphone or tune the
thresholds, then restart the service. `openwhispr-wakeword -n -v` prints
every score above 0.1 and logs triggers without acting on them, which is how
to pick a threshold.

`execute.onnx` is installed but not enabled. It is meant to press Enter on
"Execute", but it scored background noise higher than the spoken word, and a
false hit submits whatever has focus. Enable it in the config only after
checking your own scores.

`openwhispr-wakeword --toggle-mute` mutes and unmutes the running service.
Bind it to a key in System Settings, Shortcuts.

## Models

| File | Source | License |
| --- | --- | --- |
| `ok_claude.onnx`, `execute.onnx` | [voice-to-claude](https://github.com/Eumaios1212/voice-to-claude) | MIT |
| `melspectrogram.onnx`, `embedding_model.onnx`, `silero_vad.onnx` | [openWakeWord v0.5.1](https://github.com/dscripka/openWakeWord/releases/tag/v0.5.1) | Apache-2.0 (embedding), MIT (Silero VAD) |

The wake word models were trained on someone else's voice. If they miss or
misfire, openWakeWord's training notebook builds a new one from synthetic
speech; point a `[[triggers]]` entry at the result.
