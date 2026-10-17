# JARVIS AI Assistant

A Python desktop assistant that combines a PySide6 interface, Gemini Live interaction, local Kokoro speech synthesis, wake word detection, optional camera/screen input, and a Three.js avatar.

The project explores asynchronous audio/video processing and model tool calling in one desktop application. It is an experimental prototype. Its model-directed file and application tools currently run without an approval step or filesystem boundary; evaluate it in a disposable environment with no sensitive files or accounts.

## Capabilities

- Typed conversation and microphone input activated by the `hey_jarvis` wake word model.
- Gemini Live text responses with local Kokoro text-to-speech and an animated avatar.
- Switchable visual context: camera, screen, or none. The default is `none`.
- Model tools for file operations, launching applications, opening websites, YouTube playback, and media controls.
- Google Search and code execution tools declared to Gemini, subject to provider/model support.
- An experimental image generation request to a Hugging Face inference endpoint.
- Weather widgets using Open-Meteo and an embedded browser profile.

The model identifier in `jarvis.py` is `gemini-live-2.5-flash-preview`. Model availability, tool combinations, API compatibility, and account access must be verified before running; the repository does not include a recorded compatibility test.

## Architecture

```text
PySide6 interface <-> AI_Core background event loop <-> Gemini Live
                     |-> microphone / optional visual frames
                     |-> local file and application tools
                     `-> Kokoro TTS -> audio output
QWebEngineView -> avatar_renderer.html -> Three.js
```

| Path | Purpose |
| --- | --- |
| [`jarvis.py`](jarvis.py) | GUI, AI session, tool handlers, wake word, and audio/video processing |
| [`avatar_renderer.html`](avatar_renderer.html) | Three.js avatar and talking animation |
| [`fonts/nyxerin.otf`](fonts/nyxerin.otf) | Bundled UI font asset |
| [`requirements-runtime.txt`](requirements-runtime.txt) | Direct imports needed by the current application |
| [`requirements.txt`](requirements.txt) | Historical package snapshot; incomplete for the current application |
| [`.env.example`](.env.example) | Placeholder API configuration |

## Setup

Use a desktop Python environment with microphone/speaker access, a graphical display, and Qt WebEngine support. Python 3.10 or later is the starting baseline; no clean-install environment or lockfile is verified in the repository. PyAudio may require PortAudio/native build support, and Kokoro may require platform speech dependencies.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements-runtime.txt
```

The runtime manifest lists direct third-party imports and retains the existing Kokoro version. It is a dependency starting point, not a tested package lock. The older `requirements.txt` contains unrelated or overlapping packages and omits current core imports such as PySide6 and Google GenAI; do not assume that file alone installs the application.

Copy `.env.example` to `.env` in the repository root and set:

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Required; the application exits if it is missing |
| `HUGGINGFACE_API_KEY` | Optional token read by the experimental image generation tool |

Keep `.env` private. The code loads it using `python-dotenv`; the example contains no working keys. A compromised key must be revoked at its provider, even after removing it from a repository.

Run from the repository root so avatar, font, and cache paths resolve:

```bash
python jarvis.py
```

First use can download OpenWakeWord and Kokoro model assets. The avatar imports Three.js from `unpkg.com`; network access is needed for those remote modules unless you package them locally.

## Use and data flow

- Type a request in the interface, or say the wake phrase to activate microphone forwarding.
- Select camera or screen mode only when you intend to share those frames with the model. Visual frames are streamed while that mode is selected, independently of wake word activation.
- Use `none` to stop collecting visual context. Wake word detection continues listening locally while the application is running.
- Image generation writes to `generated_images/`; model caches and the embedded browser profile also persist locally.

Text requests, active microphone audio, selected visual frames, and tool results can be sent to external AI services. File reads return file contents to the model. Avoid sensitive material in the environment used for demonstrations.

## Known limitations

- On Windows, application launching builds a shell command from the model-provided application name. This needs an allowlist and shell-free execution before use outside a disposable demonstration environment.
- File read/write/list tools accept arbitrary paths. There is no enforced workspace sandbox, path containment check, or confirmation before model-directed changes.
- Preview model names and external API endpoints can change. Image generation and Gemini tool combinations are not guaranteed to work with a particular account or service version.
- The UI includes fixed demonstration weather coordinates rather than automatic location detection; edit the weather request URLs to change them.
- Debug logging is enabled and may include conversation fragments, generated prompts, paths, and provider error details. Review logs before sharing.
- The bundled font's provenance and redistribution permission should be confirmed separately; the source code license does not establish a license for third-party assets.
- No automated test suite, installation matrix, performance measurement, or end-to-end provider test is included.

## Validation

Before a demonstration, verify dependency resolution in an isolated environment, provider model access, microphone/output selection, wake word activation, typed responses, avatar loading, and explicit camera/screen selection. Use temporary files and allowlisted applications when evaluating tools. Review file containment and action approval as the next hardening work.

## License

Source code is distributed under the [MIT License](LICENSE). Third-party models, libraries, API services, and bundled assets have separate terms.
