# plantfolio-common-plants

[![Dataset version](https://img.shields.io/badge/dataset-v1.11.0-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)

Open plant-care dataset: 980 houseplants and garden plants with watering intervals, light, humidity and temperature preferences, toxicity, USDA hardiness zones, and scientific names, in English, Spanish, Simplified Chinese, and Traditional Chinese. It is the built-in plant library of [Plantfolio](https://plantfolio.luminoid.dev), the plant care app for iPhone, iPad, and Mac ([App Store](https://apps.apple.com/us/app/plantfolio-plus/id6757148663) · [Mac App Store](https://apps.apple.com/us/mac-app/plantfolio-plus/id6757148663)), published as plain JSON so anyone can fork it, host it, or reuse it.

**980 plants** | **30 categories** | **4 locales** (EN, ES, ZH-Hans, ZH-Hant) | **v1.11.0**

Care intervals, light/humidity/temperature preferences, toxicity (ASPCA-aligned), soil pH, drainage, origin, growth rate, propagation methods, hardiness zones (USDA 1–13, 100% coverage), scientific nomenclature (POWO/Kew), and localized descriptions.

> **Disclaimer** — This dataset is provided for general informational purposes only. It is not maintained by horticultural or botanical professionals and may contain inaccuracies or omissions. Care recommendations and toxicity information are best-effort compilations — do not rely on them as a substitute for expert advice. For plant identification, toxicity concerns, or specialized care, consult a qualified horticulturist, botanist, or veterinarian.

---

## Table of Contents

- [Background](#background)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Data Architecture](#data-architecture)
- [Scripts](#scripts)
- [Data Conventions](#data-conventions)
- [Categories](#categories)
- [Schema Reference](#schema-reference)
- [Custom Data Source](#custom-data-source)
- [Pre-built Data URLs](#pre-built-data-urls)
- [Documentation](#documentation)
- [Related projects](#related-projects)
- [License](#license)

---

## Background

**Plantfolio** is a plant care app for iPhone, iPad, and Mac. It helps users track watering schedules, care records, growth history, and photos. This dataset powers the app's default common plants library — the built-in suggestions when adding a new plant.

Each plant entry includes descriptions, care tips, seasonal watering intervals, light/humidity/temperature preferences, toxicity classification, soil pH, drainage, geographic origin, growth rate, propagation methods, and USDA hardiness zones (1–13, all 952 plants). The dataset has been audited for metadata completeness, naming overlaps, and translation sync across EN, ES, ZH-Hans, and ZH-Hant.

Fork this repo to build your own data source — keep the same structure so Plantfolio can parse it. Found errors or have ideas? Open an issue or pull request.

Contributions are accepted under this repository's license (CC BY-NC-SA 4.0). Because the dataset also ships inside the Plantfolio apps, by opening a pull request you additionally grant Luminoid a perpetual, worldwide, royalty-free license to use, modify, and distribute your contribution in Plantfolio and other Luminoid products, including commercially. If you cannot grant that, please say so in the pull request instead of submitting the change.

---

## Quick Start

```bash
# Full build + validate + all audits (run before release)
python3 scripts/release.py

# Build dist/ only
python3 scripts/merge_plant_data.py

# Quick quality summary
python3 scripts/audit_quality.py
```

**Workflow:** Edit `source/` → `sort_plants.py` → `merge_plant_data.py` → `dist/` → validate + audit

No external Python dependencies — all scripts use stdlib only.

---

## Repository Structure

```
plantfolio-common-plants/
├── source/                              # Source data — edit these
│   ├── common_plants_metadata.json          # Shared metadata (intervals, preferences, category)
│   ├── common_plants_language_en.json       # English (typeName, description, careTips, origin)
│   ├── common_plants_language_es.json       # Spanish translations
│   ├── common_plants_language_zh-Hans.json  # Simplified Chinese translations
│   └── common_plants_language_zh-Hant.json  # Traditional Chinese translations
│
├── dist/                                # Generated merged JSON — DO NOT EDIT
│   ├── common_plants.json              # Merged EN (language + metadata)
│   ├── common_plants_es.json           # Merged ES
│   ├── common_plants_zh-Hans.json      # Merged ZH-Hans
│   └── common_plants_zh-Hant.json      # Merged ZH-Hant
│
├── scripts/                             # Build, validate, and audit tools
├── docs/                                # DATASET.md, AUDIT.md, RELEASE.md
├── CHANGELOG.md                         # Version history (data changes only)
└── VERSION                              # Current version number
```

---

## Data Architecture

### Source vs. Dist

| | Source (`source/`) | Dist (`dist/`) |
|---|---|---|
| **Structure** | Metadata separate from language files | Merged into one file per locale |
| **Edit?** | Yes — all edits happen here | No — generated by `merge_plant_data.py` |
| **Files** | 1 metadata + 4 language files | 4 merged files |
| **Used by** | Scripts, contributors | App (custom URL download) |

### Source Files

**Metadata** (`common_plants_metadata.json`) — Dictionary keyed by plant ID. Contains watering intervals, light/humidity/temperature preferences, toxicity, soil pH, drainage, watering method, lifespan, category, hardiness zones, growth rate, and propagation methods.

**Language files** (`common_plants_language_*.json`) — Array of plant entries per locale. Each entry has `id`, `typeName`, `description`, `commonExamples`, `careTips`, and `origin`. The first element is a `_metadata` header with version, plant count, and category translations.

### Merge Process

`merge_plant_data.py` combines each language file with metadata:
- Joins entries by plant ID
- Translates category names to the target locale
- Adds `categoryIndex` for client-side sorting
- Prepends `_metadata` header (version, totalPlants, sorting info)

### Plant Count Tracking

- `_metadata.plantCount` in metadata must match the number of plant entries
- `_metadata.totalPlants` in language files must match entry count
- Release validation fails on mismatch — update when adding or removing plants

---

## Scripts

### Build Pipeline

| Script | Purpose |
|--------|---------|
| `release.py` | Full pipeline: sort → merge → validate → all audits |
| `sort_plants.py` | Sort source by category then ID; reorder keys to canonical order |
| `merge_plant_data.py` | Build `dist/` from `source/` |
| `validate_json.py` | Schema & structure validation on `dist/` |
| `schema.py` | Shared constants: `CATEGORY_ORDER`, enums, key orders (imported by other scripts) |

### Quality Audits

| Script | Purpose |
|--------|---------|
| `audit_quality.py` | Run all audits with pass/fail summary (`--full` for verbose) |
| `audit_metadata_completeness.py` | Field-by-field metadata checks (C1–C15, X1–X2) |
| `audit_scientific_names.py` | Check `commonExamples` for accepted names (POWO/Kew) |
| `audit_duplicates.py` | Duplicate typeNames, genus/species overlap, similar names |
| `audit_generic_descriptions.py` | Flag placeholder or generic descriptions |
| `audit_translation_sync.py` | Verify EN/ES/ZH-Hans/ZH-Hant ID coverage and translation completeness |
| `audit_target_language.py` | Detect mixed-language content in locale files |
| `audit_also_known_as.py` | Check aka rules; use `--fix` to apply corrections |
| `audit_toxicity_care_tips.py` | Toxicity metadata vs. care tips alignment |
| `audit_toxicity_unknown.py` | List plants with unknown toxicity (informational; `--category` to filter) |

### Data Improvement

| Script | Purpose |
|--------|---------|
| `improve_plant_data.py` | Infer missing soilPh, drainage, lifespan (`--dry-run` first) |
| `ensure_complementary_aka.py` | Add complementary aka (nickname↔formal) per locale (`--dry-run` first) |
| `add_common_alias_to_description.py` | Add formal names from `commonExamples` to aka (`--dry-run` first) |
| `translate_typenames.py` | Translate typeNames EN→ZH (`--lang zh-Hans`/`--lang zh-Hant`) or EN→ES (`--lang es`) |
| `convert_zh_hans_to_hant.py` | Generate ZH-Hant source by converting ZH-Hans (Simplified→Traditional Chinese) |
| `optimize_duplicate_typenames.py` | Differentiate duplicate typeNames per locale (`--dry-run` then `--fix`) |
| `extract_by_category.py` | Extract plants by category for focused audit sessions |
| `reorganize_plants.py` | Apply bulk removals and category changes (edit lists in file first) |

---

## Data Conventions

### Light Preference

| Rule | Example |
|------|---------|
| Variegated/colored plants need more light than all-green counterparts | Red Valentine Aglaonema → `brightIndirect` |
| Snake plants prefer bright indirect, only tolerate low | All Dracaena trifasciata/angolensis → `brightIndirect` |
| Plants that drop leaves in low light → not `lowIndirect` | Weeping Fig, False Aralia → `brightIndirect` |
| Desert cacti need strong direct sun | Mammillaria, Echinopsis, Opuntia → `strongDirect` |
| Forest/jungle cacti prefer bright indirect | Christmas Cactus, Rhipsalis → `brightIndirect` |
| Sun-loving flowering plants need direct for blooming | Tropical Hibiscus, Mandevilla → `strongDirect` |
| Carnivorous bog plants need strong direct | Venus Flytrap, Sarracenia → `strongDirect` |
| Translucent/windowed succulents burn in strong direct | Haworthia Cooperi → `brightIndirect` |
| Outdoor plants use outdoor values | `outdoorFullSun`, `outdoorPartialSun`, `outdoorShade` |

### Watering Intervals

| Plant Type | Spring | Summer | Fall | Winter | Notes |
|------------|--------|--------|------|--------|-------|
| Desert cacti (large) | 21 | 21 | 30 | 45 | Barrel, Prickly Pear, Star |
| Desert cacti (small) | 14 | 14 | 21 | 30 | Mammillaria, Echinopsis |
| Forest/jungle cacti | 7 | 7 | 10 | 14 | Christmas, Rhipsalis |
| Summer-dormant succulents | Longer in summer | | | | Aeonium, Lithops |
| Mediterranean herbs | 7 | 10 | 14 | null | Drought-tolerant |
| Sprouts & microgreens | 1–3 | 1–3 | 1–3 | 1–3 | Very frequent |
| Aquatic plants | null | null | null | null | No intervals needed |

### Toxicity

**Consistency rule:** All plants in the same genus sharing the same toxic compound must have the same `plantToxicity` value.

| Family / Compound | Level | Examples |
|-------------------|-------|---------|
| Insoluble calcium oxalate aroids | `mildlyToxic` | Pothos, Monstera, Philodendron, Syngonium |
| Begonia (soluble calcium oxalates) | `toxic` | Tubers most toxic |
| Peace lilies (Spathiphyllum) | `toxic` | More severe irritation |
| Dracaena / Snake plants | `toxic` | ASPCA-listed |
| Ficus (latex) | `toxic` | Rubber Plant, Fiddle-Leaf Fig |
| Kalanchoe (cardiac glycosides) | `toxic` | All Kalanchoe species |
| Peperomia, Hoya, Calathea, Spider Plant, Palms, Ferns | `nonToxic` | ASPCA non-toxic |
| Edible plants with toxic parts | `toxic` | Avocado (persin), Elderberry (raw) |

### Drainage

| Plant Type | Drainage | Notes |
|------------|----------|-------|
| Succulents & desert cacti | `excellentDrainage` / `wellDraining` | Never `moistureRetentive` |
| Bog carnivorous | `moistureRetentive` | Sit in water trays; `bottomWatering` |
| Epiphytic carnivorous (Nepenthes) | `excellentDrainage` | Airy mix, not standing water; `topWatering` |
| Aquatic plants | `waterloggingTolerant` | null `wateringMethod` |
| Alpine plants | `excellentDrainage` / `wellDraining` | Mountain drainage |

### Lifespan

`plantLifeSpan` is `[min_years, max_years]`. Use concrete integers when possible; `null` only when truly unknown.

| Plant Type | Range | Notes |
|------------|-------|-------|
| Trees | [20, 100] to [100, 500] | Species-specific |
| Shrubs | [5, 10] to [30, 100] | Long-lived shrubs can exceed 100 |
| Perennial houseplants | [3, 10] to [10, 50] | Cacti and jade longest |
| Annuals | [1, 1] | Single growing season |
| Sprouts & microgreens | [1, 1] | Very short lifecycle |

### Descriptions

| Rule | Details |
|------|---------|
| Must end with a period (`.`) | All descriptions, all locales |
| "Also known as:" capitalized, at start | `Also known as: X. Actual description.` |
| No repeated/corrupted text | Check for `word. word. word.` patterns |
| Each plant must have a unique description | No placeholders or duplicates |
| Category entries get genus/family overviews | Specific entries get species-level detail |

### Language Rules

Each language file must contain only its target language. Exceptions: scientific names, Latin, cultivar names, proper nouns.

**Also known as (aka):** Optional. Show complementary common-name aliases — nickname typeName → formal in aka; formal typeName → nickname(s). No scientific names, no subtypes, no aka matching another plant's typeName, no duplicates within a locale.

---

## Categories

**30 categories** organized: Houseplants → Outdoor → Edibles → Farm/Sprouts → Bulbs → Specialty

| Group | Categories |
|-------|------------|
| **Houseplants** (11) | Low Maintenance, Aroids, Ferns, Palms, Succulents, Cacti, Flowering, Prayer Plants, Vines & Trailing, Ficus & Fig, Specialty |
| **Outdoor** (6) | Trees, Shrubs, Perennials, Annuals, Vines & Climbers, Groundcovers & Grasses |
| **Edibles** (3) | Leafy Greens, Fruiting Vegetables, Root & Bulb Vegetables |
| **Other Edibles** (5) | Fruits & Berries, Nuts & Nut Trees, Herbs, Farm & Field Crops, Sprouts & Microgreens |
| **Bulbs** (1) | Bulbs |
| **Specialty** (4) | Aquatic & Bog, Carnivorous, Epiphytes & Moss, Alpine |

Full category details with plant counts and audit focus: [docs/DATASET.md](docs/DATASET.md#3-category-structure)

---

## Schema Reference

### Required Fields (per plant)

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | Kebab-case identifier |
| `typeName` | string | Display name (per locale) |
| `description` | string | Plant description (ends with `.`, per locale) |
| `commonExamples` | string | Scientific names with aliases (per locale) |
| `careTips` | string | Care instructions (per locale) |
| `origin` | string | Geographic origin (per locale) |
| `category` | string | One of 30 categories |
| `springInterval` | int (1–90) or null | Days between watering |
| `summerInterval` | int (1–90) or null | |
| `fallInterval` | int (1–90) or null | |
| `winterInterval` | int (1–90) or null | |
| `lightPreference` | enum | See below |
| `humidityPreference` | enum | See below |
| `temperaturePreference` | [min, max] | °C, range: -10 to 45 |
| `plantToxicity` | enum | See below |
| `soilPhPreference` | enum | See below |
| `drainagePreference` | enum | See below |
| `wateringMethod` | enum or null | See below |
| `plantLifeSpan` | [min, max] | Years |
| `hardinessZones` | [min, max] | USDA zones 1–13 (100% coverage) |
| `growthRate` | enum | `slow`, `moderate`, `fast` |
| `propagationMethods` | array | See below |

### Enum Values

| Field | Values |
|-------|--------|
| `lightPreference` | `lowIndirect`, `mediumIndirect`, `brightIndirect`, `strongDirect`, `outdoorFullSun`, `outdoorPartialSun`, `outdoorShade` |
| `humidityPreference` | `low`, `medium`, `high`, `veryHigh` |
| `plantToxicity` | `nonToxic`, `mildlyToxic`, `toxic`, `unknown` |
| `soilPhPreference` | `acidic`, `neutral`, `alkaline`, `adaptable` |
| `drainagePreference` | `excellentDrainage`, `wellDraining`, `moistureRetentive`, `waterloggingTolerant` |
| `wateringMethod` | `topWatering`, `bottomWatering`, `immersion`, `misting`, `null` |
| `growthRate` | `slow`, `moderate`, `fast` |
| `propagationMethods` | `stemCuttings`, `leafCuttings`, `division`, `offsets`, `layering`, `airLayering`, `seeds`, `spores`, `tuberDivision`, `bulbDivision`, `grafting`, `runners`, `plantlets` |

Full schema documentation: [docs/DATASET.md](docs/DATASET.md#8-schema-reference)

---

## Custom Data Source

**Fork & customize:**

1. Fork this repo
2. Edit files in `source/`
3. Run `python3 scripts/merge_plant_data.py` to build `dist/`
4. Validate with `python3 scripts/validate_json.py`
5. Host the dist JSON files and use the URLs in Plantfolio's settings

**Raw JSON:** Output an array of plant objects matching the schema above. See [docs/DATASET.md](docs/DATASET.md) for full spec.

---

## Pre-built Data URLs

Use the default dataset without forking — copy these URLs into your app config.

**Folder URL:** `https://raw.githubusercontent.com/Luminoid/plantfolio-common-plants/main/dist/`

| Locale | File | URL |
|--------|------|-----|
| EN | `common_plants.json` | `https://raw.githubusercontent.com/Luminoid/plantfolio-common-plants/main/dist/common_plants.json` |
| ES | `common_plants_es.json` | `https://raw.githubusercontent.com/Luminoid/plantfolio-common-plants/main/dist/common_plants_es.json` |
| ZH-Hans | `common_plants_zh-Hans.json` | `https://raw.githubusercontent.com/Luminoid/plantfolio-common-plants/main/dist/common_plants_zh-Hans.json` |
| ZH-Hant | `common_plants_zh-Hant.json` | `https://raw.githubusercontent.com/Luminoid/plantfolio-common-plants/main/dist/common_plants_zh-Hant.json` |

---

## Documentation

| Document | Content |
|----------|---------|
| [docs/DATASET.md](docs/DATASET.md) | Full schema, categories, enums, nomenclature, "also known as" rules |
| [docs/AUDIT.md](docs/AUDIT.md) | Audit checklists, toxicity review, naming overlap |
| [docs/RELEASE.md](docs/RELEASE.md) | Release checklist |
| [CHANGELOG.md](CHANGELOG.md) | Version history (data changes only) |

---

## Related projects

- [Plantfolio](https://plantfolio.luminoid.dev): the plant care app this dataset ships in (iPhone, iPad, Mac)
- Everything else at [luminoid.dev](https://luminoid.dev)

---

## License

[CC BY-NC-SA 4.0](LICENSE). Forks that keep the schema and host their own copy for Plantfolio are welcome; commercial redistribution of the compilation is not. Scientific names follow [Plants of the World Online](https://powo.science.kew.org) (Kew), toxicity is aligned with the [ASPCA plant lists](https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants), and hardiness zones use the USDA scale; those sources are cited, not reproduced. To cite the dataset, use the "Cite this repository" button (data in [CITATION.cff](CITATION.cff)).

---

**AI guides:** [.claude/CLAUDE.md](.claude/CLAUDE.md) | [.cursor/rules/](.cursor/rules/)
