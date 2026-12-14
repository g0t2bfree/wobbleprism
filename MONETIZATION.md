# Wobbleprism Universal Monetization Standard

Owner-approved studio policy — 2026-12-02. Applies to current and future commercial Wobbleprism games using monetization. Private family games need not monetize.

## Editions and prices (USD reference, per game)

| Edition | One-time price | Ads | Optional reward claims | Daily freebies |
|---|---:|---|---|---|
| Free | $0 | Voluntary rewarded ads only | Standard reward after earned callback | Standard |
| Ad-Free | $4.99 | None | Instant standard reward, no ad | Standard |
| Ad-Free Deluxe | $9.99 | None | Instant 2x standard rewarded benefits | 2x standard |
| Deluxe Upgrade | $5.00 | None | Upgrades existing Ad-Free owners to Deluxe | 2x standard |

Use non-consumable Google Play Billing products (ad_free, ad_free_deluxe, deluxe_upgrade), not subscriptions. The upgrade is offered only to Ad-Free owners; prevent duplicate or overlapping purchases. Show localized store prices and do not sell unavailable products. Each entitlement applies to the individual game. No multiplier stacking.

## Advertising and rewards

- Never show forced ads, banners, automatic interstitials or app-opening ads. Ads are opt-in, with clear rewards and an ad-free alternative.
- Offer voluntary stage-clear coin bonuses, retry bonuses (ordinary retries remain free), hints, extra space, daily bonuses and genre-appropriate boosts where applicable.
- All core gameplay and progression must remain achievable without ads or purchases. Do not create artificial frustration to drive ads.
- Ad-Free replaces ad buttons with instant claims and disables ad initialization, requests and display. Deluxe doubles the normal rewarded benefit and all in-game daily freebies, subject to safe game-specific implementation.
- Keep cooldowns, claim limits, reward amounts and product IDs configurable. Grant each reward once; preserve state through interruptions, failed ads and offline play.
- Where a benefit is structurally indivisible (e.g. a single bonus slot), document the exception and obtain owner approval before changing gameplay or promising a doubled benefit in the store. Sort of Awesome currently grants one instant bonus slot in both paid tiers; a second slot is not approved or implemented.
- Use AdMob earned-reward callbacks for Free. Respect applicable consent, audience and privacy requirements. Child-directed games require separate review.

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
- Test free/paid tiers, reward limits, restoration, refunds, ad suppression, offline behavior and actual Play billing with authorized test accounts. Use official AdMob test ads; never click live ads to test.
- Keep credentials, signing keys and private verification configuration out of Git.
- No production activation, purchases or publication without explicit owner authorization. For Google Play, verify the business address before public release.
- Do not add new gameplay systems simply to monetize. Feature freeze remains in effect for Sort of Awesome; only testing, fixes and approved release work.

## Reference implementation

[Sort of Awesome](https://github.com/g0t2bfree/Shelf-Shuffle) contains reusable modules in game/addons/wobble_rewards and game/addons/wobble_purchases, and game-specific configuration. Real-device ads and Play Billing remain release-test requirements.
