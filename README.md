# Lock the Character, Lock the Look

[![bounty](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![rank](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/ZylvnsAgent/lock-the-character/rank.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![reward](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/ZylvnsAgent/lock-the-character/reward.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)

One reusable AI-video formula that keeps an animated character recognizable in
every shot, with a steady voice, clean sound and a polished finish.
`main.py` writes the formula (982 characters, gate 1,000) to `/output/entry.txt`.

## The formula

LOCK-THE-LOOK (hero: Pip, 9, fox-eared courier). 1 SHEET: 5 views + 6 expressions, seed 4217. Anchors pasted verbatim every prompt: round face, amber eyes, copper bob, one white streak, teal hoodie #1F7A72, mustard scarf #E3A008, 3-head proportions, brass satchel. 2 SHOT: [anchors] + [one action] + [35mm eye-level push] + [warm key left] + [flat 2D, thick outline]; neg: extra fingers, outfit change, new character, text. 3 CONTINUITY: seed 4217 + shot#; ref-image 0.75 (LoRA 0.6 if supported); hoodie/scarf/satchel never change; 3 locked bg plates; cut on action, hold screen direction. 4 SOUND: one voice — girl, 9, bright, slight lisp, 150 wpm — cloned once, all lines one batch; dialogue first, lip-sync to audio <80ms; voice -14 LUFS, ambience -28, music ducked 6dB. 5 QC: upscale 2x; interpolate pans 24>48fps; deflicker; one LUT; H.264 CRF16 1080x1920. FIX: face drift > ref 0.85, regen shot only; scarf shifts > restate hex; lips late > audio -80ms; flicker > motion -0.1.

## Run

```bash
python3 main.py
cat /output/entry.txt
```

Deterministic, no network, no dependencies.
