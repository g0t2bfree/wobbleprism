# Wobbleprism Universal Monetization Standard

Owner-approved studio policy — 2026-12-02, updated 2026-12-14. Applies to current and future commercial Wobbleprism games using monetization. Private family games need not monetize.

**Scope of the 2026-12-14 update:** automatic end-of-stage rewarded interstitials are authorized for **future eligible mobile games only**. Do not add them to Sort of Awesome or any game already in release, and do not interrupt an existing release for them. "Eligible" means a commercial mobile game where the ad is shown only to players confirmed as adults.

## Editions and prices (USD reference, per game)

| Edition | One-time price | Ads | Stage completion (games with the automatic offer) | Optional reward claims | Daily benefits |
|---|---:|---|---|---|---|
| Free | $0 | Rewarded ads; automatic rewarded interstitial that can be declined | 1x, or 3x total after watching | Standard reward after earned callback | Standard |
| Ad-Free | $4.99 | None | 3x automatically | Instant standard reward, no ad | Every ad-gated daily reward claimed instantly |
| VIP | $9.99 | None | 6x automatically (2x the rewarded 3x) | Instant 2x standard rewarded benefits | 2x daily rewards |
| VIP upgrade | $5.00 | None | Upgrades existing Ad-Free owners to VIP | 2x standard | 2x daily rewards |

In a game without the automatic offer, the stage column does not apply. VIP is the name for the $9.99 tier in future games (earlier called Ad-Free Deluxe; Sort of Awesome keeps its current names and product IDs).

Use non-consumable Google Play Billing products (ad_free, ad_free_deluxe, deluxe_upgrade), not subscriptions. The upgrade is offered only to Ad-Free owners; prevent duplicate or overlapping purchases. Show localized store prices and do not sell unavailable products. Each entitlement applies to the individual game. No multiplier stacking beyond the values in the table. Each game defines its daily benefits before release, and both paid tiers must be worth having every day.

## Advertising and rewards

- Never show banners, app-opening ads, non-rewarded interstitials or any ad that cannot be declined. The only automatic format allowed is the end-of-stage rewarded interstitial described below, in eligible future games.
- Keep optional in-game rewarded ads: retry bonuses (ordinary retries remain free), hints, extra space, daily bonuses and genre-appropriate boosts. These start only when the player asks.
- All core gameplay and progression must remain achievable without ads or purchases. Do not create artificial frustration to drive ads.
- Ad-Free and VIP replace ad buttons with instant claims and disable ad initialization, requests and display.
- Keep cooldowns, claim limits, reward amounts and product IDs configurable. Grant each reward once; preserve state through interruptions, failed ads and offline play.
- Where a benefit is structurally indivisible (e.g. a single bonus slot), document the exception and obtain owner approval before changing gameplay or promising a doubled benefit in the store. Sort of Awesome currently grants one instant bonus slot in both paid tiers; a second slot is not approved or implemented.
- Grant ad rewards only from AdMob's earned-reward callback.

## Automatic end-of-stage rewarded interstitial (future eligible games)

**Reward.** Watching pays **three times** the normal stage completion reward in total: the normal reward is always granted first, and the callback adds two more. It replaces any optional "double coins" button on the same completion screen.

**Opt-out screen (required before every one).**
- Says an ad is about to play and exactly what it pays.
- Has a clearly visible "No thanks" button, as easy to see and tap as continuing, with at least 5 seconds to use it before anything starts.
- Declining, closing early, a failed load or being offline keeps the normal reward and moves on. No penalty, no nagging, no second prompt.

**Timing.** Only at natural transitions: after the stage is complete and its result and normal reward are shown, before the next stage. Never during play, at launch, on exit, on a failed stage, in the tutorial or between a tap and its expected result. Pause game audio and timers while it shows.

**Frequency (configurable per game, changeable without touching game logic).** Stages between offers, minimum seconds between full-screen ads, a daily cap and a number of early stages with none. Starting defaults: none in the first 3 stages, at most one offer every 3 completed stages and every 3 minutes, at most 10 a day. An optional ad the player just watched counts toward the minimum time.

**Ad units.** Use AdMob's rewarded interstitial format with its own ad unit IDs.

## Idle and tycoon games

Owner-approved 2026-12-14. **Galactic Sippers: Idle Juice Tycoon is the first game to use this standard**, and ships with it in its initial release.

- Ad-Free receives 3x and VIP 6x on **eligible milestone reward collections** only. Passive business income is never multiplied.
- Milestones replace "stages": offline earnings collection, shipments, business achievements and planet unlocks.
- Offline and shipment bonuses need a configurable daily limit (and a minimum absence for offline), or they become a multiplier on passive income.
- One-time milestones are paid once ever, including after a prestige reset.
- Simulate every edition before implementing: all must reach all content, watching players should keep pace with Ad-Free, and VIP must stay clearly ahead without ending progression quickly.

Reference: Galactic Sippers `docs/MILESTONE_REWARDS_REQUIREMENTS.md`, `data/milestones.json` and `scripts/core/milestone_service.gd`.

## Child safety and privacy (every game)

- A neutral age screen runs before any ad is requested. Children, teens and players of unknown age get no ads, including no automatic offer, and the game stays fully playable.
- Keep child-directed and under-age tagging, a maximum content rating of G and no advertising ID, unless the owner approves a reviewed design for a specific game. Never loosen these for revenue or testing.
- Collect consent through Google's User Messaging Platform where required, publish the AdMob privacy message and `app-ads.txt` before release, and keep the privacy policy and Play data safety answers accurate, including the automatic ad format.
- Before release, check the current AdMob rewarded interstitial and Google Play ads and Families policies. Child-directed games require separate review.

## Owner test devices (required in every game, current and future)

The owner plays these games on their personal devices. That must never put the AdMob account at risk, so every production release of every Wobbleprism game:

- Registers each of the owner's personal devices as an AdMob test device. Those devices get test ads and the same in-game rewards as live ads; all other players get live ads.
- Allows more authorized devices to be added: without a new release where AdMob console registration works for that game, otherwise through the private settings file and the next release. Console registration relies on the advertising ID, so it is not expected to work in a game that blocks that ID.
- Never loosens child-safety protections (age screen, child-directed tagging, content rating, advertising-ID removal) to make testing or registration easier.
- Keeps AdMob's app-level test mode OFF, because it stops the release earning from everyone.
- Reads the test-device ID from the Play-installed game itself. The ID differs between games and between signing keys, and changes after a factory reset or a new phone.
- Stores the ID in a private, git-ignored settings file, never in the repository.
- Has a release check that fails when no test device is registered or app-level test mode is recorded as on.
- Is confirmed on each device, using the signed release, before the owner taps any ad: the logged ID matches the registered one, and the first ad shows the "Test Ad" label.

Reference scripts: `tools/release/` in the Sort of Awesome repository.

## Billing and release

- Use reusable rewards, ads and purchases modules. Verify purchase ownership, acknowledge completed purchases, handle pending/cancelled/refunded purchases, restore purchases, and preserve verified benefits offline. Strong server-side token verification is recommended; document client-only limitations.
- For games with the automatic offer, also test: decline, early close, no fill, offline, frequency limits, the 3x total granted exactly once, and no offer for minors, unknown age or paid tiers.
- Test free/paid tiers, reward limits, restoration, refunds, ad suppression, offline behavior and actual Play billing with authorized test accounts. Use official AdMob test ads; never click live ads to test.
- Keep credentials, signing keys and private verification configuration out of Git.
- No production activation, purchases or publication without explicit owner authorization. For Google Play, verify the business address before public release.
- Do not add new gameplay systems simply to monetize. Feature freeze remains in effect for Sort of Awesome; only testing, fixes and approved release work. It does not receive the automatic offer.

## Reference implementation

[Sort of Awesome](https://github.com/g0t2bfree/Shelf-Shuffle) contains reusable modules in game/addons/wobble_rewards and game/addons/wobble_purchases, and game-specific configuration. The shared modules do not yet support rewarded interstitials; Galactic Sippers has its own adapter in wobbleprism_ads. Real-device ads and Play Billing remain release-test requirements.
