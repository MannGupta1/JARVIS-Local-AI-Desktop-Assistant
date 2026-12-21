# JARVIS integration contract, v1.0

Give this file and the skeleton to every agent. Where prose and code disagree, `jarvis/core/models.py` wins.

## 1. Ground rules
- Run from the repo root: `python -m jarvis.main`. Imports are absolute (`from jarvis.core.models import ToolResult`).
- Everything is synchronous. No asyncio.
- Edit only the files you own. Keep every public signature. No new dependencies without a change-log entry.
- `core/models.py`, `tool_registry.py`, `permission_manager.py` are complete and frozen.

| Workstream | Files |
|---|---|
| Brain | `core/brain.py` |
| Orchestration | `core/assistant.py` |
| Voice | `voice/*` |
| Tools | `tools/*` (`system_info.py` is the finished example) |
| Memory | `memory/memory.py` |

Each agent adds `tests/test_<module>.py`. Tests must not need a microphone, Ollama, Hyprland or internet; use fakes.

## 2. Setup (Arch)
```sh
sudo pacman -S --needed uv ollama portaudio playerctl wireplumber   # done by a human, never by JARVIS
uv venv --python 3.12 && source .venv/bin/activate                 # pinned to avoid missing wheels
uv pip install -r requirements.txt
ollama pull qwen2.5:7b
mkdir -p ~/.local/share/jarvis/voices
python -m piper.download_voices en_US-lessac-medium --data-dir ~/.local/share/jarvis/voices
pytest
```
Download the Ollama model, Whisper model and Piper voice while online. After that JARVIS runs offline.
`piper-tts` is GPL-3.0; check this suits your project's licence. SQLite comes from Python's `sqlite3`.

## 3. Signatures
```python
# registration and execution
ToolRegistry(permissions: PermissionManager)
ToolRegistry.register(*, name: str, description: str, args_model: type[ToolArgs],
                      handler: Callable[[ToolArgs], ToolResult], category: PermissionCategory) -> None
ToolRegistry.specs() -> list[ToolSpec]
ToolRegistry.execute(name: str, arguments: dict, confirm: Confirmer | None = None) -> ToolResult
register_tools(registry: ToolRegistry, settings: Settings) -> None        # every tools/ module
register_tools(registry, settings, memory: Memory) -> None                # memory/memory.py only

# permissions
PermissionManager(policy_path: Path)
PermissionManager.check(tool_name: str, category: PermissionCategory) -> PermissionDecision
resolve_in_roots(path: str, roots: tuple[Path, ...]) -> Path
Confirmer = Callable[[str], bool]

# brain
OllamaBrain(settings: Settings, client: httpx.Client | None = None)
OllamaBrain.decide(user_text: str, history: list[Message], tools: list[ToolSpec]) -> ToolCall | TextResponse

# voice
Microphone(settings).record_until_silence(max_seconds: float = 15.0) -> np.ndarray
SpeechToText(settings).transcribe(audio: np.ndarray) -> str
TextToSpeech(settings).speak(text: str) -> None

# orchestration
Assistant(brain, registry, memory, confirm, settings)
Assistant.handle_text(user_text: str) -> str
Assistant.run_text() -> None
Assistant.run_voice(microphone, stt, tts) -> None

# memory
Memory(db_path: Path)
.add_message(role, content) -> None     .recent_messages(limit=10) -> list[Message]
.remember(key, value) -> None           .recall(key) -> str | None          .close() -> None
```

## 4. Examples
Registration (full version in `tools/system_info.py`):
```python
class SetVolumeArgs(ToolArgs):
    percent: int = Field(ge=0, le=100)

def set_volume(args: SetVolumeArgs) -> ToolResult:
    try:
        subprocess.run(["wpctl", "set-volume", "@DEFAULT_AUDIO_SINK@", f"{args.percent}%"],
                       check=True, capture_output=True, timeout=5)
    except (OSError, subprocess.SubprocessError) as exc:
        raise ToolError("Could not change the volume.") from exc
    return ToolResult(success=True, message=f"Volume set to {args.percent} percent.",
                      data={"percent": args.percent})

registry.register(name="set_volume", description="Set output volume.", args_model=SetVolumeArgs,
                  handler=set_volume, category=PermissionCategory.ACTION)
```
Execution:
```python
result = registry.execute("get_system_info", {"metric": "memory"}, confirm=confirm_on_keyboard)
# {"success": true, "message": "Memory usage is 41 percent.", "data": {"metric": "memory", "percent": 41.3}}
```
Brain replies (exactly these keys, no others):
```json
{"type": "tool_call", "tool": "set_volume", "arguments": {"percent": 30}}
{"type": "response", "message": "Arch Linux is a rolling-release distribution."}
```

## 5. Fixed tool catalogue
| Module | Tool | Arguments | Category |
|---|---|---|---|
| applications | `open_application` | `app_id: str` (key of `settings.applications`) | action |
| filesystem | `list_directory` | `path: str` | safe |
| filesystem | `read_text_file` | `path: str` (UTF-8, max 20 000 chars) | safe |
| filesystem | `create_text_file` | `path: str, content: str` (never overwrites; open mode `x`) | sensitive |
| hyprland | `switch_workspace` | `workspace: int` (1-10) | action |
| hyprland | `list_windows` | none | safe |
| hyprland | `close_active_window` | none | sensitive |
| media | `media_control` | `action: "play_pause" \| "next" \| "previous"` | action |
| media | `set_volume` | `percent: int` (0-100) | action |
| system_info | `get_system_info` | `metric: "cpu" \| "memory" \| "battery"` | safe |
| internet | `fetch_page` | `url: str` | network |
| memory | `remember_fact` | `key: str, value: str` | action |
| memory | `recall_fact` | `key: str` | safe |

There is deliberately no delete, move, shell or "run command" tool.

The answer must be in `message`, because the model does not see tool results. For example, `list_directory` names the files in `message`.

**Hyprland.** Dispatch syntax depends on the user's config type (`settings.hyprland_config`):

| Operation | `lua` (0.55+ Lua config) | `hyprlang` (.conf) |
|---|---|---|
| switch | `["hyprctl","dispatch", f"hl.dsp.focus({{ workspace = {n} }})"]` | `["hyprctl","dispatch","workspace",str(n)]` |
| close | `["hyprctl","dispatch","hl.dsp.window.close()"]` | `["hyprctl","dispatch","killactive"]` |

The Lua argument is evaluated as code: interpolate validated integers only, never strings. Treat output other than `ok` as failure. List windows with `["hyprctl","-j","clients"]`. Test on the demo machine early.

**Internet.** Register nothing unless `settings.allow_network`. HTTPS only, hostname exactly in `allowed_domains`, `follow_redirects=False`, `trust_env=False`, 10 s timeout, cap the response size.

## 6. Brain
`POST /api/chat` with:
```python
{"model": settings.ollama_model, "stream": False, "messages": [system, *history, user],
 "format": brain_output_schema([t.name for t in tools]), "options": {"temperature": 0}}
```
The system prompt includes each tool's name, description and `parameters`. Parse `response.json()["message"]["content"]` with `parse_brain_output`. On invalid output retry once, then raise `BrainError`. Convert all httpx and JSON errors to `BrainError`. The schema does not constrain the inside of `arguments`; the registry validates it.

## 7. Orchestration
`handle_text`:
1. Blank input returns `""`.
2. `history = memory.recent_messages(settings.history_limit)`
3. `out = brain.decide(user_text, history, registry.specs())`
4. `ToolCall`: `result = registry.execute(out.tool, out.arguments, confirm)`; reply is `result.message`. `TextResponse`: reply is `out.message`.
5. Store the user text and the reply. **For tool turns store `"[ran <tool>: ok|failed]"` instead of the reply**, so file or web content never enters later prompts.

One tool call per turn. Never feed a tool result back to pick another tool. In voice mode, speak at most about 500 characters and print the full reply. Never record while speaking.

## 8. Errors
| Where | Rule |
|---|---|
| Tool handlers | Return `ToolResult`, or raise `ToolError("user-safe text")` |
| `execute` | Never raises `Exception`; failures carry `data.error_code` (see `ErrorCode`) |
| Brain, voice, memory | Raise only `BrainError`, `VoiceError`, `MemoryStoreError` |
| `handle_text` | Catches everything, returns a short apology, logs the traceback |
| Startup | `ConfigError` exits with code 1; a bad policy file never falls back to "allow" |

Use `logging`. Do not log audio, file contents or remembered values.

## 9. Security checklist
- Subprocesses: argument list, fixed executable, `timeout=`, never `shell=True`, never `sudo`/`pkexec`, never `os.system`.
- `open_application` uses `Popen(argv, start_new_session=True)` with stdin, stdout and stderr set to `DEVNULL`; the model supplies only the `app_id`.
- All file access goes through `resolve_in_roots`.
- Model output cannot set permissions, categories or confirmation. SENSITIVE and NETWORK cannot be configured to `allow`.
- Confirmation is typed, and its prompt is built by the registry, not the model.
- File and web text is untrusted data.

## 10. Six-hour plan
| Hour | Goal |
|---|---|
| 0-0.5 | Setup, tests pass, downloads started |
| 0.5-3 | Modules built in parallel |
| 3-4 | Text mode end to end |
| 4-5 | Voice |
| 5-6 | Demo rehearsal, fixes only |

If time runs short, cut `internet`, then memory facts, then voice polish.

## 11. Change log
Record every interface change here: date, author, what changed, who is affected.
- 1.0: initial contract.
- 1.0.1 (merged repo): unified all workstreams into a single package; aligned `OllamaBrain`, `Memory`, `Microphone`, `SpeechToText`, `TextToSpeech`, and `jarvis/main.py` (`permissions_path`, `/api/tags` JSON check) with the v1.0 contract; folded non-breaking policy/sandbox hardening (regular non-world-writable policy file, duplicate-key rejection, `ConfigError` on `sensitive`/`network: "allow"`, hardlink/special-file/broad-root checks) into `permission_manager.py` while keeping `PathNotAllowedError` and relative-path support.
