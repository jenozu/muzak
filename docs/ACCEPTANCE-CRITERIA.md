# Acceptance criteria
R01 play/stop/tempo controls work and playhead follows clock; stop releases audio.
R02 valid code plays; invalid code reports error without losing saved code.
R03 two tracks play together; mute/solo/gain/pan independently affect output.
R04 save/reopen restores tracks, tempo, code and assets; failed save preserves prior project.
R05 move/resize/duplicate clips with snapping; playback follows arrangement.
R06 note edits persist and affect playback; keyboard deletion works.
R07 effect changes audibly affect supported tracks and generated code.
R08 supported patterns round-trip without semantic loss; unsupported code is preserved.
R09 WAV opens in external player and matches intended arrangement.
R10 import supported formats and loop a selected region.
R11 four aligned stems playable; cancel/failure recover; no external upload.
R12 analysis displays estimates and uncertainty; optional MIDI opens in compatible tool.
R13 contextual lesson explains function and JavaScript concept.
R14 preset survives restart with provenance metadata.
R15 assistant is optional, produces editable suggestions, discloses external data/cost.
Run automated tests plus manual listening and Windows CPU benchmarks; record results, not assumed passes.