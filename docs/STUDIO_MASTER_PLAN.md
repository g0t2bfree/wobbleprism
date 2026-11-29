# Wobbleprism — Studio master plan

**Status:** Founder-approved portfolio direction, 2026-11-29. Living document.  
**Scope:** Studio-wide strategy; individual game design documents govern their own approved mechanics.  
**Principle:** Shared technology, distinct games. Finish, test, publish, learn, repeat.

## 1. Studio mission

Build a legitimate independent game studio with a diverse catalog of original, enjoyable, polished games across major genres. Use AI as a development assistant, not as a substitute for game design, art direction, testing, or creative ownership. Do not flood stores with low-effort games, AI slop, substantially identical reskins, or unfinished projects.

Long-term ambition: two to four genuinely distinct games per major genre, with room for additional worthwhile titles. Build toward sustainable recurring studio revenue through a catalog, rather than relying on a single hit. Start with achievable mobile titles, while preserving ambitious premium PC projects. A small, excellent, finished game is more valuable than a spectacular unfinished one.

## 2. Existing projects and concepts

These are previously discussed projects, not claims of completion. Platform priorities are planning defaults, subject to each project's approved design.

| Project | Genre | Platform priority |
|---|---|---|
| Big Cookie Bakery (Grandma's Bakery: From Scratch to Riches) | Business tycoon | Mobile |
| Glowkeeper | Idle factory management | Mobile |
| Elf Gift Workshop | Automation tycoon | Mobile |
| My Chocolate Life | Time management | Mobile |
| The Willow House Mysteries | Hidden object | Mobile |
| Children's Mystery Series | Educational adventure | Mobile |
| Moonfall: Graveyard Defense | Tower defense | Mobile |
| Tapped Out | Merge/discovery | Mobile |
| Definitely a Bear | Comedy survival | Mobile/PC |
| WYLD BYTE | Action adventure | PC |
| RECLAIMED | City building/restoration | PC |
| AFTER THE WATER | Survival/rebuilding | PC |
| Project Autonomous People (PAP) | Life simulation | PC |
| Covenant | Fantasy RPG | PC |
| Resort Island Horror (working description) | Survival horror | PC |

## 3. Genre expansion catalog

Existing titles retain their original concepts. New names below are **working titles and candidates**, not confirmed trademarks, active projects, or release commitments. Verify title availability and define a distinctive gameplay hook before development.

| Genre | Candidate catalog |
|---|---|
| Tycoon/business management | Big Cookie Bakery; My Chocolate Life; Supermarket Simulator; Mythical Pet Boutique; Lemonade Empire |
| Idle/automation | Glowkeeper; Elf Gift Workshop; Tiny Toy Factory; Pocket Planet Industries |
| Puzzle/matching | Enchanted Garden Match; Button Box (sorting); Prism Blocks (block puzzle); Tapped Out (merge) |
| Hidden object/mystery | The Willow House Mysteries; The Forgotten Attic; Midnight Museum; Children's Mystery Series |
| Strategy/tower defense | Moonfall: Graveyard Defense; Backyard Battalion; Kingdom of the Tiny; Hive Defense |
| Virtual pets/collecting | Pocket Cryptids; Dragon Nursery; Little Paws Sanctuary; Aquatic Wonders |
| Life/farming simulation | Project Autonomous People; Struggle Bus Life; Farm Stand; Homestead Haven |
| Survival/exploration | AFTER THE WATER; Definitely a Bear; Lost in the Wild |
| City building/restoration | RECLAIMED; Pocket Township; Island Revival |
| Action/platformers | WYLD BYTE; Wobble Worlds; Critter Quest |
| RPG/narrative adventures | Covenant; The Wandering Herbalist; Tales of Hollowbrook |
| Horror/suspense | Resort Island Horror; The Last Guest; Something in the Woods |
| Racing/sports | Wobble Racers; Backyard Mini Golf; Critter Bowling |
| Card/board games | Botanical Solitaire; Domino Garden; Mahjong Manor |
| Word/trivia | Word Orchard; Brain Bites; Crossword Cottage |
| Educational/children's games | Little Scientists; Math Explorers; Junior Detectives; Reading Adventures |

Genre coverage is a long-term ambition, not a quota requiring simultaneous development. No new game should displace a near-finished title merely because a new idea is exciting.

## 4. Production priorities

Relative effort estimates, not promises of development time or profitability.

| Genre | Relative effort | Priority |
|---|---|---|
| Sorting puzzles | Low | Very high |
| Word games | Low | Very high |
| Hidden object | Low–medium | Very high |
| Idle tycoon | Medium | Very high |
| Matching games | Low–medium | Very high |
| Tower defense | Medium | High |
| Solitaire/board games | Low–medium | High |
| Virtual pets | Medium | High |
| Platformers | Medium | Medium |
| Farming simulation | Medium–high | Medium |
| Horror | High | Later |
| Open-world survival | Very high | Long-term |
| Deep life simulation | Very high | Long-term |

### Proposed first ten releases

| Order | Title | Genre |
|---|---|---|
| 1 | Big Cookie Bakery | Tycoon |
| 2 | Elf Gift Workshop | Automation |
| 3 | The Willow House Mysteries | Hidden object |
| 4 | Button Box | Sorting puzzle |
| 5 | Moonfall: Graveyard Defense | Strategy |
| 6 | Glowkeeper | Idle management |
| 7 | Botanical Solitaire | Card game |
| 8 | Tapped Out | Merge |
| 9 | Pocket Cryptids | Virtual pets |
| 10 | Word Orchard | Word puzzle |

This is a proposed sequencing baseline, not a deadline or a statement that these games are already playable. Adjust for verified readiness, seasonal opportunities, user feedback, and release requirements. Limit active work to one primary release and, if useful, one small secondary prototype. Preserve larger projects rather than canceling or repeatedly restarting them.

## 5. Shared studio technology

Use Godot, Unity, or Unreal Engine where appropriate to the individual project's approved engine and target hardware. Prefer Godot for lightweight mobile/2D work when suitable. Build small reusable modules as games need them; avoid delaying releases to create an oversized universal framework.

| Layer | Reusable components |
|---|---|
| Core | Save/load, settings, audio, input, accessibility, localization hooks |
| Gameplay | Progression, levels, upgrades, inventory, rewards, employee management where relevant |
| Presentation | UI controls, transitions, animation utilities, responsive layouts |
| Production | Test harnesses, build/export scripts, asset license register, store listing checklist |

Reuse proven systems, not entire games. Use existing commercially licensed assets (e.g., suitable Kenney or Quaternius packs) where allowed, with intentional art direction. Verify the license of each actual asset and dependency; do not assume a repository or asset is commercially reusable just because it is free or available on GitHub. Preserve required attribution and third-party notices. Use original gameplay, writing, level design, progression, and presentation. Do not copy protected branding or other games' expressive content.

## 6. Mandatory release quality gate

- [ ] Distinct gameplay hook and identity.
- [ ] Consistent, intentional artwork and readable interface.
- [ ] Responsive, intuitive controls.
- [ ] Enjoyable gameplay within the first minute.
- [ ] Meaningful progression and replayability appropriate to the genre.
- [ ] Working save/continue where applicable.
- [ ] No known game-breaking bugs.
- [ ] Tested on real target Android devices or PCs, as applicable.
- [ ] Commercial-use rights and attribution verified for assets, fonts, audio, libraries, and code.
- [ ] Transparent monetization without predatory mechanics; preserve title-specific monetization decisions.
- [ ] Professional store icon, screenshots, description and accurate content rating.
- [ ] Actual human playtesting and feedback addressed.

Do not publish substantially identical reskins or low-quality repetitive content. Each title must be worth playing on its own. Keep the public studio website focused on finished/released games; development candidates in this document are not store announcements.

## 7. Release and discovery workflow

1. Choose a title with a focused core loop and achievable scope.
2. Define its unique hook, player experience, minimum complete feature set, and target platform.
3. Implement a playable vertical slice; play it before expanding.
4. Finish gameplay, progression, feedback, polish, and required content.
5. Verify the release quality gate, licenses, performance, and device compatibility.
6. Prepare store assets, privacy disclosures, age ratings, and required testing. Check current store requirements for the actual account type; new personal Google Play developer accounts may require closed testing before production access.
7. Publish on the suitable platform (Google Play for Android, itch.io for suitable downloadable or browser titles, Steam for appropriate premium PC titles when feasible).
8. Measure installs, active players, retention, reviews, conversion, refunds and net revenue; prioritize updates and follow-on projects using real evidence.

Use free or already-owned software and assets wherever practical. Avoid new paid subscriptions, paid advertising, or premature platform expansion unless justified by demonstrated need and approved budget.

References (verify current rules before release):
- Google Play spam/repetitive content: https://support.google.com/googleplay/android-developer/answer/9899034
- Google Play testing requirements: https://support.google.com/googleplay/android-developer/answer/14151465
- itch.io publishing: https://itch.io/developers

## 8. Studio revenue milestones

Illustrative studio business objectives, not guaranteed income, a forecast, or a promise of passive revenue.

| Milestone | Monthly studio revenue target |
|---|---:|
| Validate sales | $100 |
| Establish consistency | $500 |
| Meaningful supplemental income | $1,500 |
| Sustainable portfolio goal | $3,000–$5,000 |

Track net revenue after platform fees, refunds, hosting and other expenses, and reserve for taxes as applicable. One-time game purchases require ongoing discovery and new customers; recurring models require actual ongoing value. Do not assume a large catalog alone creates income. Favor measured player satisfaction and sustainable development over quantity.

## 9. Decision rules for coding assistants

- Read the relevant game's repository and approved design documentation before changing anything.
- Preserve approved gameplay, visual identity, platform, engine, save compatibility and monetization unless explicitly authorized to change them.
- Do not introduce speculative features, rewrite existing working systems, or expand scope without a concrete reason and approval.
- Prefer small, testable changes; run relevant tests and report results and limitations.
- Maintain clear documentation and checkpoints.
- Treat this catalog as studio planning, not an instruction to generate dozens of games automatically.

**North star:** Small, excellent, finished games can help fund larger original games. Wobbleprism's reputation depends on quality, not release count.
