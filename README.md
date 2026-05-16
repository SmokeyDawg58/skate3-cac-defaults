# skate3-cac-defaults

Vanilla Skate 3 **CreateACharacter** model + texture PSGs (base game + DLC),
served as the restore-to-default source for the S3 Model + Texture Patcher.

The patcher fetches only the few files it needs per restore from
`raw.githubusercontent.com/SmokeyDawg58/skate3-cac-defaults/main/...` and
caches them locally, so the tool itself ships small instead of bundling
~560 MB.

```
createacharacter/
  model/cas_db/<Category>/0x................psg
  texture/0x................psg
```

Source: extracted from the original `createacharacter.big` (+ dway_park DLC)
with the official EA `bigfile.exe`; verified 4226/4226 entries match the
official archive listing exactly.
