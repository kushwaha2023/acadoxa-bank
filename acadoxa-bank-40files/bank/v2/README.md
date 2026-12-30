# Acadoxa bank v2 (subject-wise)

Har subject ki apni file, har bhasha alag.

- Rasta: `bank/v2/<group>/<lang>/part-01.json` (bada group ho to part-02, part-03...)
- `group` = subject chip ka slug, jaise `neet-physics`, `c9-maths`, `upsc-polity`
- `lang` = `hinglish`, `hi`, `en`
- List + count + sha256: `bank/v2/manifest.json`
- File format: `{"z": "<base64 of raw-deflate JSON>"}`, andar `{schemaVersion, group, language, part, parts, count, questions:[{id, topic, level, question, options, correct, explanation, fact?}]}` — bilkul v1 data.json jaisa.
- `level` 1..4 = EASY / NORMAL / HARD / EXTRA HARD (MIXED app side par banta hai).
- `fact` sirf un files me hai jinme fact-group column tha (class 8 files me nahi).
