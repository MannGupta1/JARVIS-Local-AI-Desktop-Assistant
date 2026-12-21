# JARVIS

A local, offline assistant for Arch Linux with Hyprland.

## Install
```sh
sudo pacman -S --needed uv ollama portaudio playerctl wireplumber
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -r requirements.txt
```

## Models (download while online)
Ollama (start the server first with `ollama serve` or your systemd service):
```sh
ollama pull qwen2.5:7b
```
Piper voice:
```sh
mkdir -p ~/.local/share/jarvis/voices
python -m piper.download_voices en_US-lessac-medium --data-dir ~/.local/share/jarvis/voices
```
The Whisper model also has to be downloaded once, by the speech-to-text module.
`piper-tts` is GPL-3.0; check that this suits your licence.

## Run
```sh
python main.py            # text mode
python main.py --voice    # press Enter, speak, silence ends recording
python main.py --debug    # show tracebacks
pytest
```
Type `exit` or `quit` to leave, or press Ctrl+C. Confirmations must be typed as `yes`, also in voice mode.

## What you can ask
- Open an application listed in the settings ("open Firefox")
- List a folder, read or create a text file (inside allowed folders only)
- Switch workspace (1-10), list windows, close the active window
- Play/pause, next, previous, set volume
- CPU, memory or battery status
- Remember and recall facts
- Fetch a page from an allowed domain (only if networking is enabled)

## Troubleshooting
| Problem | Fix |
|---|---|
| `Missing module` | Activate `.venv`, install requirements, run from the repo root |
| Ollama not reachable | `ollama serve` |
| Model missing | `ollama pull qwen2.5:7b` |
| `Voice unavailable` or no audio | Check `portaudio`, microphone and voice files; text mode still works |
| `hyprctl` commands fail | Run inside Hyprland and check the `hyprland_config` setting (`lua` or `hyprlang`) |

## Known limitations
- One tool call per request, and tool results are not sent back to the model.
- "Search for files" means listing a folder; there is no recursive search.
- No delete, move or shell tools, by design.
- Spoken replies are cut at about 500 characters. Text mode does not speak.
- No wake word, GUI or browser automation.
