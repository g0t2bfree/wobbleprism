# LET ME SLEEP — APPROVED GAME DESIGN & CLAUDE CODE HANDOFF
Wobbleprism | 2026-12-23 | Android-first | Godot 4 / GDScript | LANDSCAPE (horizontal)
Status: OWNER APPROVED creative direction; implementation not yet verified.
Coordinator: Claude Duet ("Junior") -> Claude Code ("Daddy"). Work only if laptop connection actually exists.

## PRIORITY DESIGN CORRECTION
The latest owner direction OVERRIDES the earlier whole-house dollhouse proposal: ONE ROOM VISIBLE AT A TIME, simple fixed side-view 2.5D composition, compact low-asset cozy pastel environment, Snoozle prominent on screen. Landscape remains mandatory. The first scene is a living room with a couch. Offscreen doorbells, barking, crying etc. are conveyed by sound, animated sound lines and decision popups. Snoozle can waddle a few steps within the current room; change scenes only when a task needs another room. Optional zoom/pan can be explored later; DO NOT build a giant visible dollhouse or open world.

## CORE PITCH
Snoozle is an adorable exhausted creature who wants nothing more than to sleep. The player decides whether to wake him to fulfill responsibilities or tap SNOOZE ("Five more minutes..."). Life continues offscreen. Some delays are harmless; others have hidden, fair, learnable consequences. No visible countdown for porch piracy. The aim is uninterrupted sleep without letting life fall apart. Tone: hilarious, cozy, adorable, relatable.

## LOCKED CHARACTER
Name SNOOZLE. Approved reference image from owner's ChatGPT: tiny faceless smooth lavender-purple round humanoid, oversized muted teal pajamas with cream clouds/stars, matching floppy teal nightcap, cream bear slippers, fuzzy lavender blanket. No eyes, nose, mouth. Express emotion through movement, posture, blanket hiding, thumbs-down, exhausted waddles. Do not redesign or pretend a generated substitute is approved; request original image before final art. Placeholders allowed for prototype and must be labeled.

## CORE LOOP
Snoozle automatically attempts to sleep on couch/bed. An event interrupts (doorbell, bathroom, thirst, hunger, dogs, chores, later family). Show sound effect/visual alert + popup: e.g. "Package delivered! Get up and check the door / SNOOZE — Five more minutes." Get up: walk briefly, perform automatic timed task, cute smoke-cloud POOF, update needs, seek sleep again. Snooze: continue resting, hidden event state advances; package might be stolen by porch pirate. Snoozing can sometimes be the correct choice. No chore minigames, no joystick movement, no arbitrary player tapping to complete chores.
Provisional durations: door 3s; pet feeding 5s; diaper 7s; dishes 10s; shower 12s; cook 15s; laundry 20s; walk dog 30s; house cleaning 30s. Data-driven adjustable task definitions with energy cost, room, effects, conditions and consequences.

## NEEDS AND PERSONALITY
Meters: sleep, energy (separate from sleep), hunger, thirst, bladder, hygiene, mood, fun, relaxation; later household cleanliness/supplies and other members' needs. Caffeine may restore energy but not sleep deprivation. Exhaustion changes movement, mood and efficiency. Sleepy Shenanigans: blanket hiding, thumbs-down, falling asleep standing, sleeping on kitchen floor, grumpy gestures, avoiding chores, GO AWAY sign. Traits develop from decisions (heavy sleeper, grumpy morning, neat freak, professional napper, caffeine lover, etc.). Make reactions funny but not so frequent they remove control. NPC coworkers and partners eventually react and remember behavior.

## LIFE PROGRESSION
Stages/chapters: (1) Snoozle alone; (2) first puppy; (3) second pet; (4) partner moves in, choose which adult gets up; (5) choose one baby/twins/triplets; (6) growing children; (7) elderly relative/Grandma moves in. All have distinct needs; family choices flexible, not mandatory just to progress. Jobs, coworkers, relationships, and family are LATER milestones. Provisional 5 real minutes per in-game day, 3 days/stage, subject to playtesting.

## REPLAY HOOKS
Perfect Sleep Challenge: stage Sleep Report Card scores total/uninterrupted sleep, tasks done/missed, incidents, wellbeing, mood, caffeine, earnings. Replays permit better results and new outcomes. Dream World unlocked through uninterrupted sleep: floating clouds, marshmallows, cocoa oceans, collectible dream decor/cosmetics/achievements and occasional rare Prisms; interruptions end dreams. Rare escalating comedy chains and eventual optional player-shareable short replay clips. Dream World and recording are later milestones.

## ECONOMY & MONETIZATION
Coins: earned through tasks, stages, jobs; buy groceries, supplies, consumables. Prism Gems: Wobbleprism-branded premium currency for permanent upgrades, furniture, convenience and cosmetics. Premium packs and scarce achievements; selected upgrades can alternatively be earned via substantial optional rewarded-ad counts, with persistent verified progress. Shared BRAND, not an authorized cross-game shared wallet.
Provisional upgrades: DreamCloud Bed 150 Prisms / 15 rewarded ads (sleep faster); Wake-Up Wonder Coffee Maker 100 / 10 ads (energy recovery); Dust Bunny Destroyer robot vacuum 250 / 25 ads (cleaning); Automatic Pet Feeder 200 / 20 ads. All values provisional.
This title is an exception to studio no-forced-ads norm: interstitials at natural stage breaks only, frequency-capped, never mid-task/decision. Optional rewarded ads for energy, upgrades, boosts, and 3x stage reward; players ALWAYS can skip and claim normal earned reward. ONE paid Remove Forced Ads entitlement (price TBD; restore purchases); rewarded ads still optional. Temporary unlimited-energy boosts may waive task energy costs but never remove sleep, hunger, bladder or consequences. Mock ads/IAP until owner approves real integration; comply with Google Play and ad network rules; free gameplay remains viable.

## VISUAL / TECHNICAL
Landscape Android-first, Godot 4 GDScript, lightweight toy-like 3D/2.5D, pastel lavender/teal/mint/cream/peach, minimal furniture, soft lighting, readable touch UI, one-room camera, offscreen sound alerts. Modular state machine, TaskManager, NeedsManager, EventManager, StageManager, SaveManager, Economy/UpgradeManager, audio and UI. Offline core. Save persistent decisions, rewards and progress. No final family models without approval.

## BUILD NOW — FIRST PLAYABLE
First scene: living room, couch, Snoozle placeholder if reference unavailable, short walking, sleeping/waking, sleep and energy meters, offscreen doorbell alert, popup GET UP or SNOOZE, potential hidden porch theft, automatic poof action, return to couch, save/load, basic stage completion. Next add kitchen and dishes (10s), shower (12s) and additional events. Validate the whole loop BEFORE pets, full house, Dream World or real ad integration. The earlier multi-room-first vertical-slice requirement is superseded by this single-room-first prototype.

## JUNIOR -> DADDY EXECUTION RULES
1. Verify actual laptop access, Godot version, safe Wobbleprism directory and GitHub connection; report if unavailable.
2. GitHub: desired private repo g0t2bfree/Let-Me-Sleep; if missing and repo creation unavailable, ask owner; current approved design bridge lives in g0t2bfree/wobbleprism/docs/LET_ME_SLEEP_GAME_DESIGN.md. Do NOT confuse this design bridge with an actual game repo or working build.
3. Create a separate local project without overwriting unrelated games. NEVER delete/uninstall/move/overwrite Godot or its export templates. Never delete other projects.
4. Implement and test actual playable prototype, commit tested milestones if permitted; report exact files changed, tests and blockers, no invented progress.
5. Owner approval required before major changes to character, scope, monetization, publishing, purchases, significant installs, destructive actions or unrelated projects. Routine code decisions within approved prototype are authorized.

THE FEELING: Snoozle finally naps, doorbell rings, player hits SNOOZE, something hilarious may happen. Snoozle just wants some sleep!

## UPDATE 2026-12-23 — INTERRUPTIONS, PHONES, WORK ALARM, WINDOW WILDLIFE
OWNER-REQUESTED additions; treat as current design direction. Keep single-room landscape presentation. Events outside the room are conveyed through sound, UI and short animations, not costly new environments.

### OWNER-REQUESTED INTERRUPTION SOURCES
- WORK ALARM CLOCK: alarm announces upcoming work shift; player can get Snoozle up or hit snooze. Repeated delay risks lateness, missed shift, warnings and lost earnings. WHETHER JOB LOSS/FIRING IS POSSIBLE IS NOT YET DECIDED; ask owner, do not implement firing by assumption.
- CELL PHONE: frequent incoming messages, group-chat bursts, work texts, spam, delivery notifications, accidental video calls. Decisions: check now, silence, ignore, etc. Some are urgent, some trivial.
- WALL-MOUNTED HOUSE LANDLINE: rings at unpredictable intervals; wrong numbers, telemarketers, surveys, important calls. Purchase an ANSWERING MACHINE with coins or a balanced price TBD to catch and store messages. Messages should be inspectable later. Do not assume all missed calls are harmless.
- DOOR-TO-DOOR VISITORS: salespeople, cookie sellers, fundraisers and unexpected callers; decide to answer or continue sleeping. Funny lengthy sales pitches or demos are possible.
- LARGE WINDOW DIRECTLY BEHIND COUCH: birds chirp on sill, tap glass, peck at reflections, or a woodpecker hammers; birds may stop when Snoozle gets up and resume once he lies down. This is a key visual placement for the living-room prototype.

### ADDITIONAL COMEDY EVENT IDEAS — PROPOSED, NOT ALL REQUIRED IN FIRST BUILD
Squirrels squabbling; curious cat at window; garbage truck crashing; ice-cream truck melody; lawn mower that stops when Snoozle wakes; neighbor dog barking at nothing; cat knocking items over; microwave repeatedly beeping; low-battery smoke detector chirping; neighbor arguing; car bass shaking furniture; thunderstorm; wrong-address package; locked-out neighbor; flickering lamp; television blaring because Snoozle sleeps on remote; mosquito that stops buzzing when pursued; sunshine through window; sprinklers tapping window. Mix harmless nuisances, useful warnings and genuine responsibilities.

### FALSE ALARMS & CHAIN REACTIONS
Some choices to get up reveal nothing important: spam call, branch hitting window, barking at a leaf, doorbell prank. Some snooze choices should be correct. Multiple interruptions may stack in a coherent sequence: work alarm -> bird at window -> landline -> text storm -> cookie seller. Allow Snoozle's body language to become progressively funnier: blanket over head, folded arms, tiny thumbs-down, dramatic collapse. Never make every event a punishment or remove player agency.

### UPGRADE IDEAS
ANSWERING MACHINE is owner-requested. Further proposed convenience upgrades: Do Not Disturb for mobile, blackout curtains, white-noise machine, quieter alarm, doorbell silencer, smart-home assistant. Upgrades should reduce noise or manage missed information, not eliminate strategy. Exact prices, entitlements and unlock routes require balancing/owner approval.

### IMPLEMENTATION PRIORITIES
Build reusable data-driven interruption definitions with trigger conditions, sound/UI, two or more player choices, consequence state, snooze outcomes, optional cooldowns, and event queue. Prototype: (1) package/porch theft, (2) work alarm, (3) cell message, (4) landline ring, (5) birds at couch window, (6) door visitor. Add answering machine purchase and message storage after the basic event loop works. Other event types are backlog concepts, not permission to expand scope before a working prototype.
Randomized event selection and overlapping events should remain paced and fair. No visible countdown for hidden consequences. Do not interrupt decisions with ads. All major new content requires owner approval before full-scale implementation.

## UPDATE 2026-12-23 — FORCED AD REWARDS (OWNER-APPROVED, FINAL)

Replaces any earlier forced-ad reward instruction. Every forced interstitial that completes successfully pays 250 COINS + ONE RANDOM BONUS: either 1 Prism Gem or 1 of 3 pieces of a random rare item, never both. Probabilities stay configurable.

- Rare items need 3 pieces each, tracked separately and never reset by a new day. The third piece grants the item permanently, with a celebration, and removes it from the pool. No pieces for items already owned. When every rare item is owned, the bonus is always the Prism Gem.
- Pay only after successful completion, once per ad. A failed ad never claims a reward was given.
- Forced interstitials stay limited to day transitions, with frequency caps. Optional rewarded ads may grant whole furniture items, rare store unlocks, generous boosts or 3x normal coins; skipping one still pays the normal reward.
- All currencies, ownership and piece progress persist across saves. No live ad SDK or real purchases without separate owner approval.

## UPDATE 2026-12-23 — OTHER OWNER REQUESTS

- The "At work..." clock is one of the owner's six clocks (Sleepy Star).
- If Snoozle is too tired in the shower or bath he falls asleep and the water floods the floor. The player decides whether to sleep now or clean the floor first.
- Phone upgrades in order: wall phone, answering machine, pager, basic flip phone. The flip phone replaces the wall phone and answering machine.
- Add a BOREDOM meter alongside energy, rest, hunger, thirst and bathroom, with a way to satisfy it, maybe a TV. Falling asleep with the TV on may cause nightmares that wake him.

## OWNER UPDATE 2026-12-24 — LIFE READINESS AND CURRENT IMPLEMENTATION HANDOFF

This newer owner decision supersedes the old fixed-day life chapter schedule and initial puppy/second-pet sequence: implement a distinct **LIFE READINESS** bar for life-phase progression. REST 100% still completes each day; ENERGY carries over exactly. Life Readiness increases with completed days and phase-relevant achievements, including some progress on imperfect days. Balance for ~14–21 days per phase on average without a hard deadline. When first full, player MUST select a bird, cat or dog (no opt-out); the chosen pet persists, adds attention/care and species-specific antics. When the next phase bar fills, a partner joins, and both pet and partner seek attention, conversation and interaction. Whether chapters activate automatically or after player confirmation remains undecided; ask owner. Avoid detracting from simple cozy sleep gameplay.

Owner approved ALL previously Gemini-proposed Let Me Sleep comedy, seasonal/lunar, comfort-upgrade and rewards ideas on 2026-12-23, conditional on enhancing rather than overwhelming gameplay. Stage and test additions. Insects and dirt are mandatory: dirty dishes -> gnats -> flies -> crawly wormies; neglected house -> roaches -> rats; shower neglect -> grime/stench transferred to touched furniture; post-shower laundry -> pile/hamper -> eventual odor/flies. Environment backlog includes 28-day moon and seasons. Ads: mock forced interstitial after eligible day transitions grants 250 coins plus either 1 Prism Gem or 1/3 of a randomly selected not-yet-owned rare item (three fragments grant permanent ownership; no duplicates). Optional rewarded ads may grant furniture, rare store unlocks or 3x stage coins; skip retains ordinary coins. Live ads/purchases not approved.

Authoritative implementation and status are in the PRIVATE game repo `g0t2bfree/Let-Me-Sleep`, particularly `docs/MILESTONES.md` and `docs/AD_REWARDS.md`, and the Shared AI Development Notebook. This public bridge is a design handoff, not proof of code completion. Documentation updated 2026-12-24 only; no game code modified.
