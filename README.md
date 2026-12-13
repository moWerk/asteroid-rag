# asteroid-rag

Curated AsteroidOS engineering knowledge, kept as structured JSON so an LLM can
retrieve it instead of guessing. This is the public subset of a larger private
working corpus, synced at stop points rather than continuously.

The investigation files label what is actually known. `confidence` is one of
`confirmed`, `inferred` or `recalled`, and `confirmed` means a named artifact
exists: a device log, a build, a measurement, a PR. There are 288 such labels
across the files below. Findings that turned out wrong are kept with the
correction attached, because the dead ends are the part that saves the next
person time. `watchface_design_spec.json` and the device database are
prescriptive references rather than investigation records, so they carry no
per-entry labels, and `pike_ble_arc.json` is one arc's summary, resolved on
hardware in 2026-11 and labelled as a whole rather than per entry.

## Files

| file | what it holds | confidence-labelled entries |
|---|---|---|
| `qml_patterns.json` | QML gotchas and Qt5 to Qt6 migration patterns | 99 |
| `porting_guide.json` | how the fleet's experienced porters make a vendor Android kernel work under AsteroidOS: recurring symptom classes, the patch survey behind them, and per-device arcs | 68 |
| `platform_and_build.json` | Yocto and Qt/QML platform knowledge, dumping and flashing mechanics | 53 |
| `sol_port_findings.json` | one port start to finish, the Pixel Watch 3: what booted, what did not, and the order it was found in | 45 |
| `wiki_reference.json` | what the wiki documents and the decisions behind the pages | 13 |
| `visual_design_guide.json` | design language: typography, colour, layout, ambient/AoD, Qt6 layout tuning | 5 |
| `recipe_style_guide.json` | bitbake recipe conventions | 5 |
| `watchface_design_spec.json` | self-contained watchface authoring and Qt6 spec | reference |
| `20260414_device_db_final.json` | per-device database | reference |
| `pike_ble_arc.json` | Bluetooth bring-up on the Polar M600: the backports framework shape, the LE peripheral blocker and the firmware byte that fixed it | summary |

## Scope

Held back on purpose: anything carrying a person's private words, machine and
infrastructure records, hardware identifiers, and raw session transcripts. The
corpus rule is that a RAG holds distilled knowledge, not logs. What that
excludes in practice: the per-device handover documents and investigation logs,
which are raw captures full of addresses, and the files that quote named
maintainers verbatim from chat, because a quote is theirs to publish and not
ours.

Build machine names, the paths that exist only on them, and e-mail addresses
are substituted on every sync, and the sync refuses to write when a pattern
gate matches a known-private literal. Against the private originals,
`platform_and_build.json` is published with 65 lines redacted,
`porting_guide.json` with 17, `sol_port_findings.json` with 7,
`qml_patterns.json` with 3, `watchface_design_spec.json` with 2,
`pike_ble_arc.json` with 2 and `wiki_reference.json` with 2. The other three
files are byte-identical.

Knowledge in here came from AsteroidOS maintainers and contributors, named at
the point of use where it is theirs. Correct the record by opening an issue.

## Related repositories

- [moWerk/sailfish-rag](https://github.com/moWerk/sailfish-rag): the same idea
  for SailfishOS and for mainline porting, kept separate on purpose so a
  retrieval cannot confidently answer from the wrong platform.

## Licence

Copyright (C) 2026 Timo Könnecke (moWerk) <mo@mowerk.net>

`SPDX-License-Identifier: GPL-3.0-or-later`

This corpus is free: you can redistribute it and/or modify it under the terms
of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. See [LICENSE](LICENSE). It is distributed in the hope that it will be
useful, but WITHOUT ANY WARRANTY, without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

The licence covers this compilation and its wording. Individual facts about
AsteroidOS are not anyone's to license, and where a finding is a contributor's
it is named at the point of use.
