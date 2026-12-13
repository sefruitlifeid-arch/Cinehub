# CineAI Hub — backlog

State at handoff: **v13h**, live on GitHub Pages, last commit 6 Oct 2026.
Model facts below were checked in Oct 2026 — **re-check Higgsfield's current model list before
working on items 1–3**, it may have changed since.

## Ready to build (already proven by tests)

### 2. `staging` + `lightSources` fields per scene
Strongest proven improvement that is not built yet. In an A/B on a "DP at the monitor" commercial
shot, adding a concrete STAGING block (camera position, subject placement, foreground, depth layers)
turned AI key art into a believable set still; adding LIGHT SOURCES (each source named, placed,
colour temperature, what it hits, what falls to black) fixed the remaining "cheap AI" look.
- Two free-text fields per scene. Emit `STAGING:` right after `SHOT:`, and `LIGHT SOURCES:` before
  `CINEMA RIG:` in `bldImg`; mirror into `bldImgProse`, `bldSeed`, `bldSeedBlock`, `bldKling`.
- Technical Suggestion (`genSceneTechPrompt`) must fill both, otherwise they stay empty for imported
  scenes. Add a decision step "camera placement + blocking, then motivated light sources" before
  lens choice. Output them on separate lines (`SCENE_01_STAGING:` / `SCENE_01_LIGHT:`) — the current
  pipe-delimited line breaks if prose contains `|`.
- Open question for Yudo: re-run Technical Suggestion for old scenes, or add a "fill staging + light
  only" mode?
- Higgsfield Cinema Studio 4.0 accepts a structured `light_custom` rig (first source = key light) —
  possible future mapping.

## Needs one test first

### 1. Block Plan up to 30 s (Seedance 2.5)
`seedance_2_5` on Higgsfield does 4–30 s per generation (Oct 2026); app is hard-limited to 15 s /
3 shots in `sceneDur`, `buildBlockPlan`, the UI label and helper text. Test how many shots stay
clean in one 30 s generation before changing numbers. Note: Higgsfield Supercomputer's guide still
said 15 s max, and the export file targets `seedance_2_0` — keep the export in step.

### 3. Seedance 2.5 prompt syntax
Third-party guides (not ByteDance) suggest `0-5s:` timecodes instead of `[SHOT 1 — 0-5s]`, braces
for dialogue `{…}`, `<…>` for SFX, and specific reference labels ("@Image1 defines her face and
green jacket only") instead of the current `@Image1 = Laras (character)`. A/B before adopting.

### 4. Newer image models
Higgsfield now lists GPT Image 2.5, Nano Banana 2, Cinema Studio Image 2.5. Re-run the winning
prompts from the tests on them before naming them in the app or export dropdown.

## Bugs

### 5. Camera / lens silently substituted
`higgsRig()` only knows the 6 cameras in `HIGGS_CAM` and the lenses in `HIGGS_LENS`. Any other
dropdown pick (e.g. **Sony FX3**) falls through the regex map to the default **Sony Venice**, and a
generic lens ("Prime — Fixed focal, sharp") becomes **Cooke S4** — the prompt names gear the user
did not choose, with no warning. Decide with Yudo: map FX3-class bodies to the closest Higgsfield
body explicitly, show the substitution in the UI, or limit the dropdown to Higgsfield gear.

## To verify

### 6. Export Production .md in real use
Never run end to end. Test the exported file in Higgsfield Supercomputer (via Google Drive) and in
Claude + Higgsfield MCP. Watch for: does the agent STOP after Phase 1 for approval, and does it use
prompts verbatim? If it rewrites them, strengthen the EXECUTION RULES header.

## Later

- **7.** Rewrite `comp` of the 12 untested `STYLE_DICT` entries from adjectives to staging — only
  when a project actually uses that style, and test each.
- **8.** Repo `sefruitlifeid-arch/cinehub-v2` is dead (its file is named `index`, never served).
  Safe to delete.
- **9.** Higgsfield Cinema Studio 4 taxonomy mapping (lens types, emotion wheel, era / genre /
  pacing presets) — was waiting on screenshots from Yudo.
- Post-production recipe for capture artefacts (they never render from prompts), in order:
  crush latitude → chroma noise → grain → directional blur → chromatic aberration → vignette →
  downscale then upscale.
