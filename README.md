# Scene-Locked: The Milo Animation Formula

[![make.fun · u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/lixiong8703/milo-animation-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/lixiong8703/milo-animation-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

The formula that makes AI animation video of Milo the Orange Cat and the
Rain Lantern hold character, sound and visual quality scene after scene —
a prompt template, a workflow, the tool chain and its settings, applied
scene by scene from the first rainy street to the lantern's glow.

## The entry (997 characters, 160 words)

> PROMPT: [Milo: small orange tabby, big green eyes, blue knitted scarf]+[action]+[setting], Pixar 3D, 9:16, warm light, slow push-in, 5s/scene. LOCK1 CHAR: sheet+ref+seed 2026, same words+proportions every scene. LOCK2 SOUND: Milo meows only in ElevenLabs Milo-warm; rain -18dB, piano 60bpm, one mix; lantern hum 110Hz -24dB, silent till lit, same hum to the end; friends silent, no lines. LOCK3 LOOK: 1080x1920, 24fps, CFG 7, motion 5, one style, blue-night to gold colour arc, first-to-last frame, no in-scene cuts. NEGATIVE: no extra limbs, no text, no drift. WORKFLOW: 1 write sheet 2 Midjourney v6.1 stills seed 2026 --ar 9:16, check still vs ref 3 Runway Gen-4 img2video 4 ElevenLabs dub 5 CapCut assemble, grade LUT Warm-2. SCENES: S1 Milo walks alone down the first rainy street, lantern unlit. S2 lantern glows warm gold, rain turns to sparkles. S3 Milo shares the light with friends under one umbrella. BETWEEN: last frame seeds the next; ref in every scene; seed, voice, hum, LUT frozen.

## What it locks

- **Character** — one sheet, one ref image, seed 2026; Milo described with the
  same words and the same proportions in every scene; each still checked
  against the ref before any motion.
- **Sound** — rain at -18dB, piano at 60bpm, one mix across all scenes;
  Milo's meow only in the ElevenLabs Milo-warm voice; the lantern's hum
  (110Hz, -24dB) is silent until the lantern lights, then holds the same hum
  to the last frame; friends have no lines.
- **Look** — 1080x1920, 24fps, CFG 7, motion 5, one Pixar-style 3D look,
  warm gold LUT (Warm-2), a blue-night-to-gold colour arc, slow push-in,
  no cuts inside a scene, last frame seeding the next.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts   # writes /tmp/out/entry.txt
```

Node 22, no dependencies, no network. The program self-checks the house
gate (1–1000 characters, not only white space) before writing. Two runs
produce byte-identical output (see HANDOFF.md in the work directory for the
recorded sha256 values).

## License

MIT — see [LICENSE](LICENSE).
