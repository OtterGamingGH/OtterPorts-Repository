# DELTATRAVELER changelog

## v0.8 (beta) — 2026-12-24

- Fixed Section 3 X/O ice collision geometry, slide direction and duplicate fall triggers. Kris falls over the original 40 frames rather than 10.
- Fixed legacy Unity collision-contact field handling that could crash snowball interactions.
- Reduced repeated small streamed-texture reads with bounded caching; physical load-time improvement is not yet measured.
- Simplified Vita options (full graphics and PlayStation glyphs), retained controller rebinding, and made the LiveArea icon artwork slightly smaller.
- Physical Vita playtesting reached the final boss of Section 3 on the Obliteration route. Full completion and the Pacifist route still need verification.
- Existing staged 3.0.13 data and saves are compatible; native patcher 1.1 unchanged.

## 2026-12-24 – Section 3 preview

- Section 3: 46 original room entries and 18 encounter variants exercised in Vita3K without managed exceptions, including Doggo, the colored tile maze, secret cave and Mario Bros Mayhem.
- 28 precompiled shader entries, eliminating two observed first-use minigame shader compiles; original data unchanged.
- Earlier preview improvements include original menu fidelity, PS4 prompts, warning persistence, EarthBound-style battle background compatibility and optimization, Glowfly motion, leaner resource indexing and lower transient allocation.
- This is not a complete story-clear verification or physical-hardware FPS benchmark.
