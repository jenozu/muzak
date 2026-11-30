# Product requirements — Muzak
## Purpose
Enable a beginner to create original electronic music while learning JavaScript and production terminology, without requiring Ableton or paid services.
## Users and workflows
Primary user: solo beginner producer on Windows. Create a project, set tempo, add tracks, write or visually edit patterns, audition, adjust effects, arrange sections, save and export. Import a reference recording, isolate stems, select a short region, inspect characteristics and develop an original sound recipe.
## Functional requirements
- R01 Transport: play, stop, seek, tempo, 4/4 initially; synchronized playhead.
- R02 Code: per-track Strudel editor, syntax highlighting, explicit evaluation, errors without crashing playback.
- R03 Tracks: add, rename, delete, reorder; drums, bass, synth, vocals and FX defaults; independent mute/solo/gain/pan and master gain.
- R04 Persistence: local projects, versioned schema, save/load and portable export; no silent data loss.
- R05 Arrangement: colored clips on bar grid; drag, duplicate, resize, snap, delete; intro/build/drop/outro sections.
- R06 Piano roll: add, move, resize, delete notes; quantization, polyphony, velocity; drum grid.
- R07 Effects: reverb, delay, low-pass, attack, release and gain controls; explicit units and defaults; supported edits update generated code.
- R08 Synchronization: structured patterns are canonical for visual tracks; supported code round-trips; arbitrary dynamic code remains code-only, never silently rewritten.
- R09 Audio export: render or record complete arrangement to WAV; disclose real-time rendering if necessary.
- R10 Reference audio: local MP3/WAV/FLAC import, waveform, seek, loop and region selection.
- R11 Separation: local Demucs job, progress/cancel/errors, four stems (vocals/drums/bass/other), aligned playback, solo and export.
- R12 Analysis: estimated BPM, pitch, spectral characteristics, onset/rhythm, optional Basic Pitch MIDI and classification; confidence/limitations visible.
- R13 Learning: contextual plain-language descriptions, JavaScript concepts, editable examples and guided exercises.
- R14 Library: save reusable patterns, presets, samples and sound recipes with provenance/license metadata.
- R15 Assistant: suggest original Strudel recipes from descriptions or analysis; optional external AI only with explicit opt-in and cost disclosure.
## Nonfunctional
Local-first, offline after dependencies/models/samples are installed; no telemetry by default; accessible keyboard controls; responsive desktop layout; recoverable errors; safe volume defaults; no arbitrary code execution in privileged backend. Target i5-12500T/32 GB RAM CPU-only; benchmark rather than promise separation speed.
## Scope
MVP R01–R04. Visual production R05–R09; reference analysis R10–R12; learning/library R13–R15. No VST hosting, professional mastering, collaboration, mobile parity or exact preset identification initially.
## Success
User can independently create, save, reopen and play an original multitrack project; later arrange visually and analyze a reference without cloud upload. No claim that separated stems or inferred effects are exact.