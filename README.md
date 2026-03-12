# tc-npc-audit

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue) ![License: MIT](https://img.shields.io/github/license/VoxCore84/tc-npc-audit) ![GitHub release](https://img.shields.io/github/v/release/VoxCore84/tc-npc-audit)

NPC audit and validation toolkit for TrinityCore (WoW 12.x / Midnight).

Cross-references game database against Wowhead data and LoreWalkerTDB to identify and fix:
- Missing creature spawns
- Incorrect factions, models, levels, classifications
- Equipment gaps
- Empty service NPCs (vendors/trainers with no data)
- Duplicate spawns
- Zone mismatches
- SmartAI orphans

## Scripts

| Script | Purpose |
|---|---|
| `validate_models.py` | Cross-ref creature models against DB2 data |
| `validate_factions.py` | Validate faction template IDs |
| `validate_level_ranges.py` | Check creature level ranges against ContentTuning |
| `validate_equipment.py` | Audit creature equipment templates |
| `cross_ref_npc_flags.py` | Cross-ref NPC flags (vendor/trainer/questgiver) |
| `cross_ref_npc_type_classification.py` | Validate creature type/classification |
| `cross_ref_zones.py` | Verify spawn zone assignments |
| `analyze_missing_spawns.py` | Identify NPCs in DB but not spawned |
| `analyze_mismatches.py` | General mismatch analysis |
| `audit_empty_services.py` | Find vendors/trainers with no service data |
| `audit_lw_quality.py` | LoreWalkerTDB data quality audit |
| `audit_lw_counts.py` | LoreWalker import count verification |
| `audit_lw_wave2.py` | Second wave LoreWalker audit |
| `compare_npc_names.py` | Name comparison against external sources |
| `find_duplicate_spawns.py` | Locate stacked/duplicate creature spawns |
| `fix_level1_npcs.py` | Fix creatures stuck at level 1 (missing CTD) |
| `extract_lw_smartai.py` | Extract SmartAI scripts from LoreWalkerTDB |
| `extract_all_coords.py` | Coordinate extraction utility |
| `extract_completion_category.py` | Quest completion category extraction |
| `extract_subtitles.py` | NPC subtitle extraction |

## Requirements

- Python 3.10+
- MySQL connector (`pip install mysql-connector-python`)
- Access to TrinityCore `world` database

## License

GPL-2.0
