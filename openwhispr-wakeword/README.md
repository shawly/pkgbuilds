# openwhispr-wakeword

Hands-free trigger for [OpenWhispr](https://github.com/OpenWhispr/openwhispr).
Say "OK Claude", talk, stop talking: OpenWhispr records, cleans up and pastes
the text.

openWakeWord listens for the wake words. On a match the daemon runs
`openwhispr --toggle-dictation`, watches the microphone with Silero VAD, and
runs the same toggle again once you have been quiet for `silence` seconds,
which makes OpenWhispr transcribe and paste. Both programs read the
microphone at the same time through PipeWire.

## Setup

```bash
systemctl --user enable --now ydotool.service openwhispr-wakeword.service
journalctl --user -u openwhispr-wakeword -f
```

OpenWhispr itself has to be running (its tray is enough). Pasting and the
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
