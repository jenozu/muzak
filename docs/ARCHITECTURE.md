# Architecture
Proposed React + TypeScript + Vite frontend; CodeMirror editor; Strudel engine adapter; WaveSurfer.js for waveforms; Python FastAPI local service; Demucs, librosa and optional Basic Pitch; SQLite project metadata and local asset files. Validate package APIs, versions, licenses and Windows compatibility in a spike.
## Boundaries
UI -> project store -> transport/engine adapter -> audio output. Structured clip model -> deterministic code generator; restricted parser -> structured model. Freeform code tracks are isolated from visual editing. Audio jobs -> loopback API -> worker subprocess -> job directory -> stem assets.
## Data
Project {schemaVersion,id,name,bpm,tracks,clips,assets}; Track {id,name,type,mode,code,gain,pan,mute,solo,effects}; Clip {id,trackId,startBeat,lengthBeats,notes}; Note {pitch,startBeat,durationBeats,velocity}; Asset {id,path,format,provenance,license}; Job {id,state,progress,error,outputs}. Use stable IDs, atomic saves and migrations. Relative asset paths in portable bundles.
## Engine spike
Verify Strudel embedding, shared transport, track routing, scheduling, stop cleanup, sample loading, effect mappings, and arrangement scheduling. Do not assume arbitrary Strudel AST can round-trip. Test structured subset and reject unsupported edits visibly.
## Security
Bind backend to loopback, restrict origins, validate uploads and size, avoid shell interpolation, use per-job directories, prevent path traversal, isolate evaluated code from filesystem and secrets. No network access by default for imported code. Review AGPL obligations before distribution; audit model and sample licenses.
## Testing
Unit tests for model/generator/parser; integration for transport, persistence and job lifecycle; browser end-to-end workflows; manual audio checks and CPU benchmarks. Pin dependencies after validation.