# Changelog

Plant list changes only (data changes to plants, metadata, translations). Not for scripts, docs, or tooling.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [1.11.0] - 2026-12-19

### Added

- Common and regional Chinese search terms include 虎皮兰, 马铃薯, 荷花, 牛油果, 非洲堇 and 西红柿. Traditional Chinese entries include regional names such as 九重葛 and 波羅蜜.

### Changed

- Cape primrose is listed as 堇兰 / 堇蘭 and Lewisia as 露薇花. Searches for 海角樱草 / 海角櫻草 and 琉维草 / 琉維草 still find those plants.
- Chinese names distinguish individual plants from broader groups, including 棕榈 and 棕榈类, and separate annual 飞燕草 from perennial 翠雀类. Species and cultivar names appear with their examples.
- Display names changed for 80 Simplified Chinese entries, 82 Traditional Chinese entries and two Spanish entries. All 980 plant IDs, 30 categories and care metadata remain unchanged.

### Fixed

- Corrected names including 兜兰, 铁筷子 and 香荚兰, removed conflicting aliases and repeated examples, and repaired damaged Chinese descriptions and care instructions.
- Aligned examples for mizuna, miniature callas and false indigo across languages. Corrected the origin of *Begonia ferox* and distinguished the Song of India cultivar from Song of Jamaica.

## [1.10.0] - 2026-10-25

### Added

- **37 new plants** (943 → 980): Poinsettia, Cymbidium, Baby's Tears, Purple Passion Plant, Swedish Ivy, Hawthorn, Horse Chestnut, Black Locust, Camphor Tree, Plum Blossom (Prunus mume), Royal Poinciana, Silk Tree, Mock Orange, Flowering Quince, Heather, Mahonia, Wintersweet, Alstroemeria, Madagascar Periwinkle, Ageratum, Gazania, African Daisy, Nicotiana, Strawflower, Black-eyed Susan Vine, Hyacinth Bean, Bluebell, Garland Chrysanthemum, Bottle Gourd, Yam, Calamondin, Makrut Lime, Feijoa, Cherimoya, Curry Leaf, Lemon Verbena, Pandan.
- **Red-twig dogwood** (Cornus sericea) added to the Dogwood examples; **'Globemaster'** to Allium; **Grecian windflower** (Anemone blanda) and **Crown imperial** (Fritillaria imperialis) to their genera; **Roman chamomile** to Chamomile.

### Changed

- **Hardiness zones are now real ranges for every plant.** Houseplants carry the USDA range where they survive outdoors year-round (tropical aroids [10, 12], etc.) instead of the [13, 13] placeholder; true annuals use [2, 11]; sprouts, aquarium plants, indoor aquatics, mosses, and lichen (grown indoors anywhere) use [1, 13]; bulbs and many outdoor plants corrected to their published ranges. 547 plants changed.
- **Scientific names updated to POWO/WCVP accepted names** (synonym kept in parentheses): Heptapleurum arboricola and H. actinophyllum (Schefflera), Yucca gigantea, Dracaena reflexa var. angustifolia (D. marginata), Rhipsalidopsis gaertneri (Easter cactus), Kroenleinia grusonii (Golden barrel), Streptocarpus ionanthus (African violet), Stromanthe thalia, Goeppertia insignis, Haworthiopsis fasciata/attenuata/limifolia, Curio herreanus, Cleome houtteana, Chaenostoma cordatum (Bacopa), Delphinium ajacis/consolida (Larkspur), Eriocapitella hupehensis and E. × hybrida (Japanese anemone), Silene coronaria, Cyperus alternifolius subsp. flabelliformis, Pontederia crassipes (Water hyacinth), Scilla forbesii (Chionodoxa), Selenicereus undatus/costaricensis (Dragon fruit), Prunus amygdalus (Almond), Phedimus spurius/kamtschaticus (groundcover sedums), Aquarius grisebachii (Amazon sword), Aegagropila brownii (Marimo), Agave amica (Tuberose), Dracaena fragrans 'Limelight' / 'Warneckei' (Deremensis Group), Brassica rapa var. nipposinica (Mizuna). Trade names clarified: Monstera 'Esqueleto' and 'Peru', Pilea 'Glauca' (P. libanensis), Money tree often Pachira glabra; × hybrid signs normalized.
- **Toxicity re-verified against ASPCA (66 changes):** tomato, potato, eggplant, tomatillo, ground cherry, pome and stone fruits, fig, chamomile, catnip, mint, oregano, marjoram, lemongrass, sorrel, hemp, crocus, marigolds, geraniums, daisies, dianthus, portulaca, purslane, verbena, corpse flower, citrus and fruit-tree categories → mildlyToxic; alliums (chives, Chinese chives, leek, scallion, onion/leek sprouts) and grapes → toxic; Ruby rubber plant and begonias → toxic; Philodendron, Monstera, Rhaphidophora cultivars, mandevilla, bird of paradise, cherry blossom, pachysandra → mildlyToxic (calcium oxalate, not systemic); fatsia, sweet potato vine, hoya bella, penstemon, phlox, salvia → nonToxic. Care tips in EN/ES/ZH-Hans/ZH-Hant updated to match.
- **Category moves:** Ficus benjamina and F. elastica 'Tineke' → Ficus & Fig; deer fern and Japanese painted fern → Outdoor Perennials; windmill palm → Outdoor Trees; bamboo → Groundcovers & Grasses; rosemary → Herbs; Paphiopedilum and Neoregelia → Houseplants Flowering.
- **Rewritten entries:** Evergreen Trees now covers broadleaf evergreens (magnolia, live oak, holly) rather than repeating conifers; Willow is genus-level; Salvia absorbs ornamental sage; Beans broadened to Phaseolus spp.; Lichen description no longer calls oakmoss an alias.
- **ZH-Hant now converts the Chinese common names inside `commonExamples`** (previously left in Simplified) and applies Taiwan usage for 奇異果, 鳳梨, 馬鈴薯, 高麗菜, 青花菜, 澳洲, 印尼.
- **Metadata corrections:** humidity (17), light (11), watering method (7: Nepenthes and vanilla topWatering; calathea cultivars, peperomia 'Rosso', string of rubies topWatering), soil pH (9), growth rate (18), propagation methods (56), temperatures (28: hardy bulbs and alpines no longer [10, 28]), watering intervals (giant water lily and bog plants null; bulbs dormant seasons).

### Removed

- **9 duplicate, merged, or uncultivable entries:** Florist's Cyclamen (= Cyclamen), Oxalis Bulb (= Oxalis), Coneflower (= Echinacea), Ornamental Allium (= Allium), Ornamental Sage (= Salvia), Red Clover (= Clover, Red), Musk Melon (= Cantaloupe), Soybean (= Soybean field crop / Edamame), Rafflesia (a parasitic plant that cannot be cultivated).

### Fixed

- **`origin` corrected for roughly 350 plants** in all locales (e.g. aquarium plants were "Wetlands worldwide", orchids "China", carnivorous plants "China", sprouts "Africa", many crops and bulbs wrong or missing).
- **Garbled or wrong-plant care-tip endings rewritten (EN):** 44 truncated endings, potato-harvest text on tomatoes, air-plant pruning on mosses, orchids, and lichen, grass pruning on ajuga and lamb's ear, "pinch flower buds" on ginseng, ashwagandha, chamomile, and wasabi, hop and bulb endings, Chinese full-width punctuation inside English.
- **ZH-Hans garble repaired:** 攽缘→攀缘, 蛔苋→蔓绿绒, 绞杀榨→绞杀榕, 蚠虫→蚜虫, 块茉→块茎, 抽藹→抽薹, 菠蕭蜜→菠萝蜜, 蝠蝠→蝙蝠, 豆莔→豆荚, 茸香→茴香 and 20 more; dendrobium, oncidium, vanda, vanilla, lichen, Neoregelia, Nepenthes, Sarracenia, saxifrage, and alpine pink fields retranslated from English; stray Traditional characters normalized.
- **Contradictions between metadata and care tips resolved** (humidity, light, watering method, pH) and the toxicity sentence now matches `plantToxicity` for every plant in every locale.
- **Also-known-as cleanup:** no scientific names or synonyms as aliases (Hippeastrum, Eustoma, Panicum, Oakmoss, etc.); aliases that repeat the typeName removed (ES Corazón sangrante, ZH 梅).
- **Alocasia Polly** and **Yellow Watermelon** keep their own entries as popular cultivars: zones, intervals, category, and cultivar examples aligned with their parent entries, and the wrong-plant pruning text on Yellow Watermelon (ES/ZH) replaced.
- **Satin Pothos** (Scindapsus pictus) keeps its own entry beside the Scindapsus genus entry; renamed from Silver Satin Pothos, zones and toxicity aligned with the other trailing aroids.
- **Chinese name collisions:** Agastache is now 藿香 (藿香蓟 is Ageratum) and Vinca minor is 蔓长春花 (长春花 is Catharanthus).

## [1.9.0] - 2026-04-09

### Added

- **80 new plants** (872 → 952): Expanded coverage across all categories including Nuts & Nut Trees (new category, 8 plants), additional outdoor perennials, farm crops, fruits, herbs, and bulbs.
- **New category: Nuts & Nut Trees** (8 plants) — split from Fruits & Berries; covers almond, walnut, pecan, hazelnut, chestnut, pistachio, macadamia, and cashew.
- **New locale: Traditional Chinese (zh-Hant)** — full translation parity (typeName, description, commonExamples, careTips, origin) for all 952 plants. Source `common_plants_language_zh-Hant.json`; dist `common_plants_zh-Hant.json`.
- **New language field: `origin`** — geographic origin per locale (e.g., "Southeast Asia", "Central America"); included in all four language files.
- **2 new metadata fields** (100% coverage on all 952 plants):
  - `growthRate` — slow, moderate, or fast
  - `propagationMethods` — array of methods (stemCuttings, leafCuttings, division, offsets, layering, airLayering, seeds, spores, tuberDivision, bulbDivision, grafting, runners, plantlets)
- **`hardinessZones` coverage expanded** from 43% to 100% — every plant now has USDA zones [min, max].
- **Enriched care tips (EN/ES/ZH-Hans/ZH-Hant):** pruning guidance added to 628 plants.

### Fixed

- **Hardiness zones validation** expanded from 1–11 to 1–13 (valid USDA range).
- **Toxicity unknowns:** Resolved all specific-species unknown classifications. The remaining 22 entries are intentionally `unknown` — they are generic category placeholders (e.g., `bonsai`, `succulents`, `herbaceous-perennials`) covering many species with mixed toxicity.
- **Care tips text quality:** 450 plants had machine-translated pruning text cleaned to natural English.

## [1.8.2] - 2026-04-03

### Fixed

- **Toxicity metadata (3 corrections):** verbena, papaya, fennel-herb changed from `nonToxic` to `mildlyToxic` (ASPCA-verified).
- **False toxicity removed from care tips (3 plants):** ixora, freesia, campanula-alpine had incorrect toxicity warnings removed (ASPCA non-toxic list).
- **Toxicity warnings added to care tips (84 plants, EN/ES/ZH):** 62 toxic + 22 mildlyToxic plants now mention toxicity in care tips per AUDIT.md phrasing conventions.

## [1.8.1] - 2026-02-27

### Added

- **32 new plants** (840 → 872 after merges/removals): Philodendron White Princess, Philodendron Burle Marx, Alocasia Amazonica, Ficus Altissima, Scindapsus Pictus (Silver Satin Pothos), Shangri La Pothos, Calathea Vittata, Calathea Roseopicta, Peperomia Rosso, Hoya Bella, Agave, String of Needles, Dragon Blood Tree (Dracaena cinnabari), Welwitschia, Kapok Tree, Wollemi Pine, Moringa, Neem Tree, Serrano Pepper, Leek, Rhubarb, Edamame, Wasabi, White Clover, Knock Out Rose, Limelight Hydrangea, Sweet Pea, Carnation, Rex Begonia, Chinese Elm, Japanese Wisteria, Bird's Nest Anthurium. Full metadata + EN/ES/ZH translations for all.

### Removed

- **28 niche/low-popularity plants:** Sprouts/Microgreens (9): parsnip-microgreens, sorrel-microgreens, celery-microgreens, kohlrabi-microgreens, chard-microgreens, fennel-microgreens, spinach-microgreens, chickpea-sprouts, cabbage-microgreens. Farm (5): jute, castor-bean, bahia-grass, timothy-grass, fescue-tall. Alpine (4): alpine-catchfly, draba, rock-jasmine, alpine-poppy. Houseplants (5): pellionia, begonia-amphioxus, dracaena-goldieana, ficus-shivereana, pilea-depressa. Other (5): floating-heart, cephalotus, loganberry, boysenberry, crenshaw-melon.

### Changed

- **Category renamed:** "Houseplants - Ficus & Rubber Trees" → "Houseplants - Ficus & Fig" (all files + schema.py).
- **Merged 4 duplicate entries:** begonia-maculata-wightii → begonia-maculata (Wightii noted as common cultivar); sempervivum-alpine → sempervivum (alpine context added); dracaena-deremensis → dracaena-fragrans (Janet Craig cultivar referenced); microgreen-mix → sprouts-microgreens (mix concept folded in).

### Fixed

- **Watering intervals (4 plants):** Lithops fall 30→14d (active growth period), winter 90→None (leaf absorption). Split Rock fall 30→14d, winter 60→None. Aeonium spring 14→10d, winter 21→10d (winter grower needs more frequent watering). Prickly Pear Fruit rebalanced for summer fruiting (spring 14→10, summer 10→7, fall 7→10).
- **Taxonomy updates:** Dracaena warneckii commonExamples → "D. fragrans (Deremensis Group) 'Warneckei'". Calathea white-star → "Goeppertia majestica 'Whitestar'". Calathea white-fusion → "Goeppertia lietzei 'White Fusion'". Corpse flower clarified as distinct from Rafflesia.

## [1.8.0] - 2026-02-17

### Added

- **106 new plants** (810 → 872 after merges): Joshua Tree, Giant Sequoia, Coast Redwood, Bristlecone Pine, Baobab, Banyan, Ginkgo, Plumeria, Bougainvillea, Wisteria, Hellebore, Star Jasmine, Witch Hazel, Mountain Laurel, Medinilla, Ficus Audrey, Calathea Musaica, Philodendron Florida Ghost, Cacao, Arabica Coffee, Hemp, Jackfruit, Durian, Rambutan, Giant Water Lily, Cephalotus, Paphiopedilum, Red Prayer Plant, Pin-stripe Calathea, Graptoveria, ZZ Plant Zenzi, Begonia Amphioxus, Silver Leaf Philodendron, Silver Dragon Alocasia, Hoya Krimson Queen, Ruby Rubber Plant, Ficus Shivereana, Sweet William, Hollyhock, Dusty Miller, Statice, Ornamental Sage, Lisianthus, Garden Ranunculus, Eucalyptus, Italian Cypress, Hardy Hibiscus, Shallot, Garlic, Microgreen Mix, Globe Amaranth, Gaura, Sneezeweed, Agastache, Ornamental Kale, Scabiosa, Stock, Saguaro, Red Mangrove, Corpse Flower, Monstera Esqueleto, Hoya Cumingiana, Rafflesia, Dracaena Goldieana, Hoya Callistophylla, and more. Full metadata + EN/ES/ZH translations for all.
- **New category: Houseplants - Ficus & Rubber Trees** (7 plants split from Specialty).
- **2 split entries:** Mexican Hat (Ratibida columnifera) and Deer Fern (Blechnum spicant) — separated from entries that conflated two different genera.

### Fixed

- **Toxicity (34 corrections):** 7 plants corrected to nonToxic (portulacaria-afra, string-of-hearts, phoenix-roebelenii, hibiscus-tropical, pteris, pteris-cretica, gaillardia). 7 corrected to mildlyToxic (scindapsus ×3, tradescantia ×4) for calcium-oxalate aroid consistency. 17 critical safety fixes — daylilies, hostas, irises, hyacinth, tulips, allium ×2, cassava, senecio → toxic; chrysanthemums, gladiolus, gardenia, coleus, lavender, dianthus ×2, pine, crabapple, dahlia, epazote, mango → mildlyToxic; campanula-alpine, freesia, ixora, serviceberry, fennel-herb → nonToxic; chionodoxa → unknown.
- **Scientific names:** 11 corrections — Monstera sp. 'Peru', Salvia yangii (was "may be reclassified"), Brassica rapa var. nipposinica (mizuna), Lilium Asiatic/Oriental hybrid divisions, Zantedeschia rehmannii, boysenberry binomial, Goeppertia references added to calathea-zebrina and calathea-white-star, Dracaena reflexa 'Song of India' cultivar name, gasteria family description.
- **Care tips:** Removed incorrect "prairie native" label from 6 European wildflowers (field-scabious, meadow-cranesbill, oxeye-daisy, great-mullein, red-clover, vipers-bugloss). Corrected "drought tolerant" to "prefers moist soil" for 4 moisture-loving species (joe-pye-weed, ironweed, swamp-milkweed, new-england-aster). Added missing toxicity warning to foxglove, mildew guidance to phlox, ant note to peony, pruning groups to clematis, frost-tender note to lantana. Fixed lithops growth period description.
- **Metadata (31 fixes):** crassula-ovata-minor watering 7→14 days; english-ivy temperature [16,21]→[10,27]; cast-iron-plant temperature [18,24]→[7,27]; bird-of-paradise humidity high→medium. Corrected watering intervals (celery, wasabi, chili-pepper, sweet-potato ×2, cassava, watercress, lotus, rice), light preferences (cast-iron-plant, moss, reindeer-moss, mushrooms ×2, oyster-mushroom), humidity (maidenhair-ferns, staghorn-fern, calathea ×6), drainage (sundew, butterwort), soil pH and other field corrections.
- **TypeNames:** Fixed echinopsis "Sea Urchin Cactus"→"Easter Lily Cactus"; blechnum "Deer Fern"→"Dwarf Tree Fern"; removed invalid "Also known as" from category entries (warm-season-annuals, root-vegetables, flowering-shrubs); fixed beet-greens, dandelion-greens, currant, catnip, sweet-potato-vine naming issues.
- **Category misplacements:** Moved alocasia-dragon-scale to Aroids, syngonium-white to Low Maintenance, bamboo-palm to Palms.
- **Light preferences:** Removed deprecated `gentleDirect` and `deepShade` values; normalized to standard enums.

### Changed

- **Merged 47 entries** into their more common names: burros-tail ← sedum-morganianum, string-of-dolphins ← senecio-peregrinus, maranta-prayer-plant ← maranta-leuconeura, gloxinia ← sinningia, joe-pye-weed ← sweet-joe-pye, string-of-turtles ← peperomia-prostrata, switchgrass-prairie ← panicum, luffa ← loofah, parlor-palm ← neanthe-bella-palm, philodendron-heartleaf ← philodendron-scandens + philodendron-hederaceum-scandal, vanilla-crop ← vanilla-orchid, lotus-root ← lotus, bromeliad-tillandsia ← tillandsia, giant-allium ← ornamental-allium, lily-oriental ← lily-casa-blanca, pitcher-plant ← mexican-pitcher, snow-pea ← snow-pea-sprouts, hoyas ← hoya-obovata-splash, soybeans ← edamame, staghorn-fern ← platycerium-bifurcatum, echinacea ← purple-coneflower + pale-purple-coneflower, gaillardia ← blanket-flower, goldenrod ← showy-goldenrod, ctenanthe ← ctenanthe-burle-marx + ctenanthe-golden-mosaic, stromanthe-triostar ← stromanthe-magic-star + stromanthe-trio-star, scindapsus ← scindapsus-exotica + scindapsus-treubii, philodendron-white-knight ← philodendron-white-wizard, syngonium-pink ← syngonium-pink-splash, kalanchoe ← kalanchoe-blossfeldiana, sedums ← sedum-autumn-joy + stonecrop, eggplant ← chinese-eggplant, zinnias ← zinnia-elegans, dracaena-fragrans ← dracaena-compacta, pteris ← pteris-cretica, rhipsalis ← rhipsalis-baccifera + 6 cultivar merges (gymnocalycium-hibotan, echeveria-lola, sedum-rubrotinctum, haworthia-fasciata, opuntia-santa-rita, tradescantia-nanouk). Alternate names preserved as "Also known as" in descriptions.
- **34 boilerplate careTips replaced** with plant-specific content (EN/ES/ZH): 18 fruit entries (banana, boysenberry, coconut, currant, dates, gooseberry, guava, kiwi, mango, mulberry, olive, papaya, passion-fruit, pawpaw, pineapple, prickly-pear-fruit, quince, watermelon-yellow) + 15 herb entries (borage, catnip, chamomile, chervil, epazote, holy-basil, lemon-balm, lovage, marjoram, savory, shiso, sorrel, stevia, tarragon, vietnamese-coriander) + coleus.
- **EN content quality:** 71 entries optimized — 4 short descriptions enriched; 20 prairie wildflowers, 3 European wildflowers, 3 perennials, and 41 sprout/microgreen entries given species-specific care tips (zero identical care tips remaining).
- **ZH-Hans translation quality:** 135 entries optimized — replaced generic placeholder descriptions and care tips with expert Chinese translations for farm crops, sprouts/microgreens, prairie perennials, and grasses.
- **ES translation quality:** 112 entries optimized — replaced generic placeholder descriptions and care tips with expert Spanish translations for sprouts/microgreens, prairie perennials, leafy greens, and mixed perennials.
- **3 existing entries enhanced** with richer content (impatiens, yarrow, celosia).
- **Renamed 6 IDs:** common-viper → vipers-bugloss, alocasia-mahorani → alocasia-maharani (spelling fix), purple-cone-prairie → prairie-coneflower, chinese-evergreen-maria → aglaonema-maria, chinese-evergreen-silver → aglaonema-silver-bay (Aglaonema naming standardized), bamboo-palm-aquatic → umbrella-palm.
- **Differentiated 5 duplicate typeNames** across locales: coffee-arabica → "Arabica Coffee", lavender-herb → "Culinary Lavender", fennel-herb → "Herb Fennel", vanilla-crop → "Vanilla (Crop)", anthurium-flamingo ZH → "火烈鸟花".
- **Category restructure:** Split "Houseplants - Specialty" → new "Houseplants - Ficus & Rubber Trees" (7 plants). 29 categories total.

## [1.7.3] - 2026-02-09

### Fixed

- **plantLifeSpan:** Enforce min ≤ max in schema validation; corrected 29 Farm & Field Crops from `[2, 1]` to `[1, 2]` years.

## [1.7.2] - 2026-02-09

### Changed

- **Metadata:** Dist output now includes `_metadata` (version, totalPlants, sorting) in merged JSON for custom URL consumers.

## [1.7.1] - 2026-02-09

### Changed

- **_metadata.plantCount:** Added `plantCount: 810` to metadata.

## [1.7.0] - 2026-02-09

### Changed

- **plantLifeSpan:** Replaced 602 open-ended `[xx, null]` lifespans with concrete `[min, max]` ranges; all 810 plants now have both values (species-level inference across 28 categories).
- **Watering:** Desert cacti (5 species) corrected to less frequent intervals (14/14/21/30).
- **Tree lifespans:** 9 trees corrected from [3, null] to accurate min/max values.
- **Toxicity:** Standardized aroids (Pothos, Monstera, Philodendron) → mildlyToxic; Begonia and Spathiphyllum Domino → toxic.
- **Drainage:** 7 carnivorous/bog species corrected from excellentDrainage → moistureRetentive.
- **Light:** 21 corrections (snake plants, variegated houseplants → brightIndirect; desert cacti → strongDirect; Haworthia Cooperi → brightIndirect).
- **Also known as:** Removed 28 conflicting aka entries; resolved all duplicate/conflicting akas across EN/ES/ZH (10 EN, 14 ES, 34 ZH).
- **Descriptions:** Fixed corrupted repeated text (20 EN + 19 ES); replaced 12 EN + 9 ZH placeholder perennials text with unique descriptions; added trailing periods and fixed formatting (EN/ES/ZH).
- **ES typeNames:** Differentiated 2 duplicates (clover-red, mung-bean-field).

## [1.6.0] - 2025-02-08

### Changed

- **Descriptions:** Removed redundant "also known as" blocks (sedum-morganianum, cyclamen-bulb, neanthe-bella-palm, floating-heart).
- **Descriptions:** Removed scientific synonyms from AKA blocks (string-of-pearls, peperomia-watermelon, string-of-bananas, string-of-dolphins, easter-cactus, calathea-rattlesnake); AKA must use common names only.
- **Descriptions (ZH/ES):** Replaced English in AKA with target-language equivalents (serviceberry→唐棣, Pinks→石竹, Johnny-jump-up→三色堇, greens→叶菜, Wax gourd→冬瓜, currant→红醋栗/黑醋栗, Snake's head→棋盘花, VFT→捕蝇草; Golden hahnii→Hahnii dorado, moonshine→luz de luna, Flapjack→Planta tortita, Mini jade→Jade miniatura).
- **commonExamples (ZH):** Replaced "同义名" with "syn."; translated English common names to Chinese.
- **commonExamples (ES):** Translated English aliases (Golden hahnii, moonshine, Mini jade, Flapjack).
- **careTips:** Added toxicity mention to aglaonema, dracaena-fragrans, snake-plants, zz-plant (EN/ES/ZH) for metadata alignment.

## [1.5.0] - 2025-02-08

### Changed

- **Descriptions:** Expanded "also known as" blocks in descriptions across EN/ES/ZH.
- **commonExamples:** Per-locale translation of aliases (EN/ES/ZH). Scientific names retained; parenthetical aliases localized.
- **typeNames:** Differentiated duplicate typeNames across EN/ES/ZH (56 entries) for clarity.

## [1.4.0] - 2025-02-07

### Changed

- **Toxicity audit:** 160+ plants updated per ASPCA—houseplants, outdoor perennials, trees & shrubs, bulbs, aquatic, alpine, carnivorous, epiphytes. Generic categories kept unknown. EN/ES/ZH careTips updated for toxic/mildly toxic plants.
- **Category audits:** Metadata corrections across houseplant categories—temperature, humidity, drainage, wateringMethod. Descriptions clarified for naming overlaps.
- **Translations:** TypeName and careTips fixes (EN/ES/ZH).

## [1.3.0] - 2025-02-07

### Changed

- **Light preference:** Outdoor plants → outdoorFullSun/outdoorPartialSun; indoor houseplants → brightIndirect.
- **Drainage:** Rot-prone species → excellentDrainage.
- **Toxicity:** 14 plants unknown→known; 37 houseplant corrections (toxicity, humidity).

## [1.2.0] - 2025-02-07

### Added

- **800 plants** across 28 categories (EN, ZH, ES). Care metadata, dormancy notes, scientific name corrections.

### Changed

- **plantToxicity:** Migrated to expert terminology (nonToxic, mildlyToxic, toxic). Senecio→Curio per Kew POWO.

## [1.1.0] - 2025-02-07

### Changed

- Plant list cleanup: redundant entries removed.

## [1.0.0] - 2025-02

### Added

- Initial dataset.
