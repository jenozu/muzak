# T01 — feasibility (in progress)
## Evidence
Official documentation https://strudel.cc/technical-manual/project-start/ describes custom UI via @strudel/web and documents version 1.0.3, initStrudel, pattern.play and hush. https://strudel.cc/technical-manual/packages/ recommends modular npm packages and lists the old React package as unmaintained. https://strudel.cc/workshop/recap/ documents gain, pan, filter, delay and room. https://strudel.cc/reference/ documents setcpm; use BPM/4 for one 4/4 bar per cycle.
## Decision
Use one shared engine and stack of patterns, not one independent scheduler per track. Prefer npm/Vite adapter in production; this isolated spike uses the documented pinned CDN build only for feasibility, not offline distribution. Track mute/solo filters included patterns; gain/pan/filter are event parameters, not yet independent post-FX buses. Test tails, master routing and phase continuity before claiming DAW mixer semantics. Structured visual tracks generate code; arbitrary JS stays code-only. Do not run untrusted imported JS in privileged context.
## License
Strudel AGPL-3.0: review compatible licensing, source availability and notices before distribution or network deployment. Repository license selection requires owner approval. Audit dependency/sample/model licenses separately; no sample files are bundled here.
## Run on Windows
From repo root on spike/t01-strudel, run py -m http.server 8000 --bind 127.0.0.1 then open http://localhost:8000/spikes/t01/ in Edge or Chrome. Internet required for CDN spike. Stop server with Ctrl+C. No Python packages or GPU required for this test.
## Test record (all runtime tests pending)
- [ ] Engine initializes; browser console free of errors.
- [ ] Play two original synth patterns together; verify audible rhythm.
- [ ] Change BPM 120 to 90 and apply; verify tempo.
- [ ] Test independent gain and left/right pan.
- [ ] Test mute, solo, both muted and unmute.
- [ ] Change cutoff; verify sound changes.
- [ ] Stop and verify silence; repeat play/stop ten times.
- [ ] Apply changes during playback; check phase continuity and duplicate scheduling.
- [ ] Enter invalid notation; check error and recovery.
- [ ] Validate offline npm installation, lockfile, sample loading and routing in follow-up spike.
- [ ] Record browser, OS, CPU/memory observations and approval of license approach.
No runtime playback, npm compatibility or Windows performance verified yet. Demucs remains a later local subprocess integration, with Python/PyTorch compatibility to be tested separately.
