# pt2-clone — WebAssembly build

ProTracker 2.3D clone running in the browser, built from the **pristine
upstream sources with zero modifications**. Everything web-specific lives
in this directory: one C shim, this Makefile, and the plain shell.

## What is in this directory

- `pt2_wasm_shim.c` — the only new C file. It adapts the original code to
  the browser purely by linker interposition (`-Wl,--wrap=<func>` in the
  Makefile): yielding the blocking main loop to the browser once per
  frame, window-relative mouse coords, running the one-shot file-lister
  and MOD2WAV threads synchronously, a few small no-ops
  (change-to-desktop, message box), and the audio-resume helper (see
  below). The IDBFS mount + first-run seeding live in the shell's
  preRun/onRuntimeInitialized, not in the shim (see shell.html).
- `Makefile.emscripten` — the build. Adds the shim to the pristine
  `src/` sources and the `--wrap` flags.
- `shell.html` — the Emscripten shell template (plain tracker page).
  The generated `pt2-clone.html` is built from it.
- `protracker-web.ini` — web defaults (same as `release/protracker.ini`
  except `HWMOUSE=FALSE`): on the web the OS cursor cannot move under
  touch, so the tracker draws its own software pointer sprite — the one
  whose colour shows the mode (grey idle, yellow play, blue edit,
  purple/green messages, red error).

## Build

Requires the Emscripten SDK (tested with emcc 7.0.3). From the repo root:

```
source ~/emsdk/emsdk_env.sh
make -f wasm/shim/Makefile.emscripten
```

Output: `www/pt2-clone.html` (+ `pt2-clone.js`, `pt2-clone.wasm`,
`pt2-clone.data`). The outputs are gitignored (see `www/.gitignore`)
and are NOT committed — rebuild them with the command above;
`make -f wasm/shim/Makefile.emscripten clean` removes them again.
`www/` (repo root, same convention as new-tracker's `www/`) is the
directory uploaded to the server. Verify no upstream file changed with
`git status --short` — only `wasm/` and `www/` should be untracked.

## Serve

Serve the repo root:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/www/pt2-clone.html (the plain tracker).
Files live in the browser's IndexedDB (`/pt2home`), so songs and samples
persist across reloads.

## Audio resume

Emscripten's `autoResumeAudioContext` registers one-shot listeners that
are consumed by the first user gesture, so after iOS suspends the
AudioContext on tab blur nothing ever resumes it and sound is lost until
reload. The shim exports `pt2_resume_audio()` (resumes
`Module['SDL2'].audioContext` — in emcc 7 the SDL2 port's state lives
on `Module['SDL2']`, not on a bare `SDL` global — whenever its state is
not `running`, covering `suspended` and iOS `interrupted`) and registers
persistent listeners at startup for `visibilitychange` (when visible),
window `focus`, `pageshow`, `pointerdown`, `keydown` and `touchstart`
that call it. The augmented shell (a later commit) can also call it
directly.

## Known limitations (all consequences of the no-source-change rule)

- **MOD2WAV render freezes the UI briefly.** The render thread runs its
  whole loop synchronously on the main thread, so while a module renders
  the tracker does not repaint and the abort button cannot be used. For a
  short module this is about a second.
- **Saves reach IndexedDB via the shell flush, within ~10 s.** There is
  no post-save sync in the original code (that function does not exist
  upstream), so a save writes into memory and the shells flush it to
  IndexedDB every 10 s and on page hide. Do not close the tab in the same
  second you save.
- **Real VU meters do not animate.** The scope thread does not run, so the
  shells drive `updateScopes()` once per frame instead — the oscilloscopes
  themselves animate, but `updateRealVuMeters()` is static inside the
  original sources and unreachable from the shell.
- **Sampling (microphone) is untested** in this build.
- The shells are plain HTML/JS; there is no app-shell caching or offline
  support.
