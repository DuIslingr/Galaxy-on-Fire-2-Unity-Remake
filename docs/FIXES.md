# Galaxy on Fire 2 · Fix guide

**Updated 24 December 2026.** Everything on this page is in the fork’s main branch at [6afd02f69](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/6afd02f69) and in one upstream pull request, [#434](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/pull/434), which is open. No release has it yet. The latest is 2026.12.02.

Across 29 packs, the fixers marked **1,479 findings fixed**, **31 partially fixed** and **11 skipped**. The review covered all **1,521 findings**. These counts include tests, documentation and tools as well as changes to the game.

The review made **41 corrections** within those findings. Two corrected report IDs in pack 14. The other 39 addressed implementation or test issues. Three partial fixes need a human decision. A finding can have both a fixer status and a review outcome.

On 14 December 2026, the combined stack at 0838bab4a compiled in Unity 7000.0.0a23. EditMode ran 6,557 tests. 6,520 passed, 33 failed, 2 skipped and 2 were inconclusive. All 33 failures match the earlier stack baseline by full test name. The original catalogue below preserves the first review’s counts.

## Fixes since 14 December

The 29 packs and their reviews stop at 14 December. These came after, from player reports on Discord, GitHub issues and tests of a real Linux build. Each label shows how far a fix has been checked. **Player build** means confirmed in a Linux build. **Tests pass** means automated Editor tests only. **Needs a device** means those tests pass, but nobody has confirmed it on the hardware or scene the player reported.

### Game would not start or join

- [Player build] **Crash before the splash screen.** The fix for finding `codex-08-1` in pack 28 read the sky settings before any scene was loaded. The Editor always has a scene, so no test caught it, but Linux builds crashed at startup from 14 to 22 December. [a8f618d0c](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/a8f618d0c)
- [Player build] **Online joins refused.** Every join over Relay ended with “The host identity does not match this secure session.” The check added on 7 December compared data that differs between host and joiner. Sessions are now bound to their join code. Joining by code, from the server browser and by direct connection all worked. [a8f618d0c](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/a8f618d0c)
- [Needs a device] **Steam Deck controls ignored in Gaming Mode** ([#427](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/issues/427)). The game now restarts itself once without the Steam setting that hides the controller. Until a release has this, the Steam launch option `env -u SteamVirtualGamepadInfo %command%` should do the same in the Linux version. [292345a96](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/292345a96)

### Trading and station sales

CodeRabbit reviewed this work in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). All six of its findings were real and are fixed. Three of those fixes have no test for their exact case: an equal trade, a profile switched in the middle of a payment, and a mod asking for a station while the game data loads. Servers without profiles work as before.

- [Player build] **Trades trusted each player’s game.** On servers that keep profiles, the server now checks both offers against the saved games and moves everything in one step. Both sides get their part, or nothing changes. [3c2ab5b4d](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/3c2ab5b4d)
- [Player build] **Market orders could offer goods nobody had.** Listing, buying and cancelling now move the goods in the saved game, together with the order. The seller is paid in the same step, even when offline. [3c2ab5b4d](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/3c2ab5b4d) · [eeb895183](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/eeb895183)
- [Player build] **Station sales counted goods the server had never seen.** They no longer join the station’s stock or count for an operation. Goods bought at a station and sold back there do not count as a delivery. [3c2ab5b4d](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/3c2ab5b4d) · [2a2c0643a](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/2a2c0643a)
- [Tests pass] **Error on the first stock request in a world hosted from the game.** The station list was cleared while it was being filled. [3c2ab5b4d](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/3c2ab5b4d)

### Missions and events

- [Tests pass] **Bar missions too rich, too early** ([#432](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/issues/432)). In single player, the remake’s own missions wait until their reward fits your rank, with at most two per bar besides a contact. Mods’ missions and multiplayer are unchanged. [45354aebb](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/45354aebb)
- [Tests pass] **Goods mission that could not be handed in** ([#430](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/issues/430)). Older saves could point it at a random station. It can now also be handed in at the station where you got it. [c984c1355](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/c984c1355)
- [Tests pass] **Random events split into options** ([#429](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/issues/429)). Pirate outposts and bosses, the pirate activity board and large events can each be turned off. Old saves keep all three on. [99428b1e4](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/99428b1e4) · [d3b3c83b8](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/d3b3c83b8)
- [Tests pass] **Ace Hunters paid on arrival.** A target that had only unloaded counted as destroyed. Now only a real kill counts. If an NPC gets the ace, the mission can still finish but the bounty is not paid. [ac73f5a8b](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/ac73f5a8b) · [8cfac92c0](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/8cfac92c0) · [575516c15](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/575516c15)
- [Tests pass] **Wave missions counted one too high.** Labels, rewards and totals are corrected in seven missions. [bb34b510c](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/bb34b510c)
- [Tests pass] **Titanium mining step forced docking.** Selecting an asteroid now releases the lock on the Mining Plant. [dc372b5c3](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/dc372b5c3)
- [Tests pass] **Empty portraits.** Event speakers without a portrait of their own now get a fallback face. [14a804cac](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/14a804cac)
- [Needs a device] **Decision box over the dialogue.** Encounter choices now wait until the conversation has been read or skipped. [5c0a6dfcb](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/5c0a6dfcb)

### Saves and mods

- [Needs a device] **Old saves lost Blueprint Autocomplete.** Saves from before it became a rule now load with it on, and keep their Kaamo VIP status. [49e1afcf3](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/49e1afcf3)
- [Needs a device] **One broken mod stopped the rest.** A bad item or ship entry is now skipped with a warning, and later mods still load. Android with the player’s own mods is unchecked. [bda08bc2d](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/bda08bc2d)

### Picture, menus and controls

- [Needs a device] **Gamma shield haze through hulls.** Ships and stations now hide the haze behind them. A first attempt changed collisions instead and was reverted. [96855f710](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/96855f710)
- [Needs a device] **Flickering missile trails.** Trails keep a stable width when they point at the camera. [32080db90](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/32080db90)
- [Needs a device] **Star map on iPhone and iPad.** Travel choices stay inside the dialog, and opening the map no longer flashes white. [60b89478b](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/60b89478b) · [6509e434a](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/6509e434a)
- [Needs a device] **Gamepad opened the store search keyboard.** Moving through the list no longer lands on text fields. [94b733efd](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/94b733efd)
- [Tests pass] **Overlapping text in the station bar.** Compact layouts hide the level and XP label. [9ac54e9c4](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/9ac54e9c4)

### VR

- [Needs a device] **Visuals in one eye only.** The laser, map, cockpit screens and radar dots now draw in both eyes. [baf02be78](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/baf02be78)
- [Needs a device] **Selections lost to hand tremor.** The pointer is smoothed and tolerates small movements. [15fea0f04](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/15fea0f04)
- [Needs a device] **Flight comfort.** There are options for stick dead zone, response curve, separate yaw and roll, and a cockpit horizon line. [68d5b3b36](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/68d5b3b36)
- [Needs a device] **Aiming and input.** A reticle shows where the ship points. Mouse, keyboard and basic joystick axes work in VR, but joystick buttons cannot be rebound yet. [c0d5128cf](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/c0d5128cf) · [ca5ae2a79](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/ca5ae2a79)

## New since 14 December

- **Mouse aim** for free flight, with reticle size, contrast and colour options.
- **Seamless wormholes** from upstream [#431](https://github.com/JoppieToppie/Galaxy-on-Fire-2-Unity-Remake/pull/431): a spherical wormhole you fly through with no loading screen. It is on by default, with the original available under Options > Cosmetics.
- **VR eye tracking**, off by default, for menus, targeting, aiming and foveated rendering. Gaze data never leaves the machine.
- **Steam Frame** build profile, using FSR 1 by default. No Frame build has been made or run yet.
- **iPhone Duo** layout that avoids the fold, and lower graphics settings when the phone gets hot. No iOS build has been made, and Apple’s new API names are unverified.
- **Unity 7000.0.0b2**, up from a23, with OpenXR 7.0.0-pre.2, Netcode for Entities 7.2.0, Multiplayer Services 2.6.0 and glTFast 6.22.0. Players, hosts and servers all need the same build.

## Latest checks

- **EditMode, 24 December:** 6,646 tests with the trading and sales work. 6,598 passed, 45 failed, 2 were inconclusive and 1 was skipped. The 45 are the same as on 22 December: the 33 from 14 December plus 12 that need a converted copy of the game, which was missing for these runs.
- **PlayMode, 24 December:** nine tests of hosted sessions and worlds passed, seven of them new for trades and market orders.
- **Linux build, 24 December:** a server and two clients on one PC made a trade, station sales, and market sales with the seller online and away. Saved games and running games matched each time. The trade and station sales were tried before the review fixes, the market sales after them.
- **EditMode, 22 December:** 6,639 tests before the trading work. 6,591 passed, 45 failed, 2 were inconclusive and 1 was skipped. All 45 failures were known before these changes. They are the 33 from 14 December plus 12 that need a converted copy of the game, which was missing for these runs.
- **PlayMode, 22 December:** two selected runs passed, with 192 and 11 tests. They covered hosted sessions, co-op, world events and all 135 station orbits. They ran before the startup and join fixes, and the rest of PlayMode was not run.
- **Linux build, 22 December:** a server and a client on one PC joined online, launched into space, left and rejoined with the profile restored.
- **Not tested:** Windows, macOS, Android and iOS builds, a VR headset, a real Steam Deck, and two players on different networks.

## Still open

- **Two CodeRabbit findings from [PR #31](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/31).** 39 of its 41 were fixed. With eye targeting on, the radar should fall back to the crosshair when you look at no ship, and should pick targets by true direction instead of screen position.
- **Sales of goods the server does not know** are still paid out in the player’s own game. They only stay out of the stock and the operation. A changed game can still give itself credits this way, within the server’s earnings limit.
- **Three design decisions** from the original review, listed [further down](#three-decisions-still-open). Nothing since 14 December has settled them.
- **Two older player reports:** Most Wanted targets that take no damage, and Android tractor beam prices. Both causes are still unknown.

## Stack review · PRs #2–#30

- All 29 pull requests were reviewed in order. Changes went to 27 branches as new review commits. CodeRabbit reported no actionable comments for #24 and #25 in its final summaries, with no separate review body or inline comments. All 29 PRs merged into the fork’s main branch in [a9ea6604b](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/commit/a9ea6604bd80f8f679abdba411c77744c298a2ff).
- The review log records each tested revision. Later packs moved when earlier fixes landed. The original three design decisions remain flagged for follow-up. The following notes supersede earlier verification statements.

## Player reports · PRs #29 and #30

- Chromo Plasma can start again at Kothar and other systems without gates after Supernova when the blueprint is unlocked. The test completes the original batch and makes a second one. Bra’Murr stays closed during the prism pickup and the return to Var Lupra.
- Harval’s sentries use their own aiming nodes and stay visible when he cloaks. Hull-mounted turrets leave with their ship. Var Lupra restores the destroyed array’s debris. The closing scenes use the victory party’s OutroSong, a choice to confirm by listening.
- Crew use mounted primary stats, beam aiming, speed bonuses, pursuit boosts, tractor range and pull speed. Turrets prefer uncovered targets. Mining uses drill yield and searches within 10 km. Crew stay out of the specified cutscenes, and wingmen receive protection during wormhole arrival.
- Slipstream approaches can reach mission planets with scripted arrivals. Unowned systems no longer use the Void badge. The in-game single-player settings include Blueprint Autocomplete. Controller focus scrolls the crew and event choices into view. Alice’s cargo dialogue spelling is corrected.
- Mixed-alpha sky faces share one compression format. The updater checks the install volume directly on Windows and Android. The reported device’s free space and the new platform checks still need live verification.
- The Alioth convoy requires three jobs in this build. A new test checks that an event job counts once toward that total. The Most Wanted screenshot did not establish the cause of the reported invulnerability. A save or video showing the target and fight is still needed.

## Tractor beam prices · merged cache fix

At station 134, after saving, switching economies and reloading, the AB-1 cost 8,597 credits in Classic (Default) and 157,127 in Android. All four models followed the saved economy. Switching from Android to Classic without clearing the same station’s quotes kept the Android price. Normal docking clears those quotes, so the cause of the player’s report remains open. A build missing the Classic table from both the cache and bundled resources can also retain Android prices.

Commit f5d1b97dd clears cached quotes when the economy changes. Its regression test passed with the same 33 baseline failures across the full suite. The merge includes this follow-up alongside PRs #2–#30. Unity counted 6,558 tests, with 6,521 passed, 33 failed, 2 skipped and 2 inconclusive.

## Compatibility and follow-up

- Use matching multiplayer builds. The editor protocol changed to editor-proxy4-coop2 and pending freight uses version 3. Servers with mod lists over 2,000 characters remain unlisted. Missing or unreadable account indexes with recovery data may require manual recovery.
- The converter now uses format v2. The test copy was rebuilt from the local XAPK with 6,541 files and zero reported problems. The personal v1 cache was left alone. Reconvert older caches. The GPU and mod caches now use encoder generation 2.
- Patch publication stops if history cannot be verified. Failed Android mirror refreshes exclude stale copies. Cloud providers without conditional deletion may retain a dead save. Unknown interrupted uploads remain available for recovery.
- Lua traversal is capped at 100,000 entries. Ambiguous legacy overrides remain unassigned. Timed questions allow five seconds for display. Detailed meshes fall back above 32,768 vertices or 98,304 indices. Departed pirate pilots have a two-second payout grace period.
- The audio and sky generation scripts require GNU mv with --exchange and --no-copy. Native generation preserves earlier outputs. Docker licence failures retain a labelled volume for a return-only retry. Mocked build and return paths were exercised.
- Windows FSR, XeSS and Streamline DLLs still require rebuilding with MSVC and the vendor SDKs. Packaging now warns about stale plugins. Streamline handoff was tested with simulated handles. Up to 14 December, testing did not include PlayMode, real multiplayer sessions, phone builds, a real Unity licence cycle or the full external asset toolchain.

### Follow-up by pull request

| PR | Review and verification |
| --- | --- |
| [#2](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/2) | 3 findings, fixed 3 (Discord replay on opt-out, retry orphan clip cleanup, retry incomplete FFmpeg probes), skipped 0 · eca6e9355 · EditMode 6526, same 33 failures · pushed packs 01–29 |
| [#3](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/3) | 9 findings, fixed 9 (movie selection, optimizer shutdown, screenshot/model cleanup, pending project edits, station save errors, kit gizmo, token recheck, import cancellation, export rollback moved forward from pack 11), skipped 0 · 11f7df550 · EditMode 6527, same 33 failures · pushed packs 02–29 |
| [#4](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/4) | 8 findings, fixed 8 (icon save error, playback after recording failure x2, selector spacing, invalid trade credits x2, popup Backspace, HD picker ownership), skipped 0 · 370c3b0ba · EditMode 6527, same 33 failures · pushed packs 03–29 |
| [#5](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/5) | 7 findings, fixed 7 (short scroll tracks, preview refresh, Kaamo tuple queue, committed save deletion x2, Russian actions, incomplete icon atlas), skipped 0 · 6fb8681f5 · EditMode 6527, same 33 failures, PlayMode not run · pushed packs 04–29 |
| [#6](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/6) | 9 findings, fixed 9 (NPC expiry, directory retry x2, executable permissions, confirmed revision history x2, inventory, actual tag, same-day repair target), skipped 0 · 396c56bdc · EditMode 6532, same 33 failures · pushed packs 05–29 |
| [#7](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/7) | 5 findings, fixed 5 (environment restoration, launcher assignments, YAML enums, staged ZIP publication, best-effort Running status), skipped 0 · 1b4afe905 · EditMode 6534, same 33 failures · pushed packs 06–29 |
| [#8](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/8) | 10 findings, fixed 10 (jettison recovery x2, storage cost, co-op payout x2 and progress, storage decay, remote slot context, rental removal, per-kind carry-over), skipped 0 · 91247b04e · EditMode 6535, same 33 failures · pushed packs 07–29 |
| [#9](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/9) | 11 findings, fixed 11 (Linux pack identity, HD index union, generic client and station name, HD rollback, verified sync writes and deletes, mod hunt state, pilot identity, conditional dead-run cleanup, merge replay), skipped 0 · 6429dc22b · EditMode 6538, same 33 failures · kept both fields in pack 21 conflict, pushed packs 08–29 |
| [#10](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/10) | 11 findings, fixed 11 (dependency plan, blueprint placeholders, new audio, malformed FX, released sources, Chorus fallback, wrap preloads, install confirmation, duplicate priority, Android mirror rollback, dependency depth), skipped 0 · 3dc1d3846 · EditMode 6539, same 33 failures · resolved pack 10 texture conflict, pushed packs 09–29 |
| [#11](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/11) | 10 inline + 5 architecture (3 overlap), fixed all 12 distinct issues (medal cap, disabled rules, numeric and local races, registry recovery, station refresh and warning, serialization budget, hook errors, patch recovery, queued animations, retained conditions), skipped 0 · 698e82536 · EditMode 6540, same 33 failures · pushed packs 10–29 |
| [#12](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/12) | 4 inline + 5 architecture (1 overlap), fixed all 8 distinct issues (script cleanup, undo rebinding, Lua references, provider identity, history retry, journaled undo, legacy override settings, asset replacement), skipped 0 · 4c75706bf · EditMode 6541, same 33 failures · pushed packs 11–29 |
| [#13](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/13) | 9 inline + 3 architecture, fixed 12 (generated names, repeat output and reserved names, offer clocks, quoted cues, detach, named recipients, game-bound rewards, separate display acknowledgements, remote and local timeouts, recoverable handoff), skipped 0 · a94dea282 · EditMode 6542, same 33 failures · pushed packs 12–29 |
| [#14](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/14) | 10 inline + 4 architecture (2 overlap), fixed all 12 distinct issues (freight retries, journal merge, version guard, quoted names, crate loot, assist travel, reputation retry, toll reservation, stale quotes and reset, siege surrender, hosting limits), skipped 0 · ee7c706f7 · EditMode 6542, same 33 failures · pushed packs 13–29 |
| [#15](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/15) | 14 inline + 6 architecture + 1 nitpick, addressed all 21 including overlapping death cleanup and salvage (game hit metadata, loadouts, remote kit, station governance, fleet, account index, death retries, ore migration, sandbox fixture), skipped 0 · f6997b86e · EditMode 6543, same 33 failures · resolved pack 15 NPC conflict, pushed packs 14–29 |
| [#16](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/16) | 14 inline + 3 architecture (2 overlap), fixed 15 distinct issues (departure replay, deletion journal, handovers, trade saves, despawn ownership, mission replacement and promotion, response release, arena confirmation and eligibility, world board, payment acknowledgement, heist cleanup, tiers, climax reload), skipped 0 · 10896119d · EditMode 6545, same 33 failures · pushed packs 15–29 |
| [#17](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/17) | 2 inline + 2 architecture, fixed 4 (texture path, evacuation departure, isolated waves, complete audio/FEV exchange), skipped 0 · af3188fc7 · conversion fixtures passed, EditMode 6545, same 33 failures · pushed packs 16–29 |
| [#18](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/18) | 8 inline + 3 architecture (1 overlap), fixed 10 distinct issues (filename bytes, Git migration, namespace and import masks, multiline partials, split retries, test reports, labels, paired native and sky outputs), skipped 0 · 10ccf3639 · script fixtures and Java compile passed, EditMode 6545, same 33 failures · pushed packs 17–29 |
| [#19](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/19) | 8 inline + 2 architecture (both overlap), fixed 8 distinct issues (crate refusals and pending claim cancellation, rebinding, contact timing and location, surface rays, mining bounds, co-op docking), skipped 0 · 0af6dc513 · EditMode 6548, same 33 failures · pushed packs 18–29 |
| [#20](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/20) | 8 inline + 3 architecture, fixed 11 (camera selection, sweep feedback, throw contacts and bounds, radiation, interception, fleet placement, side alternation, delayed escort transfer, local intro playback, Editor protocol), skipped 0 · a675534a5 · EditMode 6549, same 33 failures · pushed packs 19–29 |
| [#21](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/21) | 8 inline findings in 6 comments + 1 architecture, fixed 9 (trail indices, mount scale, preload, crate progress, ship add parts, import disposal, backdrop refresh, copied effect rotation, mesh budgets), skipped 0 · 1eb3e2578 · EditMode 6550, same 33 failures · pushed packs 20–29 |
| [#22](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/22) | 4 inline + 2 architecture (1 overlap), fixed 5 distinct issues (inspection pose, redocking, mobile launch spacing, retained gear, timed mission continuity), skipped 0 · 6a51de3c0 · EditMode 6551, same 33 failures · pushed packs 21–29 |
| [#23](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/23) | 10 inline + 2 architecture, fixed 12 (campaign exemption, proximity order, departing roles, sphere colors, equipment and mining losses, external inspection, blast cooldown, event takeover, allied credit, runner election, recent pilot eligibility), skipped 0 · 840f43fab · corrected new fixture registration, EditMode 6552, same 33 failures · pushed packs 22–29 |
| [#24](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/24) | 0 findings, fixed 0, skipped 0 · no commit or push · CodeRabbit final summary covered 57df1518d with no actionable comments, no separate GitHub review body or inline comments |
| [#25](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/25) | 0 findings, fixed 0, skipped 0 · no commit or push · CodeRabbit final summary covered 85ca866fa with no actionable comments, no separate GitHub review body or inline comments |
| [#26](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/26) | 2 inline, fixed 2 (recapture failure dialog, natural departure during seamless jump), skipped 0 · 044770e69 · EditMode 6552 on retry, same 33 failures, PlayMode not run · pushed packs 25–29 |
| [#27](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/27) | 4 inline, fixed 4 (QoL label, session PvP, gameplay preset resets, full-hold rule), skipped 0 · 5a0bc0af8 · EditMode 6552, same 33 failures · pushed packs 26–29 |
| [#28](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/28) | 10 inline + 1 outside diff + 6 architecture (1 overlap), fixed 16 distinct issues (Android sync and HDR, shaders, admin UI and logout, HUD queue, layouts, v2 cache and CLI validation), skipped 0 findings · 1214f552a · javac, JS syntax and CLI fixtures passed, EditMode 6553 using fresh GOF2_ORIGINAL_CACHE v2, same 33 failures, no-cache test passed separately · pushed packs 27–29 |
| [#29](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/29) | 4 inline + 2 architecture, fixed 5 (HD template and sky references, active textures, normalized siege ships, Streamline wait fallback), mitigated stale DLLs with packaged plugin warnings, rebuild deferred (Windows MSVC and vendor SDKs unavailable). Also fixed post-Supernova Chromo Plasma at gateless stations and added Kothar regression · a750154d0 · EditMode 6554 with v2 fixture, same 33 failures, mock pacing handoff passed · pushed packs 28–29 |
| [#30](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/30) | 4 inline + 4 architecture (1 overlap), fixed 7 distinct issues (encoder cache generations, uniform cubemap alpha, Loma activity and preset isolation, admin configuration precedence, licence return retry and labelled volume recovery), skipped 0 review findings. Player reports addressed in FIXES.md, Alioth counting verified, Most Wanted invulnerability unconfirmed · 0838bab4a · EditMode 6557 with v2 fixture, same 33 failures, mocked Docker checks passed · pushed pack 29 |

## What players and creators will notice

- **Saves and updates** handle interrupted imports, failed syncs and retries more carefully. Recovery keeps earlier copies available and limits rollback to the slots actually installed.
- **Flight and travel** account for elapsed time more consistently. Navigation retains destinations during arrival holds, and hazards stop applying effects when their fields expire.
- **Multiplayer** tracks deliveries by ore, retries outstanding trade offers and checks station context before trading. Since 24 December the server settles trades and market orders itself.
- **Mod creators** get earlier feedback on malformed content, more reliable undo and rename operations, and better preservation of shared mesh data. The editor still cannot reproduce every combination of active mods.
- **Maintainers** get more specific tests for serialization, campaign progress, route length, save restoration and UI input. The native and build changes also improve graphics resource cleanup and error reporting.

## Three decisions still open

1. **07 · Inventory costs after death** (`4904882900`). Preserve costs while items can be recovered. Decide how to remove those costs from both saved and live records when recovery expires or is discarded.
2. **19 · Remote shield refill** (`4905431090`). Local refill uses measured damage. Remote refill still uses an estimate. Choose whether to confirm applied damage remotely or disable remote drain.
3. **20 · Shared ship resources** (`4905400493`). Decide how to track the last user of a generated mesh or material across live ships, inactive clones and network models. Freeing it on cache eviction can break an existing ship.

## Reading the records

The index follows pack numbers for lookup. **Fixed**, **Partial** and **Skipped** come from the fixer. **Corrected** and **Decision** come from the subsequent review and overlap those columns. The review note takes precedence when it revises an earlier change. A partial or skipped finding can have an accepted explanation without a separate decision flag.

Each record gives the original finding ID, source file, issue and reported change or limitation. File names identify the original finding location.

## Pack index

[All partial fixes and skips](#partial-fixes-and-skips) · [Full catalogue](#full-catalogue)

| Pack | Area | Fixed | Partial | Skipped | Corrected | Decision |
|---|---|---:|---:|---:|---:|---:|
| [01](#01-app-ui-1) | Updates, hangar and HUD | 59 | 1 | 0 | 1 | 0 |
| [02](#02-app-ui-2) | Menus and mod editing | 71 | 1 | 0 | 1 | 0 |
| [03](#03-app-ui-3) | Builder, movie mode and options | 76 | 0 | 0 | 0 | 0 |
| [04](#04-app-ui-4) | Saves, map and stations | 54 | 0 | 0 | 0 | 0 |
| [05](#05-core) | Simulation and patching | 29 | 0 | 0 | 1 | 0 |
| [06](#06-editor) | Editor and build tools | 44 | 2 | 0 | 1 | 0 |
| [07](#07-game-1) | Campaign, economy and flight | 55 | 1 | 1 | 1 | 1 |
| [08](#08-game-2) | Original content and save transfers | 46 | 2 | 0 | 2 | 0 |
| [09](#09-modding-1) | Mod loading and dependencies | 81 | 0 | 0 | 1 | 0 |
| [10](#10-modding-2) | Mod scripts, music and rules | 70 | 0 | 0 | 1 | 0 |
| [11](#11-modding-builder) | Mod Builder projects | 40 | 1 | 1 | 0 | 0 |
| [12](#12-net-events) | Event graphs and missions | 67 | 0 | 1 | 1 | 0 |
| [13](#13-net-multiplayer-1) | Multiplayer economy and hosting | 59 | 4 | 1 | 2 | 0 |
| [14](#14-net-multiplayer-2) | Replication, stations and profiles | 68 | 0 | 0 | 20 | 0 |
| [15](#15-net-multiplayer-3) | Trading and world events | 73 | 6 | 5 | 2 | 0 |
| [16](#16-reference-1) | Conversion and story tools | 33 | 2 | 0 | 0 | 0 |
| [17](#17-reference-2) | Archive, image and source tools | 42 | 1 | 0 | 2 | 0 |
| [18](#18-space-1) | Flight, navigation and effects | 49 | 0 | 0 | 1 | 0 |
| [19](#19-space-2) | Collision, devices and controls | 45 | 3 | 2 | 0 | 1 |
| [20](#20-space-modbuilding) | Ship construction and visuals | 40 | 1 | 0 | 1 | 1 |
| [21](#21-space-world-1) | Encounters, hangars and detail levels | 52 | 2 | 0 | 2 | 0 |
| [22](#22-space-world-2) | Orbits, stations and hazards | 53 | 0 | 0 | 0 | 0 |
| [23](#23-tests-flight) | Flight tests | 17 | 0 | 0 | 0 | 0 |
| [24](#24-tests-savesmods) | Save and mod tests | 24 | 1 | 0 | 0 | 0 |
| [25](#25-tests-root) | Play mode and session tests | 23 | 0 | 0 | 0 | 0 |
| [26](#26-docs) | Player and modding guides | 22 | 0 | 0 | 0 | 0 |
| [27](#27-app-and-more) | Platform, graphics and capture | 80 | 0 | 0 | 0 | 0 |
| [28](#28-native-and-more) | Native graphics and interface tests | 57 | 3 | 0 | 0 | 0 |
| [29](#29-tests-multiplayer-and-more) | Texture encoding, tests and server builds | 50 | 0 | 0 | 1 | 0 |
| **Total** | **29 packs** | **1,479** | **31** | **11** | **41** | **3** |

## Partial fixes and skips

These 42 records also appear in their pack sections. The explanations identify remaining limits and why some changes were deferred.

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904973842` | `FfmpegEncoder.cs` | Partial | Start the process deadline before reading output to completion.<br>Drain both redirected streams asynchronously, bound waits and kill the launched process on timeout. Unity's portable Process.Kill() cannot guarantee termination of a wrapper's descendants. |
| `4904889884` | `ModBuilderScreenFlight.cs` | Partial | A ship cannot override a mod-wide rule with the stock value.<br>Ship controls inherit the current project flight rules over defaults. Other active mods and ship-class defaults are not reconstructed in the editor. |
| `4905364756` | `BuildRequests.cs` | Partial | Report a result-write failure without rerunning the build.<br>Mark Running before consumption and log write failures. Callers that poll before the editor picks up the request can still see stale results. |
| `4905364738` | `BuildRequests.cs` | Partial | Do not consume a request before the writer has finished publishing it.<br>Wait one second, parse and compare reads before consumption. A writer pausing mid-write still needs to publish by atomic move for a guarantee. |
| `4904882900` | `Career.cs` | Partial · **Decision** | Remove delivered cargo from the trade cost ledger.<br>Consume recorded costs on hand-ins, delivery, explicit takes and jettison. Death recovery and other inventory paths require broader reconciliation of lost versus temporarily held units. **Review.** The ledger still includes permanent losses in the multiplayer death recovery flow. Reconcile the saved and live ledgers when recoveries expire or are discarded. Temporary recovery storage must retain its costs. |
| `4904887685` | `Facilities.cs` | Skipped | Pause the facility clock when facilities are disabled.<br>No common tick or enablement transition exists across saves, server rules and mod overrides. A durable paused clock needs coordinated save and rule lifecycle changes beyond this pack. |
| `4904973687` | `OriginalSetup.cs` | Partial · **Corrected** | Preserve pack precedence when applying updates.<br>Replay later kept packs and preserve indexed HD paths. Older merged copies without an archive or path list lack the data to protect all overrides. **Review.** Retrying an interrupted HD merge omitted files moved before the interruption from the protection list. Preserve the full source index across merge retries. Older already-merged copies without an index still lack provenance. |
| `4904887780` | `Wingmen.cs` | Partial | Remove casualties by pilot identity, not display name.<br>Remove the last matching roster index from all three lists. A name alone cannot identify which duplicate actually died. |
| `4905014369` | `ModProjectHistory.cs` | Partial | Restore disk state when an asset application fails.<br>Reconcile assets before saving and attempt full restoration on failure. A second I/O failure can still prevent rollback. |
| `4905009677` | `ModProjectList.cs` | Skipped | A late external edit to a project file can be overwritten without a conflict error.<br>The proposed in-place write leaves torn files the recovery journal cannot recognize. Closing the external editor race while retaining atomic replacement needs a platform-specific coordination design. |
| `4904962156` | `QuestFile.cs` | Skipped | Check the cargo of the pilots who can hand it in.<br>IPilot lacks replicated cargo and saved profiles can be stale. A reliable transfer requires authoritative live inventory and a decision on pooled versus individual quantities. |
| `4905000228` | `NetAdmin.cs` | Partial | Do not fall back to an unmounted grant.<br>Refuse the fallback grant and notify the recipient. A remote issuer still lacks a result channel. |
| `4905000277` | `NetCrate.cs` | Partial | Authorization Bypass<br>Require the claimant to remain in orbit at capture. The server lacks a reliable current tractor range and some tractors have unlimited range. |
| `4905005116` | `NetFactionBounties.cs` | Skipped | Journal bounty payouts before removing the contracts.<br>Safe replay needs durable payment IDs across the profile and bounty stores including the host. The current credit API cannot guarantee once-only settlement. |
| `4905005120` | `NetFactionBounties.cs` | Partial | Make the treasury debit and bounty funding recover together.<br>Retain failed treasury refunds for retry and surface the failure. Crash recovery still needs a shared journal across both stores. |
| `4905005128` | `NetFactionsCommands.cs` | Partial | Do not confirm a rank change when the faction save fails.<br>Roll back rank, leader, membership and claim edits on save failure and retry dirty data. Removal and disband still involve independent station transactions. |
| `4905038811` | `NetProfilesConsole.cs` | Partial | Make a failed character deletion recoverable after restart.<br>Retry the rollback and resume faction departures from committed tombstones on startup. A persistent disk failure can still leave the in-memory and saved selections different. |
| `4904960573` | `NetShotMirror.cs` | Partial | Expire only the projectile that produced the blast.<br>Limit visual expiry to the blast radius. Two overlapping shots still need an explicit ID on the blast message for exact attribution. |
| `4904960575` | `NetShotRegistry.cs` | Skipped | Do not accept a cancelled shot's hit after its record is pruned.<br>Shot registration is unreliable and hit delivery is reliable. Rejecting every missing registration loses valid hits, and distinguishing untagged effects requires a protocol change. |
| `4904960592` | `NetStateMissions.cs` | Partial | Settle each random-event instance only once.<br>Consume a matching spotted event once and clear it on orbit or runner loss. The runner can still report another spotting without a server-issued instance ID. |
| `4904960631` | `NetStateStock.cs` | Skipped | Authorization Bypass<br>The legacy market is the only delivery source in standard sessions. Removing it disables those goals, and a verified replacement requires a new cargo settlement path. |
| `4904960653` | `NetStock.cs` | Skipped | Authorization Bypass<br>Legacy sales lack a profile transaction and quote. The journal path currently only supports managed commodities, so redirecting ordinary sales would disable them. |
| `4904960661` | `NetTrade.cs` | Skipped | Verify the cargo debit on the server before settling the trade.<br>Both cargo legs and the clients' provisional hold changes need one coordinated settlement. A second server debit alone risks double charging. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4904960665` | `NetTrade.cs` | Partial | Restore paid cargo when the payer disconnects.<br>Reject provisional profile uploads during payment. A later upload racing cancellation or an unsaved starting hold still needs durable cargo reconciliation. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4905033814` | `NetTrade.cs` | Partial | Keep a durable credit obligation if the profile write fails.<br>Block payment while profile writes are suspended. A failure after payment starts still requires durable, replay-safe obligations across profiles. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4904960679` | `NetVoice.cs` | Skipped | Broken Authentication<br>Display names cannot establish identity. A client-reported mapping alone cannot prove Vivox ownership and a trusted binding needs authentication service support. |
| `4905043551` | `NetWorldOperations.cs` | Partial | Resolve the old climax before replacing an operation.<br>Retire the prior climax and record its operation as lost when a valid replacement starts. Running external graphs have no scoped cancellation here. |
| `4905515102` | `build_voice_table.py` | Partial | Resolve alternate wave names before filtering voice rows.<br>Share alternate and mapped wave resolution with the story exporter. The generated voice table is outside the authorized tools tree and was not regenerated. |
| `4905519674` | `silent_hunter.py` | Partial | A destroyed spy freighter that was never scanned can stall the mission.<br>Fail an unscanned spy loss with a localized message. Verified generated JSON in memory only since the shipped mission lies outside Reference/tools. |
| `4905519702` | `ba2_dx10.py` | Partial | Write the compressed texture's top-level size.<br>Compute BC linear sizes and ordinary and packed format pitches. Unknown and planar formats omit the pitch flag instead of providing an unverified size. |
| `4905367427` | `PlayerCollision.cs` | Partial | Sweep the measured hull where the overlap check uses it.<br>Sweep the inscribed sphere of each measured slice from its previous pose and use the earliest translation fraction. This approximates corners and does not sweep pure rotation. |
| `4905373563` | `PointDefense.cs` | Skipped | Wait for confirmed cancellation before removing a mirrored shot.<br>Only the shooter receives the cancellation RPC. Reconciliation needs a defender acknowledgement and a policy for late replies after bullet reuse across the multiplayer layer. |
| `4905431090` | `RepairBeam.cs` | Partial · **Decision** | Credit transfusion shield only for damage applied.<br>Limit local refill to actual pool loss and reject protected targets. Remote callbacks still provide no applied amount and retain estimated refill. **Review.** Remote transfusion still credits shield for estimated damage even when no whole point lands. Local drain is measured. Remote applied damage needs an acknowledgement or a gameplay decision on whether to disable remote drain. |
| `4905431134` | `VolatileCargo.cs` | Skipped | Accumulate steering changes independently of render-frame sampling.<br>Raw action callbacks would bypass the ship's input locks and composed mouse, touch and external steering. Counting subframe input consistently needs a shared input sampling design. |
| `codex-08-2` | `WeaponTint.cs` | Partial | Weapon tint cache retains every generated material and texture<br>Release generated resources on reset and cap cached materials at 256. New combinations beyond the cap use source colours to avoid invalidating live rigs. |
| `4905400493` | `ModShipBuilder.cs` | Partial · **Decision** | Give generated meshes and materials an owner.<br>Destroy superseded appearance copies before publishing a variant. Final meshes and materials remain shared with live instances and safe eviction needs lifetime tracking across instantiation paths. **Review.** The fix frees superseded appearance copies but variant eviction still leaves generated meshes and final materials without an owner. Choose a lifetime strategy across template consumers including inactive clones and network models. Destroying shared assets on eviction alone can break live ships. |
| `4905405248` | `AutoLods.cs` | Partial · **Corrected** | Cleanup removes authored add-parts whose names contain `_lod_gen`.<br>Require a matching parent name, generated level suffix and renderer structure before cleanup. An authored exact structural match remains ambiguous. **Review.** Default integer parsing also accepted signed and whitespace-padded suffixes on authored parts. Restrict generated level suffixes to decimal digits. |
| `4905369157` | `NpcShipSmep.cs` | Partial | Reciprocal contact can return with the NPC still inside a second player box.<br>Recheck contacts at the corrected pose for up to three passes. Complex overlapping shapes can still require further separation. |
| `4905442592` | `ExampleModsTests.cs` | Partial | Require a behavioural test for each example.<br>Check named loading calls and local constants after filtering comments. This is a source heuristic and cannot prove a behavior assertion runs. |
| `codex-08-1` | `OriginalSkies.cs` | Partial | Content refresh drops generated GPU objects without destroying them<br>Release inactive sky materials and cubes. Active ones stay alive and later detachment is not tracked. This change crashed player builds at startup until a8f618d0c on 22 December. |
| `4905371346` | `LocalizationDataTests.cs` | Partial | Require a localisation call to establish that a key is used.<br>Exclude tests and comments and narrow dynamic key families. Exact literals and known prefixes still approximate actual calls. |
| `4905426376` | `SiegeMissionTests.cs` | Partial | Assert the operations in the selected wave branches.<br>Check healing and a distinct final spawn. The LFS mission was unavailable to confirm the flagship ID. |

## Full catalogue

### 01-app-ui-1

**Updates, hangar and HUD**. A staged update starts one worker. Android shows manual instructions if settings fail to open. Typed deposits go to Storage, and screenshot failures preserve the JPEG attachment.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904969027` | `AndroidUpdateInstaller.cs` | Fixed | Tell the player when Android settings fail to open.<br>Return the Android settings result and show manual directions if it fails. |
| `4904973717` | `BenchmarkRunner.cs` | Fixed | Report a benchmark export failure instead of taking the success exit.<br>Exit with failure on unattended export errors, remove JSON on failed CSV output and display the failure. |
| `4904969030` | `BenchmarkRunner.cs` | Fixed | Restore V-Sync separately for each Editor Game view.<br>Remember V-Sync separately for each Game view. |
| `4904969033` | `BenchmarkRunner.cs` | Fixed | Sample the benchmark flight path from elapsed time.<br>Integrate movement at 120 Hz with midpoint headings from benchmark elapsed time. |
| `4904969037` | `BenchmarkRunner.cs` | Fixed | Do not confirm that all suggestions applied after a setter fails.<br>Report failed suggestions and allow retry without starting another run. |
| `4904969040` | `BenchmarkRunner.cs` | Fixed | Restore the previous render target when screenshot capture fails.<br>Restore the active render target in finally. |
| `4904973728` | `BindingRow.cs` | Fixed | Binding rows keep old menu panels alive for the whole session.<br>Keep panel registrations weakly referenced. |
| `4904969047` | `CarrierShopWindow.cs` | Fixed | Ignore secondary mouse presses on BUY.<br>Ignore non-primary mouse presses on Buy. |
| `4904973732` | `CarrierShopWindow.cs` | Fixed | Clear the keyboard hold when the shop is hidden.<br>Cancel and reset held input on hide or close. |
| `4904969053` | `CarrierShopWindow.cs` | Fixed | Cancel held purchases when the selected offer changes.<br>Cancel the old offer's hold on selection change. |
| `4904973737` | `ChatView.cs` | Fixed | Set the command draft before opening the native keyboard.<br>Seed the draft before the native keyboard opens. |
| `4904973739` | `ChatView.cs` | Fixed | Discard pending slash input while chat is unavailable.<br>Clear pending slash input when chat is unavailable. |
| `4904973741` | `ChatViewVoice.cs` | Fixed | Release the mic only for the pointer that owns the hold.<br>Release microphone holds only for their initiating pointer. |
| `4904973745` | `CheatsCatalog.cs` | Fixed | Reject clicks on cells from the previous category.<br>Check the current entry key before accepting a grid tap. |
| `4904973753` | `CheatsCatalogSave.cs` | Fixed | Use an integer field for exact credit edits.<br>Parse typed credits as a bounded long and display the exact balance. |
| `4904973761` | `ChoicePopup.cs` | Fixed | Close the popup when its panel detaches.<br>Clear the popup and callbacks on detach. |
| `4904973756` | `ChoicePopup.cs` | Fixed | Size the popup to the space available in the host.<br>Limit the list height to the host and scroll shorter lists when needed. |
| `4904973766` | `ChoiceRow.cs` | Fixed | Invalidate an open dropdown when its choices change.<br>Close the old dropdown when choice labels change. |
| `4904973772` | `ClipLibrary.cs` | Fixed | Keep the clip's path consistent if a sidecar rename fails.<br>Preflight sidecar conflicts, track the moved video immediately and refresh on rename errors. |
| `4904973770` | `ClipLibrary.cs` | Fixed | Report sidecar cleanup separately from video deletion.<br>Report incomplete sidecar cleanup separately after video deletion. |
| `4904973776` | `ClipLibrary.cs` | Fixed | Display no duration when the metadata is out of range.<br>Reject nonfinite and out-of-range durations before conversion. |
| `4904973780` | `ClipsView.cs` | Fixed | Deleting a clip with an open rename draft can rename the next clip.<br>Discard rename drafts before refreshing after deletion. |
| `4904973784` | `ClipsView.cs` | Fixed | Destroy the thumbnail texture if reading or decoding throws.<br>Read thumbnail bytes first and dispose textures that never reach the cache. |
| `4904973787` | `ClipsView.cs` | Fixed | Encode the filesystem path before opening it as a URI.<br>Build clip and folder URLs using absolute file URIs. |
| `4904973795` | `CombatView.cs` | Fixed | Replace the broken lock-plate separators.<br>Restore middle-dot separators in the marker strings. |
| `4904978410` | `CombatView.cs` | Fixed | Save the active render target before `Graphics.Blit`.<br>Restore the pre-blit render target and release temporary resources on failure. |
| `4904978415` | `CombatView.cs` | Fixed | Replaced HUD views keep their tinted marker textures.<br>Dispose only generated marker textures on HUD replacement and destruction. |
| `4904973797` | `CombatView.cs` | Fixed | Avoid searching the marker hierarchy for every ship with a pool.<br>Order overlays at creation and on promotion of a locked marker. |
| `4904978419` | `CooldownView.cs` | Fixed | Clear the previous item's flash when the slot changes item.<br>Clear stale cooldown flash state on removal and replacement. |
| `4904973803` | `CrewScreen.cs` | Fixed | Exclude hidden crew actions from the navigation list.<br>Exclude buttons inside the hidden action container. |
| `4904978423` | `CrewScreen.cs` | Fixed | Preserve the inspection camera when the preview ship stays the same.<br>Restart inspection only for a changed preview or an inactive camera. |
| `4904973819` | `DialogueView.cs` | Fixed | Load each one-page message only once.<br>Set message mode before loading the first page. |
| `4904973825` | `DiscordIpc.cs` | Fixed | Retain the latest activity across reconnects.<br>Keep the desired activity available across reconnects. |
| `4904978434` | `DiscordPresence.cs` | Fixed | Cancel pending pipe I/O when Discord Presence is destroyed.<br>Dispose the active pipe during shutdown without joining the worker. |
| `4904973830` | `DiscordPresence.cs` | Fixed | Do not split an emoji when shortening an activity field.<br>Avoid splitting UTF-16 surrogate pairs at the Discord limit. |
| `4904978439` | `DockedMenu.cs` | Fixed | Handle D-pad taps that begin and end within one frame.<br>Handle same-frame D-pad taps independently of held direction. |
| `4904973834` | `DockedMenu.cs` | Fixed | Scroll the selected docked action into view.<br>Scroll the selected docked button into view for directional input. |
| `4904973837` | `DryDockWindow.cs` | Fixed | Highlight the selected blueprint by product ID.<br>Identify blueprint rows by product ID. |
| `4904978444` | `DryDockWindow.cs` | Fixed | Keep the pending status visible while the request is outstanding.<br>Keep pending construction status visible during refresh. |
| `4904978448` | `EndingCredits.cs` | Fixed | Keep the ending visible after a live UI reload.<br>Reattach the live credits layer to the rebuilt root and suppress ordinary menu restoration. |
| `4904973842` | `FfmpegEncoder.cs` | Partial | Start the process deadline before reading output to completion.<br>Drain both redirected streams asynchronously, bound waits and kill the launched process on timeout. Unity's portable Process.Kill() cannot guarantee termination of a wrapper's descendants. |
| `4904973844` | `FfmpegEncoder.cs` | Fixed | Preserve dropped slots at the end of the recording.<br>Pad dropped trailing frame slots using the last available frame. |
| `4904978452` | `FlightHud.cs` | Fixed | Let Start confirm the multiplayer respawn prompt.<br>Leave Start available to the death prompt. |
| `4904978459` | `FlightHud.cs` | Fixed | A crew pilot's status restarts the lock plate peek on every hull change.<br>Strip the percentage and following status for lock identity. |
| `4904978460` | `FlightHudTouch.cs` | Fixed | Do not invoke the action on pointer cancellation.<br>Release capture without invoking an action on cancellation. |
| `4904983218` | `GamePatcher.cs` | Fixed | Launch only one apply worker for a staged update.<br>Track successful worker launch and suppress a second launch on quit. |
| `4904983190` | `GamePatcher.cs` | Fixed | Abort outstanding fetches when the player cancels.<br>Poll and abort manifest and installer requests on cancellation. |
| `4904983192` | `GamePatcher.cs` | Fixed | Skip the staging reserve for an up-to-date install.<br>Only check staging space for an install with actual changes. |
| `4904978468` | `HangarWindow.cs` | Fixed | Make the Storage DEPOSIT button deposit cargo.<br>Route the Storage deposit control to its secondary action. |
| `4904978477` | `HangarWindow.cs` | Fixed | Do not retain the blueprint shortcut after freight refusal.<br>Apply the ingredient shortcut only in the accepted tab-switch continuation. |
| `4904978480` | `HangarWindowActions.cs` | Fixed | Do not use ordinary station trades for typed Storage amounts.<br>Disable typed trading at player marketplaces and guard late commits. |
| `4904978483` | `HangarWindowActions.cs` | Fixed | Ignore secondary mouse presses on trade arrows.<br>Require the primary button before starting a trade hold. |
| `4904978485` | `HangarWindowList.cs` | Fixed | Keep a listing action for cargo that already has an offer.<br>Keep a cargo row when only the player's own offers are visible. |
| `4904978488` | `HangarWindowList.cs` | Fixed | A successful slot drop can swallow the next cargo-row click.<br>Expire drag click suppression after dispatch even when no click follows. |
| `4904973847` | `IssueReportUpload.cs` | Fixed · **Corrected** | Keep the JPG fallback until the SDK screenshot is ready.<br>Attach the fallback JPEG unless the SDK produces a screenshot. **Review.** Temporary texture allocation could still throw before the screenshot fallback handler. Include allocation in the guarded operation so the JPG attachment remains available on failure. |
| `4904978490` | `ItemInfoWindow.cs` | Fixed | Include fitted upgrades in ship comparisons.<br>Include fitted upgrade bonuses on both sides of ship comparisons. |
| `4904978492` | `LensFlareView.cs` | Fixed | Keep the lens flare outside the group that moves for text entry.<br>Align the flare centre and glare with the panel when the HUD moves. |
| `4904978494` | `LoungeChat.cs` | Fixed | Track the small-talk line the visitor actually says.<br>Select from unused eligible spoken lines and restart after exhaustion. |
| `4904978495` | `MainMenu.cs` | Fixed | Keep deferred panel focus out of an open dialog.<br>Guard deferred focus against a changed panel or an active overlay. |
| `4904983225` | `MainMenuCoopLobby.cs` | Fixed | Cancel the pending save selection when closing the co-op picker.<br>Cancel pending save selections on close and rebuild and verify picker mode before loading. |

### 02-app-ui-2

**Menus and mod editing**. Cancelling a trust prompt finishes the pending join. Graphics changes prompt before leaving the page, and mod editing distinguishes a failed save from an empty undo history.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904983229` | `MainMenuDebug.cs` | Fixed | Preserve staged graphics changes when opening Debug.<br>Prompt before leaving staged graphics for Debug. |
| `4904983237` | `MainMenuMovie.cs` | Fixed | Release marker callbacks when rebuilding the station grid.<br>Clear the station callbacks with each rebuilt grid and retain system and summary callbacks. |
| `4904978499` | `MainMenuMultiplayer.cs` | Fixed | Resolve the pending join when the player cancels the trust prompt.<br>Cancel and Back now refuse the join, exit the connection loop and restore menu status. |
| `4904983242` | `MainMenuMultiplayer.cs` | Fixed | Let the player leave the local identity briefing.<br>Share local identity cancellation between the form and briefing, clearing page state. |
| `4904983249` | `MainMenuNewGame.cs` | Fixed | Do not change shared settings before the player confirms their pilot.<br>Delay session initialization, persistent options and database load until identity is confirmed. |
| `4904983253` | `MainMenuNewGame.cs` | Fixed | Clear the previous mod selection when starting at a mission.<br>Clear DLC and mod campaign selections at the debug mission entry point. |
| `4904983257` | `MainMenuOptions.cs` | Fixed | Restore the standard labels after closing an access prompt.<br>Restore standard dialog captions after both access prompts. |
| `4904983265` | `MainMenuSaves.cs` | Fixed · **Corrected** | Release the save-selection lock when the list is rebuilt.<br>Cancel delayed slot actions on rebuild, panel close and UI reload. **Review.** Delayed slot callbacks could run against a different picker mode and conflicted with the same callbacks in pack 01. Match the panel and mode guards in pack 01 while keeping this pack's rebuild cancellation. |
| `4904983267` | `MainMenuSaves.cs` | Fixed | Mark the save-folder warning as shown only after it appears.<br>Mark unreachable-folder notice shown only after display. |
| `4904983272` | `MainMenuServerBrowser.cs` | Fixed | Refresh server rows when the menu language changes.<br>Include language in server row cache key. |
| `4904983276` | `MainMenuSetup.cs` | Fixed | A UI reload while Options is open leaves `openPanel` pointing at the old panel.<br>Drop detached panel and end open Options staging on reload. |
| `4904983279` | `MainMenuUpdate.cs` | Fixed | Remove Cancel once the Windows installer hand-off starts.<br>Hide cancellation and block Back at Windows installer handoff. |
| `4904978505` | `MiningView.cs` | Fixed | Preserve elapsed drill frames and the fractional remainder.<br>Advance all elapsed drill frames and keep the fraction. |
| `4904978511` | `MissileWarningView.cs` | Fixed | Release the audio resources when the HUD reloads.<br>Release both generated audio objects on reload and destruction. |
| `4904978516` | `MissileWarningView.cs` | Fixed | Invalidate the boost hint when the language changes.<br>Invalidate the existing hint cache when HUD translations refresh. |
| `4904983285` | `ModBrowser.cs` | Fixed | Restore the installed preview after leaving Mod Packs.<br>Restore installed preview display after online mode. |
| `4904983289` | `ModBrowserPacks.cs` | Fixed | Open the selected pack member even when a pack search is active.<br>Clear the pack query before showing its member. |
| `4904983291` | `ModBrowserPacks.cs` | Fixed | Restore the Install Pack button's display.<br>Restore the install action when showing a pack. |
| `4904983292` | `ModBuilderMcp.cs` | Fixed | Cancel pending tool continuations when MCP stops.<br>Drain waiting calls, run timeout cleanup and fail them when stopping. |
| `4904983296` | `ModBuilderMcp.cs` | Fixed | Denial of Service<br>Check headers before reading payloads and grow the buffer as data arrives. Test covers header rejection offline. |
| `4904983298` | `ModBuilderMcp.cs` | Fixed | Do not start queued edits after returning a timeout.<br>Serialize timeout cancellation with completion and discard expired jobs before execution. |
| `4904983300` | `ModBuilderMcpContent.cs` | Fixed | Authorization Bypass<br>Request removal permission specifically for replacing an existing project. |
| `4904983305` | `ModBuilderMcpMovie.cs` | Fixed | Validate all clip settings before applying any of them.<br>Validate all requested clip settings before mutating any. |
| `4904983309` | `ModBuilderMcpMovie.cs` | Fixed | Report an interrupted take as stopped, not complete.<br>Check the last take clock and live state before reporting completion. |
| `4904983316` | `ModBuilderMcpRaces.cs` | Fixed | Reject colour components outside 0..1.<br>Enforce inclusive RGB bounds for all numeric channels. |
| `4904894347` | `ModBuilderMcpTools.cs` | Fixed | Validate root rule files using the normalised path.<br>Use the project path normalization for all special file checks. |
| `4904889821` | `ModBuilderMcpTools.cs` | Fixed | Return event-graph warnings from `validate`.<br>Report graph warnings separately from errors. |
| `4904894349` | `ModBuilderMcpTools.cs` | Fixed | Include advanced economy errors in the validation result.<br>Compute validation outcome and count from the complete error array. |
| `4904894352` | `ModBuilderMcpTools.cs` | Fixed | Report when the advanced economy editor cannot open.<br>Select the advanced economy kind normally and propagate configuration read errors. |
| `4904894351` | `ModBuilderMcpTools.cs` | Fixed | Honour `maxWidth` for clean builder screenshots.<br>Pass clamped maxWidth through clean capture. |
| `4904894357` | `ModBuilderMcpVision.cs` | Fixed | Propagate save failures from the MCP edit handlers.<br>Fail edited hardpoint, screen and marker requests on a deferred save. |
| `4904889823` | `ModBuilderMcpVision.cs` | Fixed | Complete `test_fly` when the hangar rejects take-off.<br>Expose project launch rejection to the waiting test flight call. |
| `4904889828` | `ModBuilderMcpVision.cs` | Fixed | Resolve all requested inputs before starting a hold.<br>Resolve all requested holds before starting any. |
| `4904889834` | `ModBuilderProjects.cs` | Fixed | Keep metadata dirty until the save succeeds.<br>Keep edits dirty on save errors and stop selection, open, export and close paths on failure. |
| `4904889837` | `ModBuilderProjects.cs` | Fixed | Release obsolete project icon textures.<br>Keep one texture per full path, destroying stale or deleted icons. |
| `4904889844` | `ModBuilderProjects.cs` | Fixed | Allow projects that contain only infrastructure rules to export.<br>Include races, NPC ships, kits and standalone rule configurations without counting the empty ships list every project saves. |
| `4904889852` | `ModBuilderProjects.cs` | Fixed | Keep the current selection if replacement fails.<br>Reload projects and restore selection on failed copy. |
| `4904889858` | `ModBuilderProjects.cs` | Fixed | Declined archive replacement leaves the picked copy on disk.<br>Pass decline cleanup through the replacement dialog. |
| `4904889861` | `ModBuilderScreen.cs` | Fixed | Use the Options leave prompt on backdrop clicks.<br>Use the Options back path on backdrop press. |
| `4904889866` | `ModBuilderScreen.cs` | Fixed | Do not add mod dependencies when filtering stock rules.<br>Disable dependency registration for both filter pickers. |
| `4904889871` | `ModBuilderScreen.cs` | Fixed | Apply the stock-limit checks to individual edits.<br>Validate stock bounds before assigning a field and restore the prior value on rejection. |
| `4904889875` | `ModBuilderScreen.cs` | Fixed | Reload the infrastructure rules after a successful save retry.<br>Queue the infrastructure reload even when saving needs a retry. |
| `4904894358` | `ModBuilderScreenAi.cs` | Fixed | Distinguish a failed save from empty undo history.<br>Distinguish save failure from empty history in undo and redo. |
| `4904889881` | `ModBuilderScreenConditions.cs` | Fixed | Update the condition buttons when the expression changes.<br>Update condition buttons after every edit, including unchecked fields. |
| `4904889884` | `ModBuilderScreenFlight.cs` | Partial | A ship cannot override a mod-wide rule with the stock value.<br>Ship controls inherit the current project flight rules over defaults. Other active mods and ship-class defaults are not reconstructed in the editor. |
| `4904889902` | `ModBuilderScreenOptimize.cs` | Fixed | Show optimisation errors when no file gets smaller.<br>Include file errors even when nothing shrank. |
| `4904889905` | `ModBuilderScreenOptimize.cs` | Fixed | Refresh only the Optimise modal when the job finishes.<br>Only redraw a still attached optimization modal. |
| `4904894361` | `ModBuilderSpaceView.cs` | Fixed | End viewport drags when pointer capture is lost.<br>Share drag cleanup across release, cancellation and lost capture. |
| `4904894363` | `ModBuilderSpaceView.cs` | Fixed | Block undo and redo during an orbit drag.<br>Include orbit edits in the drag state. |
| `4904894368` | `ModBuilderSpaceView.cs` | Fixed | Stop play tests and orbit changes when saving fails.<br>Gate play, ship changes and station reloads on a successful save. |
| `4904894371` | `ModBuilderSpaceView.cs` | Fixed | Orbit rebuilds can start before a station edit is saved.<br>Defer orbit callbacks until a reload started after the edit. |
| `4904894375` | `ModBuilderSpaceView.cs` | Fixed | Check rotation length before building the docking fields.<br>Normalize malformed rotation triples while retaining available numeric axes. |
| `4904894381` | `ModBuilderSpaceViewAi.cs` | Fixed | Reject non-weapon items before changing the range selection.<br>Reject non-weapon overrides before changing the range selection. |
| `4904889909` | `ModBuilderSpaceViewAi.cs` | Fixed | Keep the default camera pose when resetting the weapon range.<br>Reset by starting the range without restoring its old camera. |
| `4904894379` | `ModBuilderSpaceViewAi.cs` | Fixed | Report when the selected station's orbit cannot load.<br>Return a diagnostic for a selected station that has not loaded. |
| `4904894384` | `ModBuilderSpaceViewAi.cs` | Fixed | Report range start failure when no gun was created.<br>Require a live range gun for firing status and success. |
| `4904894388` | `ModBuilderSpaceViewFx.cs` | Fixed | Keep the sprite controls available for an empty list.<br>Handle an empty sprite array in the label. |
| `4904894392` | `ModBuilderSpaceViewFx.cs` | Fixed | Preserve earlier colour edits.<br>Read the latest normalized channels for each colour change. |
| `4904894398` | `ModBuilderSpaceViewFx.cs` | Fixed | Parent the fallback drone to the range root.<br>Parent the fallback drone to the range root. |
| `4904894405` | `ModBuilderSpaceViewNpc.cs` | Fixed | Use a recognisable label for row removal.<br>Repair NPC, ship and scanner UI glyphs. Preserve intentional replacement-character detection in text readers. |
| `4904894410` | `ModBuilderSpaceViewNpc.cs` | Fixed | Create the docking section even without an initialiser.<br>Create enabled sections even without an initializer. |
| `4904894414` | `ModBuilderSpaceViewNpc.cs` | Fixed | Reject docking-pad placement on non-capital ships.<br>Reset stale dock placement on non-capitals and reject it at insertion. |
| `4904894401` | `ModBuilderSpaceViewNpc.cs` | Fixed | Keep the range fields in sync with the stored range.<br>Update the maximum field and backing value when raising the minimum. |
| `4904894421` | `ModBuilderSpaceViewOrbit.cs` | Fixed | Restore orbit selection by handle identity.<br>Restore selection by orbit key after rebuilding the list. |
| `4904894430` | `ModBuilderViewAi.cs` | Fixed | Implement kit selection in the hangar hook.<br>Select a kit, first part and preview as in the list. |
| `4904894433` | `ModBuilderViewAi.cs` | Fixed | Do not report a slot edit that the loadout cannot store.<br>Reject gaps in compact loadouts in both editor and tool. |
| `4904894437` | `ModBuilderViewAi.cs` | Fixed | Keep docking and engine hardpoint tags distinct.<br>Share the docking tag mapping with preview and keep engine numbering independent. |
| `4904894428` | `ModBuilderViewAi.cs` | Fixed | Validate the tab before changing the selected ship.<br>Check tab validity before selecting the ship. |
| `4904898843` | `ModBuilderViewAudio.cs` | Fixed | Stop the preview when the picker closes, even if its row is hidden.<br>Keep picker playback ownership when its visible controls change. |
| `4904898847` | `ModBuilderViewAudio.cs` | Fixed | Clear the preview state when the current file cannot be played.<br>Clear failed audio previews and ignore callbacks for other paths. |
| `4904898850` | `ModBuilderViewBlueprints.cs` | Fixed | Preserve fractional coordinates when editing the derelict position.<br>Round-trip coordinates with invariant float formatting. |
| `4904898853` | `ModBuilderViewCharacters.cs` | Fixed | Speakers that share a name cannot all be replaced.<br>Show each repeated speaker with its index and retain unique names. |

### 03-app-ui-3

**Builder, movie mode and options**. Automatic layout runs on first import. Movie tracks remove only the objects they spawned. Numeric fields reject incomplete entries.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904898858` | `ModBuilderViewFrame.cs` | Fixed | Do not regenerate hardpoints after the user deletes the last one.<br>Only auto-layout ships flagged for first import. |
| `4904898865` | `ModBuilderViewFrame.cs` | Fixed | Handle a failed icon write before publishing the new icon.<br>Destroy failed icons, report save errors and mark dirty before returning. |
| `4904894439` | `ModBuilderViewFrame.cs` | Fixed | Disable hardpoint shortcuts outside the Hardpoints tab.<br>Gate ship mount shortcuts on the hardpoint tab. |
| `4904898871` | `ModBuilderViewFrame.cs` | Fixed | Keep one pointer in charge of a hardpoint drag.<br>Track the captured pointer and its coordinates, ending its drag on capture loss or pinch. |
| `4904898876` | `ModBuilderViewInteriors.cs` | Fixed | Keep the previous camera orbit out of a different room.<br>Skip saving the previous view into a new room. |
| `4904898881` | `ModBuilderViewInteriors.cs` | Fixed | Release the runtime materials created for marker balls.<br>Share a material with per-marker colour overrides and release it on disposal. |
| `4904898884` | `ModBuilderViewItems.cs` | Fixed | Refresh the cinematic preview when its inputs change.<br>Refresh the sample and slider range after cinematic edits. |
| `4904894444` | `ModBuilderViewItems.cs` | Fixed | Keep the original ship when deferring a fit.<br>Cancel deferred fitting if the ship or item changed. |
| `4904889917` | `ModBuilderViewKinds.cs` | Fixed | Refresh the turntable when returning directly to Skins.<br>Reapply the preview across direct turntable kind switches. |
| `4904898891` | `ModBuilderViewKits.cs` | Fixed | Disable hull editing when the selected kit has no preview ship.<br>Disconnect the gizmo and gate editing without a matching kit ship. |
| `4904898895` | `ModBuilderViewKits.cs` | Fixed | Refresh the preview after removing the selected kit.<br>Reapply the preview after kit removal. |
| `4904898898` | `ModBuilderViewKits.cs` | Fixed | Rename the slot only on ships that use this kit.<br>Scope slot renames to users of this kit. |
| `4904898903` | `ModBuilderViewKits.cs` | Fixed | Remove default part references only from ships that use this kit.<br>Only clear removed defaults on ships using this kit. |
| `4904898906` | `ModBuilderViewMore.cs` | Fixed | Refresh the Vossk-only toggle after each click.<br>Rebuild the Vossk toggle after changes. |
| `4904898913` | `ModBuilderViewPages.cs` | Fixed | Use file scale only from the current model revision.<br>Hide scale during pending reloads and require a matching preview. |
| `4904898918` | `ModBuilderViewPages.cs` | Fixed | Replace the broken glyphs in the ship editor.<br>Restore degrees, separator and remove glyphs. The scan covers the assigned editor page. |
| `4904898923` | `ModBuilderViewPages.cs` | Fixed | Preserve empty slots in the test loadout.<br>Present the compact loadout as ordered items and reject gaps in tool requests. |
| `4904898933` | `ModBuilderViewPages.cs` | Fixed | Commit a bulk fit once.<br>Build all fitted slots before one commit and refresh. |
| `4904898938` | `ModBuilderViewQuestFields.cs` | Fixed | Open the custom condition field when the user selects Custom.<br>Keep Custom selected for this quest until a condition is entered. |
| `4904898946` | `ModBuilderViewQuestFields.cs` | Fixed | Refresh “Only once” after it changes.<br>Rebuild after toggling once. |
| `4904898958` | `ModBuilderViewQuestFields.cs` | Fixed | Use the current pilot bounds when saving either field.<br>Update both bounds before rebuilding. |
| `4904898967` | `ModBuilderViewQuestFields.cs` | Fixed | Failed saves can still start the older mission version.<br>Stop both mission launch paths on save failure. |
| `4904898974` | `ModBuilderViewQuestGraph.cs` | Fixed | Refresh “It gives” when a text edit changes the value.<br>Refresh the result preview on value text edits. |
| `4904898979` | `ModBuilderViewQuestGraph.cs` | Fixed | Remove the staged graph if the import is cancelled.<br>Write the staged graph only when adding it as-is. |
| `4904898984` | `ModBuilderViewQuests.cs` | Fixed | Rebuild these controls after each toggle.<br>Rebuild completion and setting controls after changes. |
| `4904898989` | `ModBuilderViewQuests.cs` | Fixed | Check the range before converting a number to `long`.<br>Use an exclusive upper bound before long conversion. |
| `4904894447` | `ModBuilderViewShipsPanel.cs` | Fixed | Keep ship model files that kit parts still use.<br>Route old model cleanup through the shared reference check. |
| `4904898994` | `ModBuilderViewShipsPanel.cs` | Fixed | Bind the pending test flight to the selected ship.<br>Cancel the delayed launch on selection or context changes. |
| `4904889918` | `ModelViewer.cs` | Fixed | Bound the number of angles before allocating the contact sheet.<br>Reject more than twelve angles before allocation. Rendering itself requires graphics. |
| `4904889926` | `ModelViewer.cs` | Fixed | Restore the active render texture if readback fails.<br>Restore the active texture even when readback throws. |
| `4904903645` | `MovieEffects.cs` | Fixed | Preserve omitted look settings when adding shake.<br>Fill gaps from the current look before adding shake. |
| `4904903647` | `MovieMode.cs` | Fixed | Report when a take starts without the requested recording.<br>Reject unavailable or busy recording and return an error on unrecorded external playback. |
| `4904903651` | `MovieMode.cs` | Fixed | Bind discard confirmation to the requested movie.<br>Key discard confirmation by requested action and clear it on edits or clean rebuild. |
| `4904903654` | `MovieModeEditing.cs` | Fixed | Apply the new movie's effects when opening it.<br>Apply effects on opening and history changes. |
| `4904903655` | `MovieModeEditing.cs` | Fixed | Reject non-finite values before editing the timeline.<br>Reject nonfinite timeline edits before mutation. |
| `4904903657` | `MovieModeLanes.cs` | Fixed | Avoid scanning every earlier marker on each rebuild.<br>Bucket marker times per lane and stop counting at three neighbours. |
| `4904903658` | `MovieModeObjects.cs` | Fixed | Remove only the scene object that the track spawned.<br>Check for existing objects and remove only a recorded spawn instance. |
| `4904903659` | `MovieModeObjects.cs` | Fixed | Make the first object key and its track one edit.<br>Avoid duplicate history entries and empty tracks on early return. |
| `4904903664` | `MovieModeObjects.cs` | Fixed | Place NPC orders on the actor's Events lane.<br>Resolve the NPC actor before scanning other command words. |
| `4904903667` | `MovieModePicks.cs` | Fixed | Undo the frame-rate change with the marker retiming.<br>Store frame rate with undo and redo snapshots. |
| `4904903674` | `MultiplayerWindow.cs` | Fixed | Defer Squad rebuilds until the pointer is released.<br>Hold squad refresh while input is busy. |
| `4904903671` | `MultiplayerWindow.cs` | Fixed | Remove the modal backdrop with the window.<br>Remove the scrim on teardown and rebuild. |
| `4904903680` | `MultiplayerWindow.cs` | Fixed | Clear the pending command status when the answer window expires.<br>Expire pending status and give squad join the same deadline. |
| `4904903684` | `MultiplayerWindowCareer.cs` | Fixed | Preserve the saved motto when the field has not changed.<br>Fall back to the current motto when untouched. |
| `4904903685` | `MultiplayerWindowOrbitProjects.cs` | Fixed | Reset the amount when a rebuild replaces the selected material.<br>Clear units when switching away from an unavailable material. |
| `4904903687` | `MultiplayerWindowSquadTrade.cs` | Fixed | Reject invalid credit amounts instead of removing characters.<br>Parse the entire trimmed amount or ignore invalid edits. |
| `4904903690` | `MultiplayerWindowTabs.cs` | Fixed | Require a separate confirmation for disbanding a faction.<br>Separate leave and disband confirmation keys. |
| `4904903692` | `MultiplayerWindowTabs.cs` | Fixed | Read the Void fighters option when the player clicks.<br>Read the current Void setting when sending. |
| `4904903701` | `MultiplayerWindowTabs.cs` | Fixed | Use the current reason and duration for moderation commands.<br>Read moderation duration and reason when clicked. |
| `4904903694` | `MultiplayerWindowTabs.cs` | Fixed | Sensitive Data Exposure<br>Mask the token and clear the displayed field immediately after submission. |
| `4904903703` | `OptionControl.cs` | Fixed | Keep Escape inside the numeric editor.<br>Suppress builder shortcuts during numeric editing and on its closing frame. |
| `4904903705` | `OptionControl.cs` | Fixed | Convert typed percentages even when the minimum displays “Off”.<br>Explicitly convert three percentage sliders from displayed units. |
| `4904903709` | `OptionControl.cs` | Fixed | Give Backspace one action in the pause menu.<br>Reserve Backspace for reset in pause options. |
| `4904903711` | `OptionsCatalogSpeedrun.cs` | Fixed | Report an inaccessible runs folder.<br>Catch folder creation errors, show the reason on the row and stop before opening. |
| `4904903713` | `OptionsOrganization.cs` | Fixed | Place A-Life simulation in Missions and simulation.<br>Assign the activity toggle to Missions under Game Rules. |
| `4904908589` | `OriginalSetupView.cs` | Fixed | An abandoned HD-pack copy stays on disk.<br>Release abandoned import or cache copies and transfer ownership on install. |
| `4904903714` | `PauseMenuInput.cs` | Fixed | Back leaves Debug while a choice drop-down is open.<br>Close the choice popup before backing out of Debug. |
| `4904908595` | `PauseMenuPages.cs` | Fixed | Revalidate the pause selection before indexing the options list.<br>Check for empty navigation and clamp selection before access. |
| `4904903722` | `PauseMenuWasteSorting.cs` | Fixed | Detach Options when the pause menu closes.<br>Detach the options root on direct close. |
| `4904908607` | `PhotoMode.cs` | Fixed | Ending a multiplayer session during Action Freeze leaves two global overrides set.<br>Exit active photo mode on pause host destruction. |
| `4904908611` | `PhotoMode.cs` | Fixed | Store fling velocity rather than pointer displacement.<br>Store fling displacement per original frame. |
| `4904908620` | `PhotoMode.cs` | Fixed | Roll back the MediaStore entry if the image write fails.<br>Close the stream in finally and roll back failed MediaStore writes. |
| `4904908600` | `PhotoMode.cs` | Fixed | Reset the orbit gesture when Action Freeze opens.<br>Reset drag, travel and pinch state on entry. |
| `4904908616` | `PhotoMode.cs` | Fixed | Try the app folder when MediaStore returns no URI.<br>Route a null insert to fallback storage. |
| `4904908625` | `PhotoMode.cs` | Fixed | Return `null` if the last storage attempt fails.<br>Log final storage failures and return null. |
| `4904903726` | `PhotoTools.cs` | Fixed | Preserve long exposures when the user confirms an unchanged value.<br>Seed the shutter editor with its numeric setting across the entire range. |
| `4904908632` | `PhotoTools.cs` | Fixed | Let H or Y restore the overlay while settings are open.<br>Close the settings panel before hiding the overlay. |
| `4904908634` | `PhotoTools.cs` | Fixed | Keep settings touches out of camera pinch gestures.<br>Ignore UI-origin touch slots in orbit and free camera gestures. |
| `4904908663` | `PhotoTools.cs` | Fixed | Avoid allocating a full `Color[]` for a large crop.<br>Copy matching formats through native rows with a one-row fallback. Cap supersampling at 128 Mi pixels while keeping the existing 4K x4 case. |
| `4904908667` | `PhotoTools.cs` | Fixed | Give each screenshot a unique filename.<br>Add milliseconds and a GUID to screenshot names. |
| `4904908630` | `PhotoTools.cs` | Fixed | Keep an explicit Off setting when Action Freeze reopens.<br>Record explicit shutter edits until reset to preserve Off. |
| `4904908637` | `PhotoTools.cs` | Fixed | Destroy the effect components before the profile.<br>Destroy runtime effect components before the profile. |
| `4904908657` | `PhotoTools.cs` | Fixed | Do not restore an expired screenshot notice.<br>Restore only notices whose timers remain live. |
| `4904908674` | `PilotCardView.cs` | Fixed | Escape may not close the card after a mouse opening.<br>Dismiss the card before its parent and close it during parent teardown. |
| `4904903729` | `QuestGraphView.cs` | Fixed | Shared value inputs can make the cycle check run for an exponential number of calls.<br>Visit shared inputs once per query and retain the depth guard. Test counts visits instead of timing. |
| `4904898997` | `QuestGraphView.cs` | Fixed | Finalise position changes before clearing the drag state.<br>Notify edits once from drag finalization including capture loss. |

### 04-app-ui-4

**Saves, map and stations**. A failed delete resets the hold gesture. Panning releases the map selection, station policies separate live values from edits, and earned medal rewards pay out before control returns.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904880683` | `SaveSlotRow.cs` | Fixed | Keep the save row usable after a failed delete.<br>Return deletion success, reset a failed hold and suppress its release click while reporting the error. |
| `4904923840` | `ScreenRecorder.cs` | Fixed | Calculate the duration after the fallback frame.<br>Calculate duration after fallback frame and readbacks. |
| `4904880688` | `ScrollBars.cs` | Fixed | Leave room for the scrollbar thumb to move.<br>Cap the thumb at three quarters of the track. |
| `4904880693` | `SettingsConfirm.cs` | Fixed | Close the settings prompt when its overlay detaches.<br>Release the modal on detach and unregister navigation on the original tree without recursive removal. |
| `4904880694` | `ShipCustomizePanel.cs` | Fixed | Restart the repeat timer when the direction changes.<br>Reset repeat delay on show or effective direction change. |
| `4904880695` | `ShipPreview.cs` | Fixed | Calculate fling speed from elapsed drag time.<br>Normalize drag velocity using event timestamps. |
| `4904880697` | `SpatialNav.cs` | Fixed | Rank candidates against the nearest row, not a running estimate.<br>Find the nearest eligible row before ranking cross distances. |
| `4904923844` | `SquadView.cs` | Fixed | Accept can apply a trade request that replaced the one under the press.<br>Bind pointer activation to the request displayed at press time. |
| `4904923847` | `StarMap.cs` | Fixed | Keep the original sun material if the glow texture cannot be created.<br>Keep the source material on allocation failure and guard subsequent blits. |
| `4904923849` | `StarMap.cs` | Fixed | Apply the velocity decay to the distance travelled.<br>Integrate exponential decay over the elapsed frame interval. |
| `4904885520` | `StarMapInput.cs` | Fixed | Clear the centred state when keyboard or stick input pans the map.<br>Clear the centred selection during manual pan. |
| `4904885524` | `StarMapOverlay.cs` | Fixed | Preserve the rebuilt Valkyrie home icon during the overlay update.<br>Retain the rebuilt home icon during ownership updates. |
| `4904923857` | `StarMapOverlay.cs` | Fixed | Keep the gate pulse off the system during its reveal.<br>Skip pulse lines into a system under reveal. |
| `4904885535` | `StarMapScene.cs` | Fixed | Dispose of the lit materials derived from retired mod materials.<br>Remove and destroy lit derivatives when retiring mod materials. |
| `4904885531` | `StarMapScene.cs` | Fixed | Refresh the galaxy bounds after a builder move.<br>Recalculate overview bounds on builder drag completion. |
| `4904923861` | `StartupSplash.cs` | Fixed | Do not leave MainMenu waiting on an optional logo read.<br>Treat optional logo IO and decoder failures as a skipped image. |
| `4904923866` | `StartupSplash.cs` | Fixed | Dispose of the texture created for the fallback logo.<br>Release failed texture allocations and destroy only the owned logo on teardown. |
| `4904885537` | `StationManagementWindow.Controls.cs` | Fixed | Compute duplicate item ordinals once per name.<br>Compute duplicate ordinals once per name group. |
| `4904885541` | `StationManagementWindow.Controls.cs` | Fixed | Update the page number and directory choices together.<br>Render the current catalogue page and request relative to that page. |
| `4904885558` | `StationManagementWindow.Governance.cs` | Fixed | Preserve edits made after a broadcast is submitted.<br>Check station and draft against the submitted text before clearing. |
| `4904885563` | `StationManagementWindow.Jumpgates.cs` | Fixed | Refresh the gate access selector when there is no unsaved edit.<br>Track the last policy separately and show live policy alongside pending edits. |
| `4904885565` | `StationManagementWindow.Placement.cs` | Fixed | Include the preview selectors in gamepad navigation.<br>Include rotation, camera and preview fields in controller navigation. |
| `4904885570` | `StationManagementWindow.Placement.cs` | Fixed | Wait for the submitted defence plan, not any orbit change.<br>Confirm a defence plan against the submitted station, kind, preset, offset and rotation in both reply and polling paths. |
| `4904885572` | `StationManagementWindow.Placement.cs` | Fixed | Restore Save when a pan ends after a rejected request.<br>Revalidate the order button after pan or capture loss. |
| `4904885542` | `StationManagementWindow.cs` | Fixed | Refresh build locations while the model preview is open.<br>Consume planner refresh requests when the preview is idle. |
| `4904885543` | `StationManagementWindow.cs` | Fixed | Revalidate the open editor when construction permission changes.<br>Rebuild the editor on permission refresh and leave it on station change. |
| `4904885548` | `StationManagementWindow.cs` | Fixed | Clear feedback when the window closes.<br>Clear feedback and expiry on close. |
| `4904880700` | `StationMenu.cs` | Fixed | Do not open Missions while the hangar is waiting for a shipment decision.<br>Stop the shared mission entry point if the hangar or dialog remains open. |
| `4904880701` | `StationMenuDockingChecks.cs` | Fixed | Pay all earned medal rewards before returning control to the player.<br>Pay the entire improved set before displaying queued grade and reward data. |
| `4904880705` | `StationMenuInput.cs` | Fixed | Keep system-menu navigation active when a squad invitation arrives.<br>Keep navigation with the system menu unless a popup button has focus. |
| `4904880710` | `StationMenuInspect.cs` | Fixed | The orbit ignores the finger still on the screen after a pinch.<br>Follow the remaining pressed contact after pinch. |
| `4904880726` | `StationMenuInspect.cs` | Fixed | Use release velocity, not the last frame's displacement, for the orbit fling.<br>Normalize inspect fling by elapsed original frames. |
| `4904880707` | `StationMenuInspect.cs` | Fixed | Clear drag momentum when a pinch starts.<br>Clear inspect momentum on pinch. |
| `4904880729` | `StationMenuLayout.cs` | Fixed | Refresh the Kaamo emblem when the purchase succeeds.<br>Refresh station graphics after purchase. |
| `4904880733` | `StationMenuScreens.cs` | Fixed | Check the story refusal before writing travel state.<br>Check story restrictions before writing route settings. |
| `4904880737` | `StationMenuScreens.cs` | Fixed | Close the system menu before handling Back in the window beneath it.<br>Handle system-menu Back before underlying windows. |
| `4904880742` | `StationMenuSystemMenu.cs` | Fixed | Stop opening the menu if the hangar refuses to close.<br>Check hangar closure before enabling menu effects. |
| `4904923871` | `StationMenuTicker.cs` | Fixed | The ticker loses drag support after a UI reload that rebuilds the strip.<br>Hook each replacement ticker strip and reset capture state. |
| `4904923878` | `StatusWindow.cs` | Fixed | Keep the selected medal and its hint in sync across tabs.<br>Restore the selected medal hint on return. |
| `4904880747` | `TextIcons.cs` | Fixed | Destroy the atlas if composition fails.<br>Release the partial atlas on failure and always release source cells. |
| `4904880753` | `TextMarquee.cs` | Fixed | Invalidate the measured width when the font size changes.<br>Include resolved font size in the measurement cache. |
| `4904880758` | `TextMarquee.cs` | Fixed | Advance the marquee by elapsed time.<br>Use elapsed unscaled time capped at 250 ms and zero on layout. |
| `4904885577` | `TextReveal.cs` | Fixed | Preserve literal comparison signs in dialogue.<br>Only interpret letter-only angle brackets as actions. |
| `4904885579` | `TextReveal.cs` | Fixed | Keep each Unicode character together during the reveal.<br>Reveal a text element as one timed unit including surrogate pairs. |
| `4904885582` | `TouchControls.cs` | Fixed | Notify the camera when its button loses capture.<br>Cancel held controls on lost capture and clear ownership before release. |
| `4904885585` | `TouchControls.cs` | Fixed | Do not count a cancelled stick press as a tap.<br>Suppress tap recognition on cancellation. |
| `4904885589` | `TouchControls.cs` | Fixed | Clear the fire-press timestamp when resetting autofire.<br>Clear the double-press timestamp on reset and leaving full controls. |
| `4904885596` | `TouchControlsFreeFlight.cs` | Fixed | Boost can take presses meant for down at the lowest stick position.<br>Shift overlapping boost positions clear of the free-flight column. |
| `4904885601` | `TouchControlsFreeFlight.cs` | Fixed | Clear the empty-screen aim when free look starts.<br>End aim on free look without removing the orbit gesture. |
| `4904885606` | `TwoFingerTouch.cs` | Fixed | Reset the pinch baseline when the selected contacts change.<br>Reset pinch deltas when either touch ID changes. |
| `4904880763` | `UiImageSlots.cs` | Fixed | Include the sprite layout in the atlas cache key.<br>Include sprite names and glyph rectangles in the hashed stamp. |
| `4904885608` | `UiImageSlots.cs` | Fixed | Scene-load handlers accumulate across Play sessions.<br>Replace the anonymous scene hook with idempotent registration. |
| `4904885613` | `UiImageSlots.cs` | Fixed | Destroy the temporary texture when icon loading fails.<br>Read before allocation, free failed decodes and release the encoded atlas in finally. |
| `4904885619` | `UiImageSlots.cs` | Fixed | Regenerate a cached image if it cannot be decoded.<br>Validate PNG boundaries and retry generated slots once after decode failure. |

### 05-core

**Simulation and patching**. Approach timing accounts for waits. Shrinking hazard layers emit exits. Patch retries handle empty directories blocking files, and publishing rechecks chunks before compression.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904996064` | `ChorusDogfight.cs` | Fixed | Exclude the approach cooldown from the approach timer.<br>Exclude the remaining wait from each approach step. |
| `4904996073` | `CollisionVolume.cs` | Fixed | Project the sphere centre onto the surface.<br>Use a deterministic up vector at the sphere centre. |
| `4904996089` | `CruiseEncounters.cs` | Fixed | Count only time after the cooldown expires.<br>Only accumulate elapsed time beyond both the cooldown and initial cruise delay. |
| `4905033146` | `CruiseEncounters.cs` | Fixed | Use a wider total for encounter weights.<br>Sum weights in long and select with a double cursor. |
| `4905033148` | `Debuffs.cs` | Fixed | Clear accumulated tick time as soon as the last damage stack expires.<br>Drop tick remainder when the final stack expires. |
| `4904996095` | `Es2Aim.cs` | Fixed | Intercept time loses precision when projectile and target speeds are close.<br>Compute the quadratic roots using a cancellation-resistant intermediate and its reciprocal relation. |
| `4905033154` | `Hazards.cs` | Fixed | Keep frost buildup accrued after the freeze threshold.<br>Retain the remainder modulo the frost period. |
| `4904996098` | `Hitpoints.cs` | Fixed | End EMP disablement at the recovery deadline.<br>Finish EMP recovery at its time deadline and update the old late-recovery assertion. |
| `4905033159` | `HudMessageQueue.cs` | Fixed | Repeated warnings can be dropped at expiry.<br>Expire current messages before normal duplicate and capacity checks. |
| `4904996102` | `Maneuver.cs` | Fixed | Integrate the dodge over the active part of each frame.<br>Integrate the linear falloff over the active interval and update expected travel. |
| `4905033194` | `MiningGame.cs` | Fixed | Preserve the previous inside state across layer changes.<br>Compare against the prior inside state and emit the exit on layer shrink. |
| `4905033196` | `MiningGame.cs` | Fixed | Sample the next drift delay, not the elapsed timer.<br>Correct the description of the elapsed drift timer while retaining the original rolls. |
| `4905033202` | `MiningGame.cs` | Fixed | Limit ore payment to the remaining layer time.<br>Pay each layer for its own span and carry excess time forward at the boundary. |
| `4904996104` | `NpcDevice.cs` | Fixed | Count mines due before the run ends.<br>Count all interval deadlines strictly before the run ends. |
| `4904996107` | `NpcDevice.cs` | Fixed | Re-arming a flash grenade replaces its pending flash.<br>Keep pending flashes from rearming until delivery. |
| `4904996114` | `PatchInstall.cs` | Fixed · **Corrected** | Handle file and directory transitions before moving staged files.<br>Remove obsolete files and empty blocking directories before moves and refuse remaining directory targets. **Review.** An empty directory left at a file target after a failed update was no longer discoverable from the removed files. Try nonrecursive removal of empty directories at exact file targets, including on retry. |
| `4904996120` | `PatchInstall.cs` | Fixed | Do not restart after a required file replacement fails.<br>Keep failed and incomplete desktop stages, stop before restart, and offer another scan for a failed same-day update. Android installer handoffs can still clean up. |
| `4904996123` | `PatchInstall.cs` | Fixed | Stop the macOS apply if signing fails.<br>Retain signing errors in codesign.log and stop before cleanup or open on failure. |
| `4904996117` | `PatchInstall.cs` | Fixed | Treat failure to delete an obsolete file as an apply failure.<br>Record removal failures in the apply result on all three platforms. |
| `4904996133` | `PatchManifest.cs` | Fixed | Reject chunk descriptors that cannot form a valid download range.<br>Reject excessive packed sizes and overflowing range ends. |
| `4904996140` | `PatchPublish.cs` | Fixed | Verify the bytes reread for packing against their chunk ID.<br>Rehash each reread chunk before compression and fail on a mismatch. |
| `4904996142` | `PatchPublish.cs` | Fixed | Do not replace the existing pack before validating its manifest.<br>Validate and stage the manifest before pack replacement and roll back the pack on manifest promotion failure. Two-file promotion is not crash atomic. |
| `4904996147` | `PatchPublish.cs` | Fixed | Do not mark the old spelling of a renamed Windows file for deletion.<br>Compare current names case-insensitively on Windows and macOS. |
| `4904996150` | `PatchPublish.cs` | Fixed | Do not treat a locally generated pack as published history.<br>Only confirmed manifests enter history through AddToHistory and the existing release tests now explicitly confirm their fixtures. Earlier local history cannot be distinguished retroactively. |
| `4904996137` | `PatchPublish.cs` | Fixed | Reuse pack references only from the same pack origin.<br>Restrict historical chunk reuse and removal lists to the matching normalized pack base. |
| `4904996152` | `PatchPublish.cs` | Fixed | Path Traversal<br>Validate platform and version as safe filename components before history writes. |
| `4904996155` | `PatchPublish.cs` | Fixed | Copy the UWP package when the target spelling does not exist.<br>Compare exact package spelling and overwrite from a temporary copy. |
| `4905033204` | `RiftRun.cs` | Fixed | Drain resolve only for time after the delay.<br>Drain resolve for only the portion after the delay. |
| `4905033209` | `VoidEnergy.cs` | Fixed | Clear `Starved` when restoring a full pool.<br>Clear starvation on refill or a regular award that fills the pool. |

### 06-editor

**Editor and build tools**. Mesh failures stop assembly generation. Exports omit failed outputs and duplicate paths. Build requests record progress and preserve quoted environment values.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905360072` | `AssetImport.cs` | Fixed | Stop assembly generation when the per-mesh stage is cancelled.<br>Stop assembly generation when mesh generation fails or is cancelled. |
| `4905364728` | `BuildFingerprint.cs` | Fixed | Include the implementation of embedded Netcode packages in the fingerprint.<br>Hash embedded networking Runtime C# files alongside the lock versions. |
| `4905364732` | `BuildProfilesBuilder.cs` | Fixed | Create missing backend profiles when a built-in platform is active.<br>Only skip an existing active profile. |
| `4905364737` | `BuildProfilesBuilder.cs` | Fixed | Keep the existing profile until its replacement is ready.<br>Check the source profile before deleting the old copy. An unrelated later copy failure can still interrupt regeneration. |
| `4905364744` | `BuildRequests.cs` | Fixed · **Corrected** | Restore the Editor environment after each request.<br>Restore every original override in finally, even with duplicate keys. **Review.** A duplicated foreach fragment prevented the Editor assembly from compiling. Restored a single iteration over the environment overrides. |
| `4905364756` | `BuildRequests.cs` | Partial | Report a result-write failure without rerunning the build.<br>Mark Running before consumption and log write failures. Callers that poll before the editor picks up the request can still see stale results. |
| `4905364738` | `BuildRequests.cs` | Partial | Do not consume a request before the writer has finished publishing it.<br>Wait one second, parse and compare reads before consumption. A writer pausing mid-write still needs to publish by atomic move for a guarantee. |
| `4905364759` | `BuildVersionStamp.cs` | Fixed | Roll back the temporary build state when preprocessing fails.<br>Validate UWP components and schedule cleanup before mutations. |
| `4905364763` | `BuildVersionStamp.cs` | Fixed | Apply the Git timeout before waiting for output.<br>Drain both streams asynchronously and bound waits for git and output. |
| `4905364767` | `DedicatedServerLaunchers.cs` | Fixed | Preserve single-quoted shell settings.<br>Keep quoted shell settings including escaped double quotes. |
| `4905364768` | `DlssRedist.cs` | Fixed | Replace the root DLSS library before copying it beside the plugins.<br>Swap the root DLL before packaging plugin copies. |
| `4905364770` | `EventGraph.cs` | Fixed | Warnings can hide script errors in the graph window.<br>Run script checks when graph compilation only has warnings. |
| `4905364781` | `EventGraphUpgrade.cs` | Fixed | Restrict type repairs to serialised type metadata.<br>Limit namespace and assembly migration to identification fields with known enum types. |
| `4905360076` | `GeneratedLodsBuilder.cs` | Fixed | Stop pending simplification work when the user cancels.<br>Cancel queued jobs without waiting for ongoing simplifications. |
| `4905360080` | `GeneratedLodsBuilder.cs` | Fixed | Keep the last valid LOD file until the replacement is complete.<br>Close staged output before replacing the LOD file and importing it. |
| `4905360084` | `HangarCubemapCapture.cs` | Fixed | Release the hangar batch if a capture or rebuild fails.<br>Stop on initial and later exceptions and release batch state even if restoration fails. |
| `4905360092` | `HangarCubemapCapture.cs` | Fixed | Check the cubemap importer on every capture.<br>Verify cubemap shape, convolution, mipmaps and colour on recapture. |
| `4905360096` | `HangarHeightsBuilder.cs` | Fixed | Do not overwrite the lift file when a configured room is missing.<br>Abort before publishing if a configured room or ship cannot spawn. |
| `4905360098` | `HangarShadowsBuilder.cs` | Fixed | Keep the loaded shadow index intact until the bake succeeds.<br>Validate imported shadow textures before replacing index entries. |
| `4905360104` | `HudImageBuilder.cs` | Fixed | Reject an atlas that fails to decode before cropping it.<br>Reject decode errors and free source and output textures in finally. |
| `4905360110` | `HullIconBuilder.cs` | Fixed | Exclude the ship frame from the shop icon compression rule.<br>Override compression and readability for the ship frame in the import hook. |
| `4905364786` | `IosPlayerSetup.cs` | Fixed | Preserve deliberate changes to the iOS gesture settings.<br>Leave home indicator and gesture choices to project settings. |
| `4905360116` | `ItemIconBuilder.cs` | Fixed | Do not save an icon when its atlas crop is missing.<br>Cache failed decodes and skip icons missing required atlas pixels. |
| `4905360122` | `MainMenuBuilder.cs` | Fixed | Stop scene setup when `SaveScene` returns `false`.<br>Check both scene saves before registration and stop on splash failure. |
| `4905371277` | `ModAssetsBuilder.cs` | Fixed | Check `LoadImage` before replacing the generated glow texture.<br>Keep existing glow outputs if decoding fails. |
| `4905371282` | `ModAssetsBuilder.cs` | Fixed | Release the temporary texture when generation fails.<br>Release the glow texture in finally. |
| `4905371287` | `ModAssetsBuilder.cs` | Fixed | Update the tint material's shader on rebuild.<br>Refresh the material shader before copying properties. |
| `4905364804` | `ModModelExporter.cs` | Fixed | Prevent GLB exports from overwriting source files or other outputs.<br>Skip self and duplicate paths and publish only successful staged exports. |
| `4905371295` | `ModModelExporter.cs` | Fixed | Continue exporting the selection after a file error.<br>Catch and report errors per selected asset. |
| `4905364800` | `ModdingGuideBundle.cs` | Fixed | Register cleanup before copying the guide.<br>Register removal before copying guide files. |
| `4905371298` | `NetTrafficMeter.cs` | Fixed | Preserve the measurement interval when counting stops.<br>Freeze elapsed time at the first stop. |
| `4905371301` | `NetTrafficMeter.cs` | Fixed | Count the packed receive header, not its in-memory size.<br>Count received payload and serialized header from the handled message. |
| `4905364809` | `PackInstaller.cs` | Fixed | Path Traversal<br>Restrict normalized paths to the Assets directory with a separator boundary. |
| `4905364815` | `RuntimeShaderTemplates.cs` | Fixed | Return a failure status when generation cannot start.<br>Return false for missing inputs and propagate failure to batch exit. |
| `4905364820` | `ServerAudioStrip.cs` | Fixed | Preserve dirty asset changes before taking the backup.<br>Persist current assets before taking audio backups. |
| `4905364826` | `ServerBuild.cs` | Fixed | Include audio preparation in the restoration scope.<br>Cover stripping with the restoration finally. |
| `4905364830` | `ServerBuild.cs` | Fixed | Dispose of the archive when packaging fails.<br>Close the archive on exceptions and before Unix marking. |
| `4905364834` | `SkyboxBaker.cs` | Fixed | Destroy the temporary strip when writing fails.<br>Destroy the strip on all render and write paths and restore the active target. |
| `4905364837` | `SpaceSceneBuilder.cs` | Fixed | Build menu commands can discard unsaved scene edits.<br>Prompt for unsaved scenes before either builder runs. |
| `4905364836` | `SpaceSceneBuilder.cs` | Fixed | Check the complete sky output set before skipping the bake.<br>Check the material and all 22 cubemaps in all three builders. |
| `4905364840` | `StationSceneBuilder.cs` | Fixed | Create the scene directory and check whether saving succeeds.<br>Stop before build settings changes if station save fails. |
| `4905371307` | `UiShots.cs` | Fixed | Keep the busy guard active until the series finishes.<br>Track activity through the last screenshot without replacing status on reentry. |
| `4905371310` | `UiShots.cs` | Fixed | Handle an empty shot array before changing files or state.<br>Reject empty batches before touching output or player preferences. |
| `4905371314` | `UiWalk.cs` | Fixed | Clear the current step when starting another walk.<br>Reset the previous walk step on start. |
| `4905364845` | `UrpStpGuard.cs` | Fixed | Save corrections made by earlier enforcement calls.<br>Honor save requests even when an earlier pass changed the asset. |
| `4905360126` | `WeaponBuilder.cs` | Fixed | Abort audio generation when the event table is unavailable.<br>Both audio consumers stop before generating assets when the event table is missing. |

### 07-game-1

**Campaign, economy and flight**. Hauling credits the destination store, handling bonuses apply once, and map visibility respects campaign exclusions. Benchmark sampling assigns completed frames to the right intervals.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904882883` | `AgentGenerator.cs` | Fixed | Reset the rotation when this agent has no eligible types left.<br>Draw from unused eligible types and reset when those run out. Keep the early campaign override and separate mining option. |
| `4904978177` | `Benchmark.cs` | Fixed · **Corrected** | Preserve elapsed time across graph boundaries.<br>Carry the elapsed remainder into the next graph sample. **Review.** A long frame spanning multiple graph intervals still emitted just one bucket and counted the frame too early. Emit elapsed intervals before counting the completed frame. Stop graph expansion on invalid or over-day spans. |
| `4904978182` | `Benchmark.cs` | Fixed | Overall shown-frame ratio weights scenes by time, not by rendered frames.<br>Weight each scene by rendered frame count. |
| `4904882896` | `Career.cs` | Fixed | Disable the Wingman perk when `careerperks` is off.<br>Keep nearby wing bonuses while gating the perk. |
| `4904882900` | `Career.cs` | Partial · **Decision** | Remove delivered cargo from the trade cost ledger.<br>Consume recorded costs on hand-ins, delivery, explicit takes and jettison. Death recovery and other inventory paths require broader reconciliation of lost versus temporarily held units. **Review.** The ledger still includes permanent losses in the multiplayer death recovery flow. Reconcile the saved and live ledgers when recoveries expire or are discarded. Temporary recovery storage must retain its costs. |
| `4904882905` | `Career.cs` | Fixed | Count each station once per contract.<br>Persist visited stations per contract using the docking event’s station. Existing saves lack prior station identities. |
| `4904882890` | `Career.cs` | Fixed | Keep rank awards consistent with the rank thresholds.<br>Binary-search exact thresholds without overflowing the next-rank expression. |
| `4904882915` | `CareerContracts.cs` | Fixed | Reject a reroll for a daily contract that has expired.<br>Refresh before reroll and reject removed references. |
| `4904882910` | `CareerContracts.cs` | Fixed | Do not refresh the contract list while awarding a contract.<br>Snapshot the contracts and grant completion renown directly without refreshing the list. |
| `4904887669` | `CareerPerks.cs` | Fixed | Apply the Thrusters bonus once to effective handling.<br>Scale base handling once and preserve agility. |
| `4904924818` | `Cheats.cs` | Fixed | Restore the factory fitting before discarding its replacement.<br>Restore the integrated default after removing the whole replacement stack. |
| `4904924822` | `Cheats.cs` | Fixed | Store the granted ships in Kaamo Club explicitly.<br>Insert missing ships into Kaamo storage explicitly. |
| `4904882919` | `Contacts.cs` | Fixed | Refill the board on the first refresh.<br>Refill from expired jobs once fresh choices are exhausted. |
| `4904882924` | `CoopCampaign.cs` | Fixed | Invalidate guest success when the host restarts the same step.<br>Clear same-step wins and invalidate conversations across failure serial changes. |
| `4904882926` | `CoopCampaign.cs` | Fixed | Apply the leader's state when delayed catch-up finishes.<br>Apply stored shared fields when a guest enters the leader’s step. |
| `4904882929` | `CoopCampaign.cs` | Fixed | Allow guests to wait ahead after a valid story skip.<br>Remember the actual destination of the guest’s won advance. |
| `4904882930` | `CoopCampaign.cs` | Fixed | Convert the step 13 target when hosting from a single-player save.<br>Convert the single-player host slot goal before generating its co-op profile. |
| `4904887673` | `Crew.cs` | Fixed | Write hauled commodities to the destination's actual storage.<br>Relink recent stock to the destination’s own storage. |
| `4904887671` | `Crew.cs` | Fixed | Accumulate flight XP without rounding it away each frame.<br>Carry fractional XP between updates without changing saved XP format. The transient remainder resets on load. |
| `4904887682` | `Crew.cs` | Fixed | Preserve the player's secondary weapon selection during crew edits.<br>Preserve the secondary selection over temporary crew editing. |
| `4904924839` | `Database.cs` | Fixed | A failed reload can leave the previous economy's database cached.<br>Invalidate the shared cache on a failed load. |
| `4904924830` | `Database.cs` | Fixed | Preserve the tilt of nearly downward turret mounts.<br>Correct the inverted turret orientation for residual tilt. |
| `4904924836` | `Database.cs` | Fixed | Include completed-world mode in the shared database key.<br>Key the shared cache on completed-world state too. |
| `4904924850` | `Database.cs` | Fixed | `GameMounts` keeps a stale or empty table after a content refresh.<br>Evict the original mounts table during shared reset. |
| `4904924853` | `Database.cs` | Fixed | Extract the variant's base name before scanning assemblies.<br>Compute the variant base name once per lookup. |
| `4904887685` | `Facilities.cs` | Skipped | Pause the facility clock when facilities are disabled.<br>No common tick or enablement transition exists across saves, server rules and mod overrides. A durable paused clock needs coordinated save and rule lifecycle changes beyond this pack. |
| `4904887691` | `FactionBounties.cs` | Fixed | Claim can pay a bounty after its deadline.<br>Check expiry during claim and place the existing cooldown test’s final bounty near the claim time. |
| `4904924871` | `FlightModelChorus.cs` | Fixed | Require low speed even when the resistance delay is zero.<br>Require low current speed even with no delay. |
| `4904924860` | `FlightModelChorus.cs` | Fixed | Keep the regular boost timer separate from travel boost.<br>Clear the travel boost state on exit so regular minimum duration cannot extend it. |
| `4904924866` | `FlightModelChorus.cs` | Fixed | Apply the configured collision decay in Chorus flight.<br>Use configured retention through the common collision integrator. |
| `4904924877` | `FlightModelFreeFlight.cs` | Fixed | The level-pitch option has no effect in Free and Chorus flight.<br>Share pitch levelling across styles and wait for pitch and roll to settle. |
| `4904924881` | `FlightModelFreeFlight.cs` | Fixed | Use the equal-speed basis for directional acceleration.<br>Use unrestricted directional acceleration bases in equal-speed mode. |
| `4904924903` | `FlightModelStrafe.cs` | Fixed | Make collision push decay depend on elapsed time.<br>Integrate push decay over elapsed original frames and align the existing calibration test with that time unit. |
| `4904924890` | `FlightModelStrafe.cs` | Fixed | Make boost readiness respect the depleted-pool latch.<br>Use the free-flight restart latch for readiness. |
| `4904924897` | `FlightModelStrafe.cs` | Fixed | Report the remaining free-flight boost from its energy pool.<br>Show free-flight pool charge or full while unlimited Chorus boost runs. |
| `4904924907` | `FlightModelStrafe.cs` | Fixed | Allow zero lean to complete a level-out.<br>Allow completion at zero lean tolerance. |
| `4904924909` | `FlightRules.cs` | Fixed | Prevent a zero boost scale from disabling movement.<br>Floor scaled free boost at unboosted speed. |
| `4904924918` | `GalaxyMap.cs` | Fixed | Apply custom campaign exclusions after visibility overrides.<br>Apply campaign exclusions after overrides on the effective copy. |
| `4904887695` | `HangarSlots.cs` | Fixed | Use the same factory mount offset for fitting and mount order.<br>Count non-slot integrated replacements in the physical mount prefix. |
| `4904887697` | `HangarSlots.cs` | Fixed | Refitting can move a secondary into a slot its class rule forbids.<br>Require secondary class compatibility for both current and candidate slots. |
| `4904887705` | `HangarSlots.cs` | Fixed | Refit can turn a refused death-loaner rental into owned cargo.<br>Never turn a refused factory or rental stack into cargo. |
| `4904887710` | `HangarSlots.cs` | Fixed | Invalidate the equipment watch when a factory mount claim changes.<br>Watch the integrated mount identifier as a fifth stack property. |
| `4904887717` | `HangarTrading.cs` | Fixed | Sales report a price of zero to observers.<br>Publish the actual sale price to stock observers. |
| `4904887723` | `HangarTrading.cs` | Fixed | Apply hardpoint acceptance to secondary distribution.<br>Filter distribution candidates through hardpoint acceptance. |
| `4904978191` | `InputMode.cs` | Fixed | Recognise mouse movement across multiple small events.<br>Accumulate pointer movement across events separated by at most 250 ms. |
| `4904978204` | `LiveSplitLink.cs` | Fixed | Preserve elapsed days in the transmitted game time.<br>Format total elapsed hours with minutes, seconds and hundredths. |
| `4904978212` | `MacGameControllers.cs` | Fixed | Clear held input when a bridged controller disconnects.<br>Neutralize unfed virtual controllers pending normal removal. |
| `4904978216` | `MusicTracks.cs` | Fixed | Retain the playing track only while it is enabled.<br>Retain the current battle track only while enabled. |
| `4904882966` | `NewGamePlus.cs` | Fixed | Exclude hull-integrated equipment from transferable storage.<br>Exclude built-in stacks from transferred items. |
| `4904882977` | `NewGamePlus.cs` | Fixed | Preserve active ship upgrades when its type is already stored.<br>Keep the longer upgrade list on duplicate hulls while retaining stored equipment. |
| `4904882972` | `NewGamePlus.cs` | Fixed | Check the combined item amount before committing carry-over.<br>Saturate merged stacks using long arithmetic. |
| `4904924930` | `NewsTicker.cs` | Fixed | Reset the news cooldown when the session playtime changes.<br>Reset on new session and allow cooldown after a backwards clock change. |
| `4904887726` | `NpcFactionWar.cs` | Fixed | Continue checking other rewards when one reward does not fit.<br>Process a snapshot and continue past unclaimable rewards. |
| `4904887729` | `NpcFactionWar.cs` | Fixed | Use session UTC to check network battle expiry.<br>Use session UTC for online expiry and both countdown displays. |
| `4904924933` | `OrbitLayout.cs` | Fixed | Calculate the arrival heading from the final spawn position.<br>Derive the arrival heading after offset and clearance adjustments. |
| `4904973613` | `OriginalAudio.cs` | Fixed | Reject WAV chunks that do not advance the parser.<br>Validate chunk boundaries and format length before reading or advancing. |
| `4904973622` | `OriginalAudio.cs` | Fixed | Upload only the MP3 samples that were decoded.<br>Upload only complete decoded frames and reject empty output. |

### 08-game-2

**Original content and save transfers**. Pack merges retain source indexes for retries. Import rollback affects only installed slots. Save changes are checked before sync, and roster lists stay aligned.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904973625` | `OriginalPacks.cs` | Fixed | Preserve the old kept pack if its replacement fails.<br>Replace from a completed temporary copy before removing prior packs. |
| `4904973629` | `OriginalPacks.cs` | Fixed | Path Traversal<br>Reject unsafe manifest names on read and keep and constrain the final destination. |
| `4904973632` | `OriginalPacks.cs` | Fixed | Path Traversal<br>Normalize before excluding bookkeeping paths. |
| `4904973635` | `OriginalPacks.cs` | Fixed | Do not leave a partially applied pack in the active copy.<br>Stage all entries and journal, restore replaced files on failure and keep backups if recovery fails. Process termination during publication is not transactional. |
| `4904973638` | `OriginalPacks.cs` | Fixed | Keep the previous HD folder until the replacement is in place.<br>Rename the old folder aside and restore on publication failure. |
| `4904924938` | `OriginalPacks.cs` | Fixed | Do not delete the base file before securing its HD replacement.<br>Use overwrite move for each HD replacement. |
| `4904924942` | `OriginalPacks.cs` | Fixed | Use the same HD classification for installation and detection.<br>Record the canonical hd marker for packs classified by order as well as by name. |
| `4904973643` | `OriginalRefs.cs` | Fixed | Release reference-tracking entries when their scenes unload.<br>Prune destroyed targets on scene unload with named handlers. |
| `4904973647` | `OriginalRefs.cs` | Fixed | Keep unresolved lazy entries retryable after content refresh.<br>Retain unresolved lazy keys and invalidate filled bookkeeping on refresh. |
| `4904973651` | `OriginalSave.cs` | Fixed | Denial of Service<br>Bound mutual mission and agent recursion at eight nested calls. |
| `4904973656` | `OriginalSaveConvert.cs` | Fixed | Keep gifted station stock free on import.<br>Collect zero-price positive quantities by item into freeUnits. |
| `4904973665` | `OriginalSaveConvert.cs` | Fixed | Preserve the client station when exporting a Stolen Goods mission.<br>Serialize the client agent including the return station. |
| `4904973661` | `OriginalSaveConvert.cs` | Fixed | Store Most Wanted state at the declared criminal index.<br>Ignore repeated wanted indices after the first entry. |
| `4904973671` | `OriginalSaveTransfer.cs` | Fixed | Give each export a fresh destination folder.<br>Publish exports under an unused numbered name. |
| `4904973674` | `OriginalSaveTransfer.cs` | Fixed | Calculate exported prices using the saved slot's economy.<br>Restore session economy after record and preview generation. |
| `4904973678` | `OriginalSaveTransfer.cs` | Fixed | Publish the export only after the game and preview files are complete.<br>Clean only the private export staging directory on failure. |
| `4904973684` | `OriginalSetup.cs` | Fixed | Keep the HD archive until conversion commits the copy.<br>Keep HD archives and the existing HD folder until the converted copy is installed. |
| `4904973686` | `OriginalSetup.cs` | Fixed | Preserve the installed copy if the final move fails.<br>Back up and restore the live folder around publication and defer HdLost until success. |
| `4904973687` | `OriginalSetup.cs` | Partial · **Corrected** | Preserve pack precedence when applying updates.<br>Replay later kept packs and preserve indexed HD paths. Older merged copies without an archive or path list lack the data to protect all overrides. **Review.** Retrying an interrupted HD merge omitted files moved before the interruption from the protection list. Preserve the full source index across merge retries. Older already-merged copies without an index still lack provenance. |
| `4904973689` | `OriginalTextures.cs` | Fixed | Read the image before allocating its Unity texture.<br>Read files before allocating textures and release atlases at reset. |
| `4904887742` | `PirateHold.cs` | Fixed | Clear pirate-hold exemptions when a game resets or loads.<br>Clear liberation times in ResetNewGame. |
| `4904887745` | `PirateReports.cs` | Fixed | Invalidate warning-cache entries when a sighting moves.<br>Scope warnings to the sighting location and timestamp and clear them between runs. |
| `4904924960` | `PlaceNames.cs` | Fixed | Update the station copies of a renamed system's name.<br>Refresh each station's systemName on rename and restoration. |
| `4904887750` | `RandomEvents.cs` | Fixed | Clear known events when a game resets or loads.<br>Clear event knowledge at new game and load. |
| `4904973697` | `SaveFolder.cs` | Fixed | Stage UWP writes before replacing the mirror copy.<br>Write the UWP file to a temporary sibling and replace with MoveAsync. |
| `4904978230` | `SaveFolder.cs` | Fixed | Do not cache remote metadata until it is tied to the pushed contents.<br>Verify pushed contents before caching remote size and time. |
| `4904973699` | `SaveFolder.cs` | Fixed | Advance the revision when the local replacement commits.<br>Advance revision on publication and treat failed timestamp updates as warnings. |
| `4904978233` | `SaveFolder.cs` | Fixed | Keep the live slots until the replacement folder is usable.<br>Check the proposed store before changing grants, sync state or local files. |
| `4904978239` | `SaveFolderPicker.cs` | Fixed | Dispose the Android picker wrapper if launch fails.<br>Dispose the picker if startup fails. |
| `4904973707` | `SaveFolderPicker.cs` | Fixed | Drain both Linux picker streams concurrently.<br>Inherit stderr to avoid blocking on a second redirected stream. |
| `4904978241` | `SaveGame.cs` | Fixed | Prevent the mirror from restoring a dead hardcore run.<br>Persist hashed dead-run markers under local Saves and discard matching remote slots before pulling. |
| `4904973711` | `SaveGame.cs` | Fixed | Preserve Valkyrie delivery progress when the saved array is short.<br>Resize the delivery array in place preserving progress. |
| `4904973724` | `SaveTransfer.cs` | Fixed | Roll back only slots that the import actually installed.<br>Only remove slots successfully installed by this import. |
| `4904973716` | `SaveTransfer.cs` | Fixed | Report incomplete rollback instead of claiming saves were restored.<br>Recover each slot independently and identify the backup folder on failure. |
| `4904973720` | `SaveTransfer.cs` | Fixed · **Corrected** | Keep the imported slot set intact when updating the mirror.<br>Keep pending imported slots in mirror state until synced and archive conflicting remote data before replacement or deletion. **Review.** Failure to save the replacement list was swallowed and ordinary sync could overwrite an import. Atomically publish import intent inside the rollback scope, then sync after commit. |
| `4904978243` | `Session.cs` | Fixed | Clamp signed credit changes at zero.<br>Clamp negative results before the credits setter. |
| `4904978249` | `SettingsControls.cs` | Fixed | Make inherited turret inversion correct during `Settings.Changed`.<br>Invalidate inherited turret settings before Changed fires. |
| `4904978250` | `SettingsGameplay.cs` | Fixed | Count saved Tools preferences when detecting an existing install.<br>Count Tools preferences as prior use. |
| `4904978251` | `SettingsStaged.cs` | Fixed | Use policy membership when marking staged changes as Custom.<br>Use preset membership for staged custom flags. |
| `4904978256` | `SettingsVoice.cs` | Fixed | Include string-backed settings in default probing.<br>Count default reads for string options and bypass the font cache during probing. |
| `4904978261` | `Speedrun.cs` | Fixed | Do not replace history after a failed read.<br>Distinguish missing history from unreadable history and skip recording on failure. |
| `4904887754` | `Standing.cs` | Fixed | Clamp restored axes before calculating earned standing.<br>Clamp both standing axes while loading a save. |
| `4904882981` | `Story.cs` | Fixed | Limit zero pricing to the tutorial items.<br>Limit free tutorial pricing to items 0, 22 and 55. |
| `4904882982` | `StoryMissionSelect.cs` | Fixed | Step-67 mines use the start station during replay.<br>Update replay location before Advance and prepare the grant station's stock. |
| `4904887763` | `WantedBoard.cs` | Fixed | Do not leave an escaped criminal active in the departure orbit.<br>Leave unsuccessful escapes inactive until a valid jump can be made. |
| `4904887765` | `WantedHunt.cs` | Fixed | Prune retired criminals from the live roster and saved state.<br>Filter obsolete hunt keys when serializing while retaining states for live tables. |
| `4904887769` | `WasteProcessing.cs` | Fixed | Persist the sorting seed for imported saves.<br>Assign imported runs an ID and derive a repeatable legacy ID from serialized save contents. |
| `4904887780` | `Wingmen.cs` | Partial | Remove casualties by pilot identity, not display name.<br>Remove the last matching roster index from all three lists. A name alone cannot identify which duplicate actually died. |

### 09-modding-1

**Mod loading and dependencies**. GIF decoding has a total memory budget. Item prices and coordinates are validated before use. Dependency planning drops obsolete version requirements when manifests change.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904995233` | `BaseContentSource.cs` | Fixed | Base content can keep an empty mission list after a late `Resources` read.<br>Clear both mission caches when base content fails to load. |
| `4904999997` | `ExternalDockingRules.cs` | Fixed | Validate ship limits before the merger changes the ship.<br>Validate limits before applying ship changes. |
| `4905000000` | `ExternalDockingRules.cs` | Fixed | Distinguish an explicit null docking role from an omitted field.<br>An explicit null clears the docking role while omission preserves it. |
| `4905014377` | `GameModels.cs` | Fixed | Reject stock model references without a name.<br>Reject blank stock model names. |
| `4905014382` | `GifDecoder.cs` | Fixed | Cap the total decoded GIF size before allocating frame snapshots.<br>Bound GIF snapshots plus working buffers to 512 MiB. |
| `4905014391` | `GifDecoder.cs` | Fixed | Do not publish an incomplete GIF frame.<br>Draw only decoded indices and reject empty frames. |
| `4905014394` | `ImageImport.cs` | Fixed | Validate legacy image sizes before dispatching to the decoders.<br>Check dimensions and required payloads before legacy image allocations. Limits are 16384 per side and 64 megapixels. |
| `4905014404` | `ImageImport.cs` | Fixed | Preserve right-to-left TGA orientation.<br>Reverse each right-origin TGA row including RLE data. |
| `4905014405` | `ImageImport.cs` | Fixed | Use the channel masks for `BI_BITFIELDS` BMPs.<br>Reject unsupported bitfield layouts and respect the alpha mask. |
| `4904995236` | `ItemStats.cs` | Fixed | Accept the two missing `statList` names in `stats`.<br>Register both missing stat aliases. |
| `4905024245` | `MobileStations.cs` | Fixed | Roaming with two systems can repeat a system at a round boundary.<br>Alternate two-system roam routes across rounds. |
| `4905024259` | `MobileStations.cs` | Fixed | Do not report a system departure when the route stays in one system.<br>Suppress departure times for single stops and single-system roaming. |
| `4905000011` | `ModAdvancedEconomy.cs` | Fixed | Use the same station test when resolving and applying stock rules.<br>Treat empty station values consistently as system rules. |
| `4905000006` | `ModAdvancedEconomy.cs` | Fixed | Align the disabled-config branch with builder validation.<br>Validate the disabled-config freight opt-in. |
| `4905014410` | `ModAnimatedTextures.cs` | Fixed | Keep both colour-space variants of a GIF loadable.<br>Evict completed GIF decode entries so the other color space can load. |
| `4905014412` | `ModAnimatedTextures.cs` | Fixed | Skip video placeholders that have neither a player nor frames.<br>Ignore placeholders with no video or frames. |
| `4905014411` | `ModAnimatedTextures.cs` | Fixed | Destroy textures from a failed frame build.<br>Destroy partially constructed frames and animation targets on failure. |
| `4905014419` | `ModBackdrop.cs` | Fixed | Reject a non-finite backdrop flare value.<br>Reject nonfinite glow or flare settings. |
| `4905014423` | `ModBackdrop.cs` | Fixed | Keep backdrop wrapping separate from shared texture state.<br>Separate static and animated clamp variants from repeating textures across material and UI callers. |
| `4905014417` | `ModBackdrop.cs` | Fixed | Apply a backdrop file only after all its settings parse.<br>Validate backdrop values before publishing them together. |
| `4905014420` | `ModBackdrop.cs` | Fixed | Include the sun or planet role in the material cache key.<br>Include the sun or planet role in the material key. |
| `4905000012` | `ModBlueprints.cs` | Fixed | Report out-of-range autocomplete prices as mod errors.<br>Use bounded integer conversion for autocomplete prices and isolate conversion errors. |
| `4905000023` | `ModBlueprints.cs` | Fixed | Auto-unlock only successfully registered blueprints.<br>Invalidate unsuccessful products and check the active recipe before unlocking. |
| `4905000030` | `ModBlueprints.cs` | Fixed | Offer only the blueprint definition that supplied the active recipe.<br>Offer only the definition currently registered for the product. |
| `4905000016` | `ModBlueprints.cs` | Fixed | Register a ship deed after its recipe passes validation.<br>Register and price ship deeds after ingredient validation. |
| `4905000034` | `ModCampaigns.cs` | Fixed | Report invalid campaign values without interrupting discovery.<br>Validate campaign references, amounts and standing and publish the revision after discovery. |
| `4905000037` | `ModCampaigns.cs` | Fixed | Validate the start station against the campaign's galaxy.<br>Check start-system ownership against the selected campaign before writing session state. |
| `4905019055` | `ModCatalog.cs` | Fixed | Handle conversion failures before leaving the catalogue in Loading.<br>Return a catalog error for conversion failures. |
| `4905019061` | `ModCatalog.cs` | Fixed | Check each version requirement before skipping a visited dependency.<br>Recheck each requirement and rebuild dependency order when later edges require upgrades. |
| `4905019067` | `ModCatalog.cs` | Fixed · **Corrected** | Do not expand a catalogue version that the plan will retain unchanged.<br>Traverse retained installed manifests instead of unused catalog versions. **Review.** An upgrade required only by a replaced manifest persisted across planning passes, so a retained dependency could still be downloaded and expanded. Recompute upgrades from the selected manifests each pass, bound cyclic replanning and test a superseded transitive version requirement. |
| `4905019071` | `ModCatalog.cs` | Fixed | Check that the catalogue version satisfies the dependency.<br>Mark insufficient catalog versions as missing. |
| `4905019075` | `ModCatalog.cs` | Fixed | Honour cancellation before publishing the verified file.<br>Synchronize cancellation and verified file publication and discard cancelled files. |
| `4905000041` | `ModCharacters.cs` | Fixed | Skip empty translations when choosing a character name.<br>Skip empty character translations during fallback. |
| `4905000045` | `ModCharacters.cs` | Fixed | Reject ambiguous character IDs before trying names.<br>Stop on ambiguous IDs before trying names. |
| `4904995241` | `ModContent.cs` | Fixed | Reject out-of-range colour channels before converting to `int`.<br>Check color components before narrowing. |
| `4904995245` | `ModContent.cs` | Fixed | Apply the same bounds to scalar and array stock values.<br>Round and saturate both range endpoints consistently. |
| `4905000062` | `ModContent.cs` | Fixed | Validate `vosskOnly` before applying an item override.<br>Validate the faction flag during scanning. |
| `4905000067` | `ModContent.cs` | Fixed | Validate availability flags during the mod scan.<br>Require boolean or null availability flags and safely handle omissions. |
| `4905000057` | `ModContent.cs` | Fixed | Recognise `empResistance` in ship overrides.<br>Recognize the resistance field during ship parsing. |
| `4905000081` | `ModContentMerging.cs` | Fixed | Reject invalid subsystem coordinates before constructing the vector.<br>Skip invalid subsystem vectors while retaining valid siblings. |
| `4905000085` | `ModContentMerging.cs` | Fixed | Validate both price endpoints before changing an item.<br>Validate price ranges before applying either endpoint. |
| `4905000073` | `ModContentMerging.cs` | Fixed | Apply text overrides to modded items and ships.<br>Resolve each translated field through overrides in reverse order before falling back to its definition. |
| `4905000078` | `ModContentMerging.cs` | Fixed | Treat an item that failed to merge as missing during save repair.<br>Mark absent merged items as placeholders and map those saved keys to missing items. |
| `4905024265` | `ModContentMerging.cs` | Fixed | Copy the base item's class restrictions.<br>Copy class restrictions and fractional attributes independently. |
| `4904995265` | `ModContentMerging.cs` | Fixed | Clear the exact value when a numeric attribute overrides it.<br>Clear stale exact attributes on numeric overrides. |
| `4904995252` | `ModContentMerging.cs` | Fixed | Give the current-language text file its documented precedence.<br>Prefer current-language file text over inline translations. |
| `4904995274` | `ModContentNumbering.cs` | Fixed | Resolve jump effects independently of item renames.<br>Read jump effects and rules through the existing independent field resolver. |
| `4905000089` | `ModContentNumbering.cs` | Fixed | Read `availability` with the same casing rules as other item fields.<br>Use case-insensitive lookup for availability and its flags. |
| `4905000092` | `ModDlcs.cs` | Fixed | Keep malformed loadouts from leaving the DLC list stale.<br>Validate DLC loadout entries and update cache markers after rebuilding. |
| `4905000097` | `ModDlcs.cs` | Fixed | Distinguish DLC progress for mods that use the same quest name.<br>Warn and ignore later DLCs with duplicate quest names because progress uses quest identity. |
| `4905000102` | `ModEncounters.cs` | Fixed | Validate security levels before narrowing to `int`.<br>Validate security levels before narrowing. |
| `4905000105` | `ModEncounters.cs` | Fixed | Publish the encounter table and its revision together.<br>Build all encounter lookups locally before advancing the revision. |
| `4905000109` | `ModEncounters.cs` | Fixed | Reject malformed boss settings before building the encounter table.<br>Validate boss ship references and finite raider settings during scanning. |
| `4905014428` | `ModFxPart.cs` | Fixed | Keep frame zero fixed when `randomFrame` selects it.<br>Pass random mode explicitly so frame zero stays fixed. |
| `4905014426` | `ModFxPart.cs` | Fixed | Reduce the shared cycle cursor to the current variant count.<br>Reduce the shared cycle cursor to the current variant count. |
| `4905004895` | `ModGameOptions.cs` | Fixed | Reject option IDs that end with a newline.<br>Use the absolute end anchor for manifest and option IDs. |
| `4905014432` | `ModGlbImages.cs` | Fixed | Read material extras even when no image can be stripped.<br>Read material extras before image stripping and retain original bytes when no rewrite is needed. |
| `4905014434` | `ModGlbImages.cs` | Fixed | Associate GLB extras with the material that declares them.<br>Map source material indices to distinct keys for duplicate and unnamed materials. |
| `4905004905` | `ModGltf.cs` | Fixed | SSRF<br>Supply a local-only glTF download provider that declines external resources. |
| `4905004901` | `ModGltf.cs` | Fixed | Do not replace an embedded image until its preload succeeds.<br>Verify each preloaded image role and factor pair and fall back to original model bytes on failure. |
| `4905004910` | `ModGltf.cs` | Fixed | Dispose the import if `Load` throws.<br>Dispose imports when loading throws. |
| `4905019077` | `ModImport.cs` | Fixed | Keep the installed mod until the replacement is committed.<br>Stage replacements in the destination folder and restore the old installation if publication fails. |
| `4904995296` | `ModInfo.cs` | Fixed | Path Traversal<br>Reject unsafe archive names and require resolved paths under the source or cache root. |
| `4904995284` | `ModInfo.cs` | Fixed | Include the facility and world-operation flags in the multiplayer signature.<br>Include all three facility and world-operation switches in multiplayer hashes. |
| `4904995290` | `ModInfo.cs` | Fixed | Use the resolved spelling for folder-backed files.<br>Use the indexed spelling of folder files. |
| `4904995301` | `ModInfo.cs` | Fixed | Serialise publication of each ZIP cache file.<br>Publish cache entries from unique temporary files without deleting a competing publication. |
| `4904995278` | `ModInfo.cs` | Fixed | Do not return a normal content hash after a failed read.<br>Warn and mix a unique marker into each hash after missing or failed reads. |
| `4904995310` | `ModJson.cs` | Fixed | Reject trailing content after the `mod.json` document.<br>Reject non-comment content following a JSON document. |
| `4904995328` | `ModJson.cs` | Fixed | Check the rounded result before converting it to `int`.<br>Saturate rounded values before conversion and reject NaN. |
| `4904995332` | `ModJson.cs` | Fixed | A `dependencies` object can abort the mod scan.<br>Report scalar objects as mod JSON errors. |
| `4905004915` | `ModJumpFx.cs` | Fixed | Keep at least one hull point after non-lethal damage.<br>Clamp nonlethal hull floors to at least one. |
| `4905004919` | `ModJumpFx.cs` | Fixed | Reject malformed effect parts before reading their mesh data.<br>Check mesh arrays, face indices and finite coordinates before constructing jump effects. |
| `4904995350` | `ModManager.cs` | Fixed | Reject dependency cycles before adding mods to the active order.<br>Reject cyclic dependency branches, avoid duplicate activation and explain inactive cycles. |
| `4904995335` | `ModManager.cs` | Fixed | Keep the current mod snapshot usable until refresh succeeds.<br>Retain the previous installation on failed refresh and release discarded sources. |
| `4904995344` | `ModManager.cs` | Fixed | Resolve the Builder project's full dependency chain.<br>Resolve the full builder dependency chain with installed version checks. |
| `4904995355` | `ModManifest.cs` | Fixed | An oversized sheet dimension can abort the mod scan.<br>Validate positive sheet dimensions and their product before conversion. |
| `4905024270` | `ModManifest.cs` | Fixed | Reject sprite-sheet rates that give a non-finite frame time.<br>Reject nonfinite rates and frame durations. |
| `4905014440` | `ModMaterials.cs` | Fixed | Preserve the Chorus layer’s emission-map slot.<br>Reserve emission slots for enabled Chorus layers. |
| `4905014446` | `ModMaterials.cs` | Fixed | Honour a black glTF emissive factor.<br>Honor a zero glTF emissive factor. |
| `4905014449` | `ModMaterialsChorus.cs` | Fixed | Keep wrap mode separate from the shared texture.<br>Keep clamped Chorus maps separate from repeat maps. |
| `4905014455` | `ModMaterialsEffects.cs` | Fixed | Use the diffuse texture when the emission path is empty.<br>Use diffuse when the emission path is empty. |

### 10-modding-2

**Mod scripts, music and rules**. Music changes reset pending loads. Script saves reject cyclic tables. Hazard names are validated, and crew and wingman settings take effect together after validation.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905014464` | `ModMaterialsTextures.cs` | Fixed | Keep each active image decode’s temporary file alive.<br>Each embedded image decode now owns a GUID-named temporary file. |
| `4905014467` | `ModMaterialsTextures.cs` | Fixed | Remove a pending entry only if it belongs to the completing load.<br>Completion removes the pending task only when it still owns that key. |
| `4905014470` | `ModMaterialsTextures.cs` | Fixed | Hold a cache permit until the native texture data is freed.<br>Cache permits cover upload and disposal, including stale results. |
| `4905014459` | `ModMaterialsTextures.cs` | Fixed | Use lossless factor keys for baked metallic-roughness maps.<br>Round-trip invariant factor strings and a new cache kind distinguish adjacent baked values. |
| `4905004923` | `ModMedals.cs` | Fixed | Do not cache a medal build that failed.<br>Medal loading isolates invalid entries and records the revision after both passes finish. |
| `4905004927` | `ModMedals.cs` | Fixed | Store per-tier rewards under the resolved tier ID.<br>Tier rewards use the canonical tier ID. |
| `4905004930` | `ModMedals.cs` | Fixed | Resolve tier aliases before matching unlocks to grades.<br>Unlocks resolve tier aliases against the medal's actual grades. |
| `4905004939` | `ModMedals.cs` | Fixed | Calculate cargo compensation without integer overflow.<br>Compensation uses 64-bit arithmetic and the remaining balance up to Session.MaxCredits. |
| `4905004936` | `ModMedals.cs` | Fixed | Honour zero thresholds for non-strict grades.<br>Non-strict grades compare directly against zero and negative thresholds. |
| `4905019081` | `ModMusic.cs` | Fixed | Reset the pending count when the music revision changes.<br>Music preloading resets the outstanding count on revision change. |
| `4905004944` | `ModNpcFactionWar.cs` | Fixed | Apply each faction-war configuration only after validation succeeds.<br>Fleet updates, pirate and formation settings, and reward changes wait for full validation. |
| `4905004949` | `ModNpcShips.cs` | Fixed | Validate an NPC ship override before replacing the current definition.<br>Overrides apply to a copy before replacing both NPC lookups. |
| `4905000114` | `ModNpcShips.cs` | Fixed | Clamp the escort minimum before using it as a bound.<br>Escort minima are bounded before setting the maximum. |
| `4905004958` | `ModPlayerInfrastructure.cs` | Fixed | Disabled infrastructure configs still raise the minimum scales.<br>Disabled infrastructure rules no longer affect active settings or minimum scales. |
| `4905004966` | `ModPvpPiracy.cs` | Fixed | Preserve explicit cargo recovery settings across mods.<br>Explicit cargo recovery survives later files that omit it. |
| `4905004970` | `ModPvpPiracy.cs` | Fixed | Merge rental loadouts by resolved ship identity.<br>Rental loadouts merge by resolved numeric ship index. |
| `4905004975` | `ModRaces.cs` | Fixed | Report invalid race colours as mod errors.<br>Malformed race colors, looks and relations now produce mod errors. |
| `4905004980` | `ModRaces.cs` | Fixed | Resolve the owning mod's race ID before stock aliases.<br>Owner-local race keys take precedence over numeric and stock aliases. |
| `4905004984` | `ModRaces.cs` | Fixed | Release emblems that no active mod or view uses.<br>Revision sweeps release emblem textures and bytes for inactive mods on the next mapping or emblem access. |
| `4905004987` | `ModRandomEvents.cs` | Fixed | Check that numeric ship-group races exist.<br>Ship groups validate numeric race references through the same resolver as names. |
| `4904995359` | `ModRegistry.cs` | Fixed | Do not replace the registry after a failed read.<br>A failed registry read inhibits writes and retries loading on subsequent access. |
| `4904995364` | `ModRegistry.cs` | Fixed | Retry unpersisted assignments when storage recovers.<br>Dirty registry assignments retry on later table access. |
| `4904995371` | `ModRegistry.cs` | Fixed | Preserve the previous registry until its replacement is complete.<br>Registry writes stage a sibling file before replacing the previous version. |
| `4905000119` | `ModSaves.cs` | Fixed | Save import can persist an item index that makes later solo loads allocate placeholders up to that index.<br>All registry adoptions reject sparse indices more than 4096 beyond the original count plus assigned entries. |
| `4905019096` | `ModScripts.cs` | Fixed | Reject cyclic `game.saved` tables before serialisation.<br>Saved and config tables reject cyclic or over-deep paths before serialization, preserving prior data. |
| `4905019083` | `ModScripts.cs` | Fixed | Do not mark a newer mod revision as reconciled.<br>Sync retains the revision from before script startup so later changes are reconciled. |
| `4905019093` | `ModScripts.cs` | Fixed | Start each top-level script from its selected file path.<br>Dotted startup filenames load directly while ordinary modules keep require caching. |
| `4905019099` | `ModScripts.cs` | Fixed | Authorization Bypass<br>File loads enforce script paths and require active, approved dependencies. |
| `4905019105` | `ModScriptsApi.cs` | Fixed | Give hints without handbook articles a way to complete.<br>Successfully displayed hints without handbook entries complete immediately. |
| `4905019118` | `ModScriptsApi.cs` | Fixed | Do not call the original delegate again after the hook has called it.<br>Each hook invocation retains the original delegate result including ref and out values for fallback. |
| `4905019109` | `ModScriptsApi.cs` | Fixed | Discard queued tutorials when their mod is disabled.<br>Queued defined tutorials synchronize with active mods before display. |
| `4905019114` | `ModScriptsApi.cs` | Fixed | Keep acknowledgements valid for a surviving scripted tutorial.<br>Script acknowledgements use save identity and the existing stopped-VM guard. |
| `4905019126` | `ModScriptsMore.cs` | Fixed | Recheck cancellation before resuming a routine.<br>Wait predicates recheck cancellation before resuming. |
| `4905019132` | `ModScriptsMore.cs` | Fixed | Flush configuration deletions on explicit save.<br>Explicit configuration deletion now flushes PlayerPrefs. |
| `4905019136` | `ModScriptsMore.cs` | Fixed | Return the handle for this `game.run` call.<br>Routine IDs come directly from the invoked coroutine, isolating nested runs. |
| `4905019139` | `ModScriptsMore.cs` | Fixed | Reset the behaviour's failure count after a successful callback.<br>Successful behaviour callbacks clear consecutive failures. |
| `4905019122` | `ModScriptsMore.cs` | Fixed | Synchronise active mods before late-frame dispatch.<br>Late dispatch synchronizes active scripts first. |
| `4905019143` | `ModScriptsPatch.cs` | Fixed | Require event steps to finish before returning a result.<br>EventRunner passes the result requirement so value-producing steps cannot suspend. |
| `4905019149` | `ModScriptsPatch.cs` | Fixed | Do not retire a patch when the original method throws.<br>Original exceptions propagate before patch failure accounting and bypass Lua error logging. |
| `4905019154` | `ModScriptsReflection.cs` | Fixed | Reject CLR callbacks that the delegate bridge cannot invoke.<br>The delegate argument bridge rejects CLR callbacks it cannot invoke. |
| `4905019156` | `ModScriptsStationUi.cs` | Fixed | Synchronise the scripts before opening the station UI pass.<br>Station UI passes synchronize before becoming active. |
| `4905019161` | `ModScriptsStationUi.cs` | Fixed | Keep mod IDs and local control IDs distinct in generated names.<br>Generated station control names encode the mod ID length to avoid collisions. |
| `4905019164` | `ModShipAnimator.cs` | Fixed | Start and end clips with `ClampForever` block their queued clips.<br>Transitions with successors play once while the weapons end pose holds. |
| `4905019167` | `ModShipAnimator.cs` | Fixed | Fade out the weapons layer when no end clip exists.<br>Missing end clips now fade out both active weapons states. |
| `4905004989` | `ModShipView.cs` | Fixed | Reject non-finite camera values before storing them.<br>Camera validation and application require finite single-precision values. |
| `4905004993` | `ModShipView.cs` | Fixed | Reject points with non-finite coordinates.<br>Point parsing rejects components that overflow single precision. |
| `4905014475` | `ModSounds.cs` | Fixed | Reset the pending count when the sound revision changes.<br>Sound preloading resets the outstanding count on revision change. |
| `4904995398` | `ModSource.cs` | Fixed | Denial of Service<br>Archive reads cap entries at 512 MiB and enforce the declared length before CRC validation. |
| `4904995375` | `ModSource.cs` | Fixed | Find folder manifests with the same case rules as ZIP manifests.<br>Folder manifests use the same case-insensitive lookup as archive manifests. |
| `4904995382` | `ModSource.cs` | Fixed | Path Traversal<br>Folder enumeration skips reparse-point files and directories. |
| `4904995387` | `ModSource.cs` | Fixed | A malformed archive leaves its file stream open.<br>Archive construction and indexing failures now dispose streams and archive handles. |
| `4904995407` | `ModSource.cs` | Fixed | Do not switch archive versions during a retry.<br>Retry compares archive length and modification time before adopting a fresh index. |
| `4905004995` | `ModUnlocks.cs` | Fixed | Do not apply availability from a rejected override.<br>Unlock conditions include only successfully merged definitions and refresh after merging. |
| `4905019172` | `ModVoices.cs` | Fixed | Invalidate pending voice keys with the revision.<br>Voice reloads clear pending keys and ignore stale completions. |
| `4905004999` | `ModWanted.cs` | Fixed | Reject malformed array elements without stopping the wanted list.<br>Route and portrait components require integers and clamp before narrowing. |
| `4905005002` | `ModWanted.cs` | Fixed | Reject device ranges that overflow `float`.<br>Device ranges fall back with a warning for non-finite endpoints. |
| `4905005011` | `ModWingmen.cs` | Fixed | Validate each wingmen file before changing global settings.<br>Crew and wingmen settings commit together after each file validates. |
| `4905005009` | `ModWingmen.cs` | Fixed | Preserve an explicit wingman cap when later mods omit it.<br>Later files inherit established wingman caps subject to the current group minimum. |
| `4905024284` | `ModWorld.cs` | Fixed | Validate the components of `sunColor` before merging the system.<br>System sun colors require finite components at parse and merge time. |
| `4905024288` | `ModWorld.cs` | Fixed | Reject invalid `position` components before assigning a system ID.<br>New system positions require finite coordinates within the integer range. |
| `4905014479` | `ModWorldBackdrop.cs` | Fixed | Reject non-numeric backdrop vectors through `ModJsonException`.<br>Backdrop coordinates and colors use checked finite component reads. |
| `4905024295` | `ModWorldMerging.cs` | Fixed | Exclude rejected stations from save docking resolution.<br>Save mapping rejects station definitions that never created a station, keeping registry numbering. |
| `4905019175` | `ModWorldMerging.cs` | Fixed | Require a gate station at both ends before adding a route.<br>Routes require stations at both ends before either direction is added. |
| `4905000131` | `ModWorldNumbering.cs` | Fixed | Validate each volume component before converting it to `float`.<br>Volume arrays validate all components before conversion. |
| `4905024309` | `ModWorldOrbits.cs` | Fixed | Validate vector components before converting them.<br>Orbit colors and angles reject invalid components while malformed clouds are individually skipped. |
| `4905024315` | `ModWorldOrbits.cs` | Fixed | Preserve the explicit zero conductor radius.<br>Explicit zero conductor radii preserve inherited defaults. |
| `4905024302` | `ModWorldOrbits.cs` | Fixed · **Corrected** | Accept only one hazard or minefield kind.<br>Hazards and minefields require a single matching enum name. **Review.** Undefined numeric strings still passed both kind checks because ToString returns the digits for unnamed values. Compare the trimmed input against Enum.GetName for both hazards and minefields. |
| `4905463925` | `README.md` | Fixed | Escape the pipes in the Chorus planet description.<br>Escaped the two remaining inline pipes in the Chorus table row. |
| `4905463920` | `README.md` | Fixed | Resolve the conflicting encounter guidance.<br>The travel description now allows encounters and points to the relevant section. |
| `4905463927` | `SCANNER_DETECTION.md` | Fixed | State the settings required for the carrier test.<br>The scanner example specifies the carrier multiplier, cloak exclusion and default range. |

### 11-modding-builder

**Mod Builder projects**. Mesh reduction preserves shared index data. Import reports incomplete geometry. Failed deletes preserve undo history, and renames update Lua references.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905024169` | `AemImport.cs` | Fixed | Reject truncated hulls instead of importing partial geometry.<br>Flag partial geometry and surface it through original import, picker and tool results. |
| `4905024174` | `AemImport.cs` | Fixed | Reject non-finite positions before exporting the model.<br>Reject non-finite floating-point vertex data while reading. |
| `4905024179` | `AemImport.cs` | Fixed | Denial of Service<br>Limit part nesting to 256 levels. |
| `4905024181` | `EntryPatch.cs` | Fixed | Require an explicit path before patching the root.<br>Require an explicit destination path, preserving empty-string root selection. |
| `4905024189` | `MeshSimplifier.cs` | Fixed | Filter collinear faces before building adjacency.<br>Filter collinear triangles before building adjacency and compute target from valid faces. |
| `4905024196` | `MeshSimplifier.cs` | Fixed | Do not let one collapse remove the last faces of a primitive.<br>Keep the input primitive if reduction would erase it. |
| `4905024221` | `ModOptimizer.cs` | Fixed | Give a reduced primitive its own index accessor when it is shared.<br>Clone shared index accessor metadata before publishing remapped indices. |
| `4905024202` | `ModOptimizer.cs` | Fixed | Remove the staging file if replacement fails.<br>Clean unique optimizer staging files on write or move failure. |
| `4905024214` | `ModOptimizer.cs` | Fixed | Preserve four-byte alignment between vertex attributes.<br>Pad vertex attributes to a four-byte stride and declare it on the new view. |
| `4905024206` | `ModOptimizer.cs` | Fixed | Include untouched triangle primitives in the result count.<br>Recount the modified mesh table including untouched primitives. |
| `4905024225` | `ModOptimizer.cs` | Fixed | Include the last row and column when reducing odd-sized images.<br>Average all trailing pixels in odd dimensions. |
| `4905009595` | `ModProject.cs` | Fixed | Preserve omitted mounts when the game model supplies them.<br>Keep missing mounts omitted unless explicitly cleared or populated by the editor. |
| `4905009587` | `ModProject.cs` | Fixed | Keep the full override reference in the builder key.<br>Retain qualified override references in ship keys. |
| `4905009592` | `ModProject.cs` | Fixed | Preserve material settings when removing the last texture.<br>Keep material properties when the last texture is removed. |
| `4905009610` | `ModProjectDependencies.cs` | Fixed | Treat an unchanged ship ref as a no-op.<br>Leave loadouts and icons alone on identical rename. |
| `4905014369` | `ModProjectHistory.cs` | Partial | Restore disk state when an asset application fails.<br>Reconcile assets before saving and attempt full restoration on failure. A second I/O failure can still prevent rollback. |
| `4905009621` | `ModProjectHistory.cs` | Fixed | Do not report successful Undo when asset deletion fails.<br>Propagate delete failure without consuming the undo step. |
| `4905009626` | `ModProjectHistory.cs` | Fixed | Reject a snapshot when its asset backup fails.<br>Publish backups only after a complete copy and propagate missing or unreadable assets. |
| `4905009633` | `ModProjectImportExport.cs` | Fixed | Path Traversal<br>Reject rooted and parent-segment paths and enforce ordinal containment in a unique staging directory. |
| `4905009639` | `ModProjectImportExport.cs` | Fixed | Keep the original project until import publication succeeds.<br>Move the old project aside until publication succeeds and restore it on move failure. |
| `4905009644` | `ModProjectImportExport.cs` | Fixed | Return save failures through the export error contract.<br>Handle save errors through the export result. |
| `4905009648` | `ModProjectImportExport.cs` | Fixed | Scan only after the same-ID replacement is in place.<br>Back up installed files, publish before scanning or changing enabled IDs and restore on publication failure. |
| `4905009654` | `ModProjectList.cs` | Fixed | Check existing project IDs, not only their folder names.<br>Reserve manifest IDs even when project directories were renamed. |
| `4905009663` | `ModProjectList.cs` | Fixed | Reject invalid list shapes before saving the project.<br>Block saves for non-array content or non-object entries, including ships. |
| `4905009669` | `ModProjectList.cs` | Fixed | Do not merge distinct quest files in the save plan.<br>Reject case-colliding quest names before combining save paths. |
| `4905009677` | `ModProjectList.cs` | Skipped | A late external edit to a project file can be overwritten without a conflict error.<br>The proposed in-place write leaves torn files the recovery journal cannot recognize. Closing the external editor race while retaining atomic replacement needs a platform-specific coordination design. |
| `4905009681` | `ModProjectOtherKinds.cs` | Fixed | Reserve legacy event graph names when adding a quest.<br>Reserve names of legacy and current event graphs. |
| `4905009685` | `ModProjectOtherKinds.cs` | Fixed | Keep the existing audio until its replacement is ready.<br>Stage and publish replacement audio before removing alternate formats. |
| `4905009687` | `ModProjectRaces.cs` | Fixed | Count and clear NPC ship references when deleting a race.<br>Count and clear NPC references to removed project races. |
| `4905009695` | `ModProjectScripts.cs` | Fixed | Report a failed script deletion.<br>Report script removal failures without clearing the dirty editor. |
| `4905009700` | `ModProjectSkins.cs` | Fixed | Keep the old skin texture if the replacement copy fails.<br>Stage replacement skins before removing alternate formats. |
| `4905009705` | `ModProjectUndo.cs` | Fixed | Commit the identity change and reference rewrites together.<br>Queue identity and rewritten references in one journal, restoring identity on preparation failure. Folder rename is best effort after publication. |
| `4905009707` | `ModProjectUndo.cs` | Fixed | Update self-qualified Lua module references when changing the id.<br>Include Lua files in the same qualified-reference rewrite. |
| `4905009710` | `ModRefs.cs` | Fixed | Do not offer quest and music choices that cannot round-trip.<br>Keep the first selectable entry per case-insensitive music or quest key. |
| `4905009580` | `ModdingGuide.cs` | Fixed | Bound the count before adding it to the start index.<br>Bound requested count by remaining lines before adding offsets. |
| `4905024230` | `OriginalModImport.cs` | Fixed | Denial of Service<br>Limit decompressed models and textures to 256 MiB each and 512 MiB combined, checking streamed bytes. |
| `4905024236` | `OriginalModImport.cs` | Fixed | Import at most one hull override per ship.<br>Keep the first readable hull per ship in HD-first order. |
| `4905024241` | `OriginalModImport.cs` | Fixed | Report normal/specular textures that fail to decode.<br>Report failed normal and smoothness conversions instead of silently consuming the file. |
| `4905024243` | `OriginalModImport.cs` | Fixed | Check that the atlas prefix and suffix do not overlap.<br>Reject overlapping atlas prefix and suffix before slicing. |
| `4905004888` | `ProjectContent.cs` | Fixed | Read integer tokens without converting them to `float`.<br>Keep integer tokens out of single-precision conversion and clamp to Int32. |
| `4905009714` | `ProjectContent.cs` | Fixed | Keep explicit Boolean values in override entries.<br>Retain explicit default booleans on NPC and system overrides. |
| `4905009716` | `ProjectNpcShip.cs` | Fixed | Resolve the kind of a mod-defined override target.<br>Resolve qualified NPC overrides through the loaded type table with existing fallback. |

### 12-net-events

**Event graphs and missions**. Invalid triggers report errors. Contact jobs retain station and mission data. Session changes clear travel restrictions, and graph transitions preserve mission identity.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4904952655` | `EventCutscene.cs` | Fixed | Resolve the shot endpoints before taking over the camera.<br>Resolve both shot endpoints before claiming the camera. |
| `4904952653` | `EventCutscene.cs` | Fixed | Allow quoted ship names that match option words.<br>Retain quote positions so quoted ship names can match reserved words. |
| `4904952657` | `EventFlight.cs` | Fixed | Admin flight overrides carry into the next session.<br>Clear flight overrides at session startup and shutdown. |
| `4904962116` | `EventGraphScript.cs` | Fixed | Report an invalid trigger instead of indexing past the trigger table.<br>Report trigger indices outside the supported range. |
| `4904957164` | `EventGraphScriptSteps.cs` | Fixed | Emit the spawned ship's full name as one token.<br>Use shared ship quoting when emitting graph and quest references. |
| `4904957165` | `EventGraphScriptValues.cs` | Fixed | Evaluate each wired branch weight once per choice.<br>Evaluate dynamic weights once before drawing and branching. |
| `4904962121` | `EventGraphScriptValues.cs` | Fixed | Bound shared-expression expansion in the event graph compiler.<br>Limit expression nesting to 64 levels and expansion to 8192 calls. |
| `4904952659` | `EventHost.cs` | Fixed | Track pauses even when no event run exists.<br>Advance the event clock every local frame. |
| `4904957168` | `EventMissions.cs` | Fixed | Set the station and saved payload on every contact job.<br>Initialize station and entry before choosing contacts. |
| `4904957171` | `EventMissions.cs` | Fixed | Use the offered client identity when the mission starts.<br>Reuse the cached offer when checking acceptance. |
| `4904952664` | `EventRespawn.cs` | Fixed | Clear the respawn point when a session ends.<br>Clear respawn overrides at session boundaries. |
| `4904952666` | `EventRules.cs` | Fixed | Travel restrictions can persist into the next session.<br>Reset travel flags with session state. |
| `4904952672` | `EventRules.cs` | Fixed | Keep travel restrictions for runs that are still active.<br>Combine each pilot’s active rule masks and recompute when a run ends. |
| `4904952684` | `EventRunner.cs` | Fixed | Limit named-ship expressions to the current run's batches.<br>Use batch matching for named ships. |
| `4904952676` | `EventRunner.cs` | Fixed | Deeply nested graph expressions can overflow the stack.<br>Guard recursive expression parsing including function arguments and unary operators. |
| `4904952680` | `EventRunner.cs` | Fixed | Apply mission scope after resolving an explicit pilot ID.<br>Apply the active pilot scope to explicit names and IDs. |
| `4904952689` | `EventRunner.cs` | Fixed | Handle the maximum inclusive integer bound in `random`.<br>Include the maximum signed integer without overflowing the upper endpoint. |
| `4904952693` | `EventRunnerCompile.cs` | Fixed | Keep a repeat's iteration state separate from its public counter.<br>Separate internal loop counters from visible aliases. |
| `4904952691` | `EventRunnerCompile.cs` | Fixed · **Corrected** | Keep generated repeat limits out of the user-variable namespace.<br>Reject script names reserved for generated loop state. **Review.** Set and param validated mixed-case names before lowercasing them, allowing _R0 or _N0 to overwrite repeat state. Reserve the uppercase spellings too and cover both commands in RepeatCountersArePrivate. |
| `4904957176` | `EventRunnerEncounters.cs` | Fixed | Record the repeat cooldown only after the encounter starts.<br>Check race eligibility and team size across the encounter team. |
| `4904952698` | `EventRunnerEncounters.cs` | Fixed | Enforce the encounter's maximum team size.<br>Apply encounter cooldown only on successful start. |
| `4904952701` | `EventRunnerFiles.cs` | Fixed | Let `/event` start listed graphs whose names contain spaces.<br>Parse quoted names through the start of settings. |
| `4904957181` | `EventRunnerQuests.cs` | Fixed | Let explicitly started quests repeat after their cooldown.<br>Remove expired cooldowns on successful manual restart. |
| `4904957198` | `EventRunnerRun.cs` | Fixed | Remove the saved bar mission when its main flow ends.<br>Drop the bar mission on completion or failure. |
| `4904957191` | `EventRunnerRun.cs` | Fixed | Do not stop another run's music during cleanup.<br>Track the latest music owner separately for each pilot. |
| `4904957195` | `EventRunnerRun.cs` | Fixed | Isolate checkpoint replay errors to the affected quest.<br>Isolate errors during record restore and handler resumption. |
| `4904957207` | `EventRunnerTriggers.cs` | Fixed | Preserve the active mission when a bar mission switches graphs.<br>Preserve mission identity through graph switches and suppress premature stop notifications. |
| `4904957203` | `EventRunnerTriggers.cs` | Fixed | Commit a quest hand-off only after the next run can start.<br>Validate and register the replacement before ending the previous run. |
| `4904957223` | `EventScreen.cs` | Fixed | Do not let a question expire before the pilot can see it.<br>Start deadlines per addressed pilot at first visibility. Remote nonresponders have a five-minute grace period before the normal timeout. |
| `4904957233` | `EventScreen.cs` | Fixed | Keep queued dialogue rewards when a local event finishes normally.<br>Keep local reward dialogs until dismissal. |
| `4904957209` | `EventScreen.cs` | Fixed | Do not drop the reward when the dialogue queue is full.<br>Invoke the close callback when the queue is full. |
| `4904957213` | `EventScreen.cs` | Fixed | Do not overwrite a question that still awaits an answer.<br>Resolve superseded questions for the affected pilot on the server. |
| `4904957228` | `EventScreen.cs` | Fixed | Clear network overlays on session exit, not on the current play mode.<br>Clear pending UI and cards at session boundaries. |
| `4904957239` | `EventScreen.cs` | Fixed | Give the MOTD exclusive input while it is open.<br>Block answers while the message of the day is pending or open. |
| `4904957216` | `EventScreen.cs` | Fixed | Reject or adjust question durations shorter than the input delay.<br>Use the same two-second minimum for positive timeouts. |
| `4904952706` | `EventShipOrders.cs` | Fixed | Match numbered spawns without matching unrelated ship names.<br>Match batch suffixes only when entirely numeric. |
| `4904952709` | `EventShipOrders.cs` | Fixed | Do not silently discard the player fire cue's item and target.<br>Reject player fire options that cannot be executed. |
| `4904952713` | `EventWormhole.cs` | Fixed | Use the same coordinate limit on the sender and receiver.<br>Validate all wormhole arguments before closing the current wormhole. |
| `4904962125` | `MovieCueWords.cs` | Fixed | Quote ship names when inserting them into commands.<br>Quote multiword ship references in edited movie cues. |
| `4904962133` | `MovieTimeline.cs` | Fixed | A movie with negative track key times can freeze playback.<br>Clamp track times and bound integration steps. |
| `4904962130` | `MovieTimeline.cs` | Fixed | Use higher-precision accumulation for path time.<br>Accumulate path time in double precision. |
| `4904962139` | `MovieTimeline.cs` | Fixed | Attach can store ship-local values as world coordinates.<br>Leave attachment unchanged when its original pose is unavailable. |
| `4904962156` | `QuestFile.cs` | Skipped | Check the cargo of the pilots who can hand it in.<br>IPilot lacks replicated cargo and saved profiles can be stale. A reliable transfer requires authoritative live inventory and a decision on pooled versus individual quantities. |
| `4904957243` | `QuestFile.cs` | Fixed | Report invalid step types before traversing their children.<br>Guard step type before lookup in child traversal. |
| `4904957246` | `QuestFile.cs` | Fixed | Give equal fractional weights equal chances.<br>Scale fractional weights to integer tickets within the draw range. |
| `4904962157` | `QuestFile.cs` | Fixed | Keep random-branch temporaries separate from mission variables.<br>Reserve generated draw names against declared variables. |
| `4904962161` | `QuestFileFromScript.cs` | Fixed | Preserve encounter location and weight.<br>Import encounter and reputation fields including contact and difficulty. |
| `4904962163` | `QuestFileFromScript.cs` | Fixed | Preserve explicit mission kinds during import.<br>Preserve explicit event and encounter kinds. |
| `4904962166` | `QuestFileFromScript.cs` | Fixed | Accept the runner's space-separated Set syntax.<br>Accept assignments without an equals sign. |
| `4904962172` | `QuestFileFromScript.cs` | Fixed | Keep a wired radius together when importing a near trigger.<br>Tokenize near arguments outside braces. |
| `4904962176` | `QuestFileFromScript.cs` | Fixed | Split question headers at the end of the selector.<br>Preserve bracket selectors and full timeout expressions. |
| `4904962191` | `QuestFileFromScript.cs` | Fixed | Use the runtime's dialogue speaker boundary.<br>Use runtime speaker parsing and retain unresolved commands. |
| `4904962197` | `QuestFileFromScript.cs` | Fixed | Do not split addition inside a reward expression.<br>Split rewards only at plus signs outside expressions. |
| `4904962170` | `QuestFileFromScript.cs` | Fixed | Keep the first marked Set node on the canvas.<br>Keep marked assignments as positioned steps. |
| `4904962178` | `QuestFileFromScript.cs` | Fixed | Reject negative answer indices before indexing.<br>Reject negative answers and allow zero only for votes. |
| `4904962184` | `QuestFileFromScript.cs` | Fixed | Keep an objective text update from clearing the map target.<br>Keep standalone objectives as commands. |
| `4904962188` | `QuestFileFromScript.cs` | Fixed | Match the complete scoreboard mode without case sensitivity.<br>Normalize scoreboard mode before comparison. |
| `4904962202` | `QuestFileFromScript.cs` | Fixed | Handle reward amounts outside the integer range.<br>Fall back to raw commands for oversized item quantities. |
| `4904962206` | `QuestFileFromScript.cs` | Fixed | Recognise NPC type spawns after reading hull and gun factors.<br>Retain spawn factors for typed ships. |
| `4904962210` | `QuestFileFromScript.cs` | Fixed | Do not round imported numbers to integers.<br>Convert only exact in-range integral doubles to integers. |
| `4904957250` | `QuestGraph.cs` | Fixed | Check checkpoint placement for the whole chain.<br>Check every moved step for top-level restrictions. |
| `4904957255` | `QuestGraph.cs` | Fixed | Limit expression expansion for shared value nodes.<br>Share an expansion budget and limit depth and generated text. |
| `4904957253` | `QuestGraph.cs` | Fixed | Validate the destination before detaching the chain.<br>Validate destination ports before detaching the chain. |
| `4904957256` | `QuestSchema.cs` | Fixed | Include encounter missions in the current schema.<br>Describe encounter kind, location and weight. |
| `4904962212` | `QuestSchema.cs` | Fixed | Require step fields that the compiler cannot default.<br>Require unconditional fields without defaults while retaining optional metadata. |
| `4904957259` | `QuestSteps.cs` | Fixed | Keep wired orbit names as station references.<br>Resolve wired orbit references as station expressions. |
| `4904957261` | `QuestSteps.cs` | Fixed | Do not emit an explicit zero radius for ship orders.<br>Omit zero radius options. |
| `4904957267` | `SpeakerSpec.cs` | Fixed | Expand the same aliases for mod characters in dialogue, questions and radio.<br>Fall back to display name when the personalized name is empty. |

### 13-net-multiplayer-1

**Multiplayer economy and hosting**. Removing an ore rule leaves other production running. Hosting waits to rotate co-op saves. Ownership changes refresh loot and remove obsolete callbacks.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905009800` | `AdvancedEconomyLedger.cs` | Fixed | Malformed `importHops` values skip backup recovery.<br>Recover the backup after malformed numeric conversions in the primary snapshot. |
| `4905009809` | `AdvancedEconomyLedger.cs` | Fixed | Apply the same freight cap to response targets and manifests.<br>Filter both capped freight selections by the same cargo, loss and hull eligibility checks. |
| `4905009814` | `AdvancedEconomyLedger.cs` | Fixed | A save can store a destroyed freighter's shipment as live.<br>Persist pending freight losses and restore the retry queue with each snapshot. |
| `4905009822` | `AdvancedEconomyMiningLife.cs` | Fixed | Do not let a removed ore rule stop production of other ores.<br>Discard cargo without a usable rule or market and let the miner resume its route. |
| `4905009836` | `AdvancedEconomyPirateLife.cs` | Fixed | Reserve freight targets only for crews that can raid.<br>Reserve targets only for crews with usable hulls and replace unresolved hulls during refits. |
| `4905009842` | `AdvancedEconomyPirateLife.cs` | Fixed | Do not replace an assigned persistent crew with anonymous raiders.<br>Clear invalid persistent raid assignments before anonymous raiders can replace them. |
| `4904962216` | `ConsoleInput.cs` | Fixed | Reset `Active` if line-editor startup fails.<br>Restore the inactive state on editor startup failure. |
| `4905000219` | `DedicatedServer.cs` | Fixed | `-convertonly` can exit with code 0 after a `-pack` file is rejected.<br>Track rejected packs when selecting the conversion exit code. |
| `4904962222` | `DedicatedServer.cs` | Fixed | Handle direct startup exceptions in the dedicated server.<br>Handle direct transport failures and preserve dedicated startup cleanup. |
| `4905009852` | `LocalNpcActivity.cs` | Fixed | Refresh the local roster after recruiting relief.<br>Refresh the local patrol roster after successful recruitment. |
| `4905000228` | `NetAdmin.cs` | Partial | Do not fall back to an unmounted grant.<br>Refuse the fallback grant and notify the recipient. A remote issuer still lacks a result channel. |
| `4905000229` | `NetAdminArguments.cs` | Fixed | Reject malformed coordinates after a quoted spawn name.<br>Keep a trailing at clause for coordinate validation even when malformed. |
| `4905000236` | `NetAdminCommands.cs` | Fixed | Keep ship-only suffixes out of assembly coordinates.<br>Attach only the name suffix to an assembly spawn. |
| `4905000239` | `NetAdminCommands.cs` | Fixed | Do not parse a numeric item and count as credits.<br>Preserve internal whitespace when identifying credit rewards. |
| `4905000248` | `NetAdminCommands.cs` | Fixed | Reject non-finite waypoint coordinates.<br>Reject nonfinite waypoint coordinates in both command and event parsing. |
| `4905000233` | `NetAdminCommands.cs` | Fixed | Announce a kill only after it takes effect.<br>Announce only the order sent, since execution is asynchronous. |
| `4905000243` | `NetAdminCommands.cs` | Fixed | Cap each credit amount before adding it.<br>Cap each credit operand before addition. |
| `4905000245` | `NetAdminCommands.cs` | Fixed | Validate the timer duration before narrowing it to `int`.<br>Compute durations in long and cap before conversion. |
| `4905000249` | `NetAdminCommands.cs` | Fixed | Reject invalid mute durations instead of muting for the session.<br>Reject nonpositive, invalid and nonfinite explicit mute durations. |
| `4905000253` | `NetAdminStanding.cs` | Fixed | A refused `/standing` move can change the profile, and a retry applies it again.<br>Remove unsaved move requests and distinguish persisted pending changes from refusals. |
| `4905000256` | `NetArena.cs` | Fixed | Remove all timed-out players before deciding a forfeit.<br>Remove every unready entrant before evaluating the remaining match. |
| `4905000259` | `NetCommands.cs` | Fixed | Allow `/flightmodel` without arguments.<br>Allow the flight model query without arguments. |
| `4905000266` | `NetCommandsRunning.cs` | Fixed | Tell the player when a command cannot be sent.<br>Show a notice when the network cannot send a command. |
| `4905000274` | `NetCommandsSelectors.cs` | Fixed | Handle `/g` without a network state in single player.<br>Route global chat locally when there is no network state. |
| `4905000271` | `NetCommandsSelectors.cs` | Fixed | Build the event roster once per target selection.<br>Lazily share one event roster across the selection. |
| `4905005089` | `NetCoop.cs` | Fixed | Do not start a new campaign if the crew profiles cannot be archived.<br>Abort startup if the previous crew cannot be staged safely. |
| `extra-B16-netcrate` | `NetCrate.cs` | Fixed | NetCrate.ReadData cuts mod crate model keys at the "\|"<br>Split the payload into at most six fields so model separators survive. |
| `4905005092` | `NetCrate.cs` | Fixed · **Corrected** | A former owner's capture does not notify the new owner.<br>Reconnect capture reporting when the former owner becomes a remote copy. **Review.** The former remote copy retained its capture-report callback after promotion to owner. Remove that callback on promotion and let loss of ownership reinstall it. |
| `4905000277` | `NetCrate.cs` | Partial | Authorization Bypass<br>Require the claimant to remain in orbit at capture. The server lacks a reliable current tractor range and some tractors have unlimited range. |
| `4905000281` | `NetCrate.cs` | Fixed · **Corrected** | Remote copies of a shared crate never refresh their loot.<br>Refresh existing remote loot when the replicated payload changes. **Review.** A payload arriving with ownership could be parsed without refreshing the still-remote crate. Refresh based on the copy's remote flag through the handoff before publishing the new owner's loot. |
| `4905000285` | `NetCrate.cs` | Fixed | The 480-character loot cap does not leave room for the header and model key.<br>Budget UTF-8 header, delimiter and model bytes before adding whole loot entries. |
| `4905000291` | `NetDirectSecurity.cs` | Fixed | Denial of Service<br>Apply the per-source allowance before consuming shared capacity. |
| `4905005101` | `NetDistress.cs` | Fixed | Limit the assistance arrival pose to the trip that requested it.<br>Clear the assistance target on changed destination, other arrival or shutdown. |
| `4905005105` | `NetFactionBounties.cs` | Fixed | Report queued standing changes as pending, not rejected.<br>Report retained reputation work as pending and discourage retries. |
| `4905005110` | `NetFactionBounties.cs` | Fixed | Bound the history retained for active bounties.<br>Aggregate expired kills into reward counters and preserve them across failed pardons. |
| `4905005116` | `NetFactionBounties.cs` | Skipped | Journal bounty payouts before removing the contracts.<br>Safe replay needs durable payment IDs across the profile and bounty stores including the host. The current credit API cannot guarantee once-only settlement. |
| `4905005120` | `NetFactionBounties.cs` | Partial | Make the treasury debit and bounty funding recover together.<br>Retain failed treasury refunds for retry and surface the failure. Crash recovery still needs a shared journal across both stores. |
| `4905005125` | `NetFactionsClient.cs` | Fixed | Settle the toll before marking the visit as paid.<br>Wait for server acceptance before deducting client credits and publishing payment for the visit. |
| `4905005128` | `NetFactionsCommands.cs` | Partial | Do not confirm a rank change when the faction save fails.<br>Roll back rank, leader, membership and claim edits on save failure and retry dirty data. Removal and disband still involve independent station transactions. |
| `4905009861` | `NetFactionsSieges.cs` | Fixed | Base surrender on what happened to the last pilot.<br>Use observed deaths when deciding whether the final departure was a surrender. |
| `4905009873` | `NetFactionsSieges.cs` | Fixed | Publish defence escalation when the step changes.<br>Republish when the escalation step changes even without a roster change. |
| `4905009878` | `NetFactionsSieges.cs` | Fixed | Reserve a claim slot for the pending siege.<br>Include pending outgoing sieges in the claim limit. |
| `4905009888` | `NetFactionsSieges.cs` | Fixed | Reject an invalid station argument instead of editing the current dock.<br>Reject a malformed explicit garrison station. |
| `4905009890` | `NetFactionsSieges.cs` | Fixed | Disband the live garrison when upkeep fails.<br>Clear active and returning defenders on unpaid upkeep. |
| `4905009867` | `NetFactionsSieges.cs` | Fixed | Enforce the final meeting deadline before starting a fight.<br>Enforce expiry before starting a fight. |
| `4905005144` | `NetFactionsTerritory.cs` | Fixed | Record qualifying docks when they happen.<br>Record controlled pilots entering a qualifying dock between periodic scans. |
| `4905005149` | `NetFactionsTerritory.cs` | Fixed | Do not award an expiring claim before the siege is armed.<br>Require an armed siege before transferring an expiring claim. |
| `4905005155` | `NetFactionsTolls.cs` | Fixed | Percentage tolls accept a payer-chosen amount, so a peer can underpay.<br>Compute the toll from the server balance, require a matching quote and prevent duplicate visit payments. |
| `4905005159` | `NetFactionsTolls.cs` | Fixed | Reject an invalid explicit station in `/faction vat`.<br>Reject a malformed VAT station. |
| `4904962228` | `NetGameAddresses.cs` | Fixed | Suggest a port only if its successor is also free.<br>Require both consecutive UDP ports to be available for suggestions. |
| `4904962231` | `NetGameAddresses.cs` | Fixed | Reject IPv6 literals until direct hosting supports IPv6.<br>Reject IPv6 literals and normalize mapped IPv4 literals. |
| `4904962237` | `NetGameHosting.cs` | Fixed | Do not rotate co-op saves before the host can start.<br>Preflight ports and restore staged crew data on failed startup. Filesystem errors during finalization leave recovery data and a warning. |
| `4904962241` | `NetGameHosting.cs` | Fixed | Apply the configured economy to dedicated sessions.<br>Set both economy contexts and reset cached data before dedicated play. |
| `4905000296` | `NetGameRelay.cs` | Fixed | Relay allocations can request more than the 100-connection maximum.<br>Reject Relay requests above 100 remote connections. |
| `4905005171` | `NetGunner.cs` | Fixed | A gunner can stay in space after the pilot docks.<br>Handle docking separately from the pilot being in space. |
| `4905005166` | `NetGunner.cs` | Fixed | Clear a mount's cached input when its gunner changes.<br>Bind cached input and relayed messages to the gunner occupying each mount. |
| `4905005174` | `NetHangar.cs` | Fixed | Remove the equipment cache entry when a guest disconnects.<br>Destroy cached guest equipment and remove its entry on departure. |
| `4905005180` | `NetHooksInstaller.cs` | Fixed | Use the event respawn timer when an event respawn is active.<br>Give an active event respawn priority. |
| `4905000304` | `NetKnownPlayers.cs` | Fixed | Track whether this call inserted the player.<br>Only remove records inserted by the failed Remember call. |
| `4905005191` | `NetLead.cs` | Fixed | Clear the launch countdown when a pilot leaves formation.<br>Clear countdown and dock state on formation departure. |
| `4905005185` | `NetLead.cs` | Fixed | Expire an opt-out when the selected leader changes.<br>Expire opt-outs on leader changes. |
| `4905000310` | `NetLobby.cs` | Fixed | Do not truncate the serialised mod requirements.<br>Use the existing no-mod fallback when requirements exceed the 2000-character lobby limit. |
| `4905000313` | `NetLobby.cs` | Fixed | Initialise the cache from the values sent during creation.<br>Cache the values captured for the creation request. |
| `4905000317` | `NetLobby.cs` | Fixed | Update the cached values only after the lobby update succeeds.<br>Update the cache only after a successful update for the same generation. |

### 14-net-multiplayer-2

**Replication, stations and profiles**. Gate requests check admission. NPC deliveries track the ore, station checks include pending factory output, and account recovery protects the good backup.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905000321` | `NetModeration.cs` | Fixed | Failed ban and unban writes still report success.<br>Save failures now roll back the in-memory ban change and report failure without kicking the target. |
| `4905000325` | `NetMods.cs` | Fixed · **Corrected** | Do not silently cut the installed mod inventory.<br>Installed mod lists no longer truncate entries silently; oversized inventories produce an explicit refusal. **Review.** The 16000 character limit exceeded the replicated session string capacity. Restored the 4000 limit and retained explicit overflow handling. |
| `4905009901` | `NetNpcActivity.cs` | Fixed · **Corrected** | A route ore change can credit the old route's delivery total as the new ore.<br>NPC route identity and receipt keys now include the ore item. **Review.** The mixed array had no inferred element type and a group could still transfer its cumulative deliveries between ores. Added OreItem to Group in Assets/Scripts/Runtime/Net/Multiplayer/NpcActivity.cs and matched it in both simulations. Typed the receipt array explicitly and included patrol and ore. Legacy groups without ore identity cannot credit a new ore. |
| `4905009904` | `NetNpcAmbientActivity.cs` | Fixed | Do not count dead pilots against relief capacity.<br>Relief capacity now counts only living ambient ships. |
| `4905005201` | `NetOrbit.cs` | Fixed · **Corrected** | Close the raid wave even if an NPC kills the last raider.<br>Raider waves now close and reset even when the final raider is killed by an NPC. **Review.** An NPC finishing the wave still discarded player kills. Count only credited kills and run the same final report and reset for every last kill. |
| `4905005205` | `NetOrbit.cs` | Fixed · **Corrected** | Validate the final spawn point against every peer's view.<br>Out-of-sight fallback placement now iteratively pushes the candidate away from remaining peer view cones. **Review.** The bounded fallback could still leave a point visible. Move above every viewer's sight range if the initial passes fail. |
| `4905005207` | `NetOrbit.cs` | Fixed · **Corrected** | A late part description detaches that part from its capital ship.<br>Capital adoption waits for handed-over descriptions so late-arriving parts remain attached. **Review.** A described part could be adopted while its host was deferred. Wait for outstanding ship descriptions before adopting hosts and parts together. |
| `4905005211` | `NetOrbitWorld.cs` | Fixed · **Corrected** | Preserve the event's initial ally allocation across authority transfers.<br>Ally spawning is now tracked in replicated world-event state across authority transfers. **Review.** Repeated ticks could spawn more allies before server acknowledgement. Kept a per-event local guard and checked existing allies alongside the server flag. |
| `4905005219` | `NetOrbitWorld.cs` | Fixed | Wait for the wave's kills before spawning the boss.<br>Boss spawning now waits for the event budget to be killed. |
| `4904955808` | `NetPlayer.cs` | Fixed | Mark a join as announced only when chat shows it.<br>Quiet rejoins are suppressed only when the preceding leave notice was also suppressed. |
| `extra-B29-admission` | `NetPlayerCombat.cs` | Fixed | Four jumpgate server RPCs skip the NetAdmission check<br>All four jumpgate RPCs now check admission, and the scanner handles multiline declarations. |
| `4904955812` | `NetPlayerCombat.cs` | Fixed | Authorization Bypass<br>Player hits now require a registered single-use shot and server-validated weapon damage. |
| `4904955820` | `NetPlayerCombat.cs` | Fixed · **Corrected** | Authorization Bypass<br>PvP permission is checked server-side before hit and bounty evidence is recorded. **Review.** Static ServerPvpWith read instance members. Made the method an instance member. |
| `4904955826` | `NetPlayerEquipment.cs` | Fixed | Decode sentry snapshots only when the value changes.<br>Sentry descriptions are decoded only when the replicated value changes. |
| `4904955828` | `NetPlayerGunner.cs` | Fixed | Return `null` for an empty turret mount.<br>Turret lookup now returns no display when the nearest child is not at the requested mount. |
| `4904955834` | `NetPlayerLoadout.cs` | Fixed · **Corrected** | Authorization Bypass<br>Gate combat now validates weapons against saved equipment and built-in weapons. **Review.** The EMP fallback bound to the inner if and reused the loop variable. Missing profiles and built-ins still relied on replicated state. Braced the loops, required profile equipment in profile mode and checked the saved hull including the host snapshot. |
| `4904955841` | `NetPlayerModel.cs` | Fixed · **Corrected** | Disable model-dependent collision when the prefab is missing.<br>Missing prefabs disable collision and targeting until a valid model is rebuilt. **Review.** Visibility and look updates could reactivate stale collisions or use destroyed model components. Clear the model reference and gate visibility, target, collision and look updates until rebuild. |
| `4904960562` | `NetPlayerOrbitalCombat.cs` | Fixed | Do not make structure damage depend on an unreliable fire packet.<br>Shot registration RPCs are reliable for player and proxy combat. |
| `4904955851` | `NetPlayerState.cs` | Fixed | Authorization Bypass<br>Server cargo-spoof chance is derived from the saved equipment rather than the owner-written value. |
| `4905033681` | `NetPlayerStationAccess.cs` | Fixed | Check the effective faction defaults before reporting owner-only access.<br>Owner-only access is treated as unchanged only when all effective defaults already match. |
| `4905033686` | `NetPlayerStationEconomy.cs` | Fixed | Check module cost overrides against the donation stock limit.<br>Configured construction projects exceeding the donation stock limit are rejected. |
| `4905033691` | `NetPlayerStationFacilityRace.cs` | Fixed | Authorization Bypass<br>Race exemptions now remove all sibling-account entries. |
| `4905033710` | `NetPlayerStationFactionStock.cs` | Fixed | Keep obsolete legacy stock from blocking new donations.<br>Legacy migration skips obsolete materials and respects the station stock cap. |
| `4905033715` | `NetPlayerStationGovernance.cs` | Fixed · **Corrected** | Merge duplicate bans when converting builder authority.<br>Converted builder bans are deduplicated by account, faction, and source. **Review.** The ban key used a string fallback on a boolean. Used a typed tuple of account, faction flag and source. |
| `4905033720` | `NetPlayerStationGovernance.cs` | Fixed | Allow owners to revoke grants after a faction change.<br>Opposing-faction checks now allow owners to revoke or inherit prior grants. |
| `4905033728` | `NetPlayerStationGovernance.cs` | Fixed | Honour delegated construction permissions at individual stations.<br>Individual stations now honor delegated construction permissions. |
| `4905033729` | `NetPlayerStationGovernance.cs` | Fixed | A dissolved faction can leave a station with no owner and no recovery route.<br>Ownerless faction-dissolution stations are opened for public claim. |
| `4905038720` | `NetPlayerStationJumpgates.cs` | Fixed | Authorization Bypass<br>Sponsored gates are detached from an owner’s faction when that owner departs. |
| `4905033734` | `NetPlayerStationJumpgates.cs` | Fixed | Convert owner-only access when a gate transfers to a faction.<br>Owner-only gate access converts to owning-faction access on faction transfer. |
| `4905033738` | `NetPlayerStationJumpgates.cs` | Fixed | Do not attach reclaimed gates to a sponsor during migration.<br>Legacy gate migration now distinguishes intentional -1 reclamation markers from missing zero values. |
| `4905038726` | `NetPlayerStationJumpgates.cs` | Fixed | Exclude gates with inherited race denials from public NPC routes.<br>Public NPC routes exclude gates denied by inherited faction race policy. |
| `4905033743` | `NetPlayerStationJumpgates.cs` | Fixed · **Corrected** | Show EMP shutdown in the gate status.<br>Jumpgate status now reports EMP shutdown and disabled states accurately. **Review.** The fixer attributed the gate status change to 4905038743. Matched the existing change to pack ID 4905033743 in this report. No code change needed. |
| `4905038739` | `NetPlayerStationMarket.cs` | Fixed | Allow cancellation when there is no escrow to refund.<br>Zero-escrow legacy orders can now be cancelled through a registry-only transaction. |
| `4905038746` | `NetPlayerStationMarket.cs` | Fixed | Use the same pilot identity when saving and applying a tax rule.<br>Market rules consistently resolve sibling characters as one station account. |
| `4905038755` | `NetPlayerStationMarket.cs` | Fixed | Synchronise online credits after a completed bank transfer.<br>Credit deltas are sent after successful bank transactions regardless of journal cleanup state. |
| `4905038784` | `NetPlayerStationMarket.cs` | Fixed | Allow a cargo return when station storage cannot accept the listing.<br>Listing cancellation falls back to cargo when authorised storage cannot accept the goods. |
| `4905038735` | `NetPlayerStationMarket.cs` | Fixed | Preserve excess escrow when the last unit is sold.<br>Buy orders with surplus escrow are rejected as invalid rather than silently losing funds. |
| `4905038758` | `NetPlayerStationMarket.cs` | Fixed | Resolve NPC tax rules once per listing.<br>NPC market policy percentages are resolved once per listing purchase. |
| `4905038768` | `NetPlayerStationMarket.cs` | Fixed | Display stable IDs in market status and listing receipts.<br>Marketplace status and creation receipts now expose stable listing IDs consistently. |
| `4905038772` | `NetPlayerStationMarket.cs` | Fixed · **Corrected** | Keep the property-recovery catalogue separate from the trading catalogue.<br>Property-recovery catalogues no longer advertise normal trading without full station access. **Review.** Recovery-only users could still see other sellers' listings. Require full station context for marketplace visibility and trading while preserving own listings. |
| `4905038780` | `NetPlayerStationMarket.cs` | Fixed | Do not advertise goods listing without station storage capacity.<br>Goods listing is advertised only when station storage exists. |
| `4905033747` | `NetPlayerStationModules.cs` | Fixed · **Corrected** | Record that cargo and storage have fully funded the timed project.<br>Cargo and storage installation now mark all active project materials delivered before timed construction. **Review.** The rollback snapshot dereferenced materials before validation. Capture delivered quantities after validating the cargo requirements. |
| `4905033750` | `NetPlayerStationModules.cs` | Fixed | Do not drop an escrow refund notice when journal cleanup fails.<br>Refund notifications and profile refreshes no longer depend on journal deletion succeeding. |
| `4905033752` | `NetPlayerStationModules.cs` | Fixed · **Corrected** | Enforce the same clearance for defence and structural module plans.<br>Defense and structural module placement now share hit-radius clearance checks. **Review.** Reverse placement used smaller distances and skipped some module types. Check the same defense clearance for all module types in either placement order. |
| `4905033758` | `NetPlayerStationModules.cs` | Fixed | Use the stock combat target when a saved exterior is unavailable.<br>Missing saved exteriors now fall back to stock combat models. |
| `4905033768` | `NetPlayerStationOwnership.cs` | Fixed · **Corrected** | A nominated successor without Visit cannot dock to accept recovery.<br>Pending recovery recipients receive docking permission until the transfer expires. **Review.** The transfer exception bypassed combat closure. Keep the combat closure in force for pending successors. |
| `4905033772` | `NetPlayerStationOwnership.cs` | Fixed | Reset local race access policy on voluntary handover.<br>Voluntary ownership handover clears local race rules and exemptions with rollback support. |
| `4905038792` | `NetPlayerStationProduction.cs` | Fixed | Check the item-type limit after subtracting the inputs.<br>Factory and refinery type-limit checks account for input stacks consumed by the operation. |
| `4905038794` | `NetPlayerStationProduction.cs` | Fixed · **Corrected** | Reserve storage space for accepted factory jobs.<br>Pending factory outputs are reserved in storage capacity and type checks. **Review.** Other production jobs, refining and marketplace returns could still consume reserved storage. Include outstanding factory units and item types in those capacity checks. |
| `4905038796` | `NetPlayerStationProduction.cs` | Fixed | Authorization Bypass<br>Repeat orders now require the creator to retain construction authority. |
| `4905038788` | `NetPlayerStationProduction.cs` | Fixed | Keep paused dry-dock jobs visible.<br>Paused dry-dock jobs remain visible with paused status and frozen remaining time. |
| `4905033776` | `NetPlayerStationSecurity.cs` | Fixed · **Corrected** | Denied visitors can remain docked after the removal notice.<br>Forced launches are deferred and retried when the additive station scene becomes available. **Review.** The fixer attributed the launch retry change to 4905038776. Matched the existing change to pack ID 4905033776 in this report. No code change needed. |
| `4905038799` | `NetPlayerStationShipMarket.cs` | Fixed · **Corrected** | Refresh the seller's fleet after the saved fleet changes.<br>Fleet refresh waits for profile targets to apply and is repeated after deferred recovery. **Review.** A full refresh on ordinary commits could duplicate caller deltas and deferred settlements could return stale profiles. Refresh stored-ship controllers after successful recovery and defer immediate settlement updates while blocked. |
| `4905038805` | `NetPlayerStationStorage.cs` | Fixed | Calculate owned quantities once per storage snapshot.<br>Storage snapshots tally owned lots once instead of normalizing once per stack. |
| `4905033780` | `NetPlayerStationTransactions.cs` | Fixed · **Corrected** | Keep the registry available when only journal deletion fails.<br>Completed journals no longer block the registry when only cleanup deletion fails. **Review.** Completed journals still blocked saves and a pending recovery could allow a stale mutation to proceed. Distinguish incomplete work from cleanup across saves and retries. Require a fresh mutation after recovery. |
| `4905033774` | `NetPlayerStations.cs` | Fixed | Tell players to dock at the new construction site.<br>Construction messaging now directs players to dock at the construction site. |
| `4905038810` | `NetProfileClient.cs` | Fixed | Reset freight result tracking when a connection starts.<br>Freight and wreck sequence state resets whenever a connection begins. |
| `4905043453` | `NetProfileClient.cs` | Fixed | Reject oversized snapshots before returning an upload sequence.<br>Oversized uploads and profile transfers now fail explicitly before sending unusable chunks. |
| `4905033784` | `NetProfiles.cs` | Fixed · **Corrected** | Preserve the good account backup when the primary is corrupt.<br>Corrupt account indexes are quarantined and recovered from the untouched backup when possible. **Review.** A copy error discarded an already parsed backup and allowed an empty index to replace it. Retain the parsed account index if copying it back fails. |
| `4905033788` | `NetProfiles.cs` | Fixed | Pruning can remove a profile that a pending station journal still needs.<br>Profile pruning is deferred while station transactions may still need those accounts. |
| `4905033790` | `NetProfiles.cs` | Fixed | Retry pending-death cleanup after a successful settlement.<br>Pending-death cleanup failures remain retryable and do not report settlement as complete. |
| `4905033793` | `NetProfiles.cs` | Fixed | Keep asset recovery scheduled after a temporary read failure.<br>Asset recovery entries remain scheduled after transient profile read failures. |
| `4905033800` | `NetProfiles.cs` | Fixed | Reject oversized profiles before sending a transfer header.<br>Oversized profile packs now return failure and server transfer rejects them with a clear reason. |
| `4904955857` | `NetProxy.cs` | Fixed | Do not clear the live NPC route to shorten its replica description.<br>Route-less proxy descriptions are encoded from a clone without mutating the live NPC route. |
| `4904955860` | `NetProxy.cs` | Fixed | Authorization Bypass<br>Proxy weapon damage requires a registered single-use shot and untyped collision damage is capped. |
| `4904955867` | `NetProxy.cs` | Fixed | Authorization Bypass<br>Derelict hacking now requires the sender to be within docking range. |
| `4904960566` | `NetProxy.cs` | Fixed | Keep dead-proxy cleanup retryable.<br>Dead proxy cleanup remains retryable when the despawn bucket is temporarily exhausted. |
| `4905437884` | `MultiplayerSecurityTests.cs` | Fixed | Do not silently skip server RPC signatures.<br>The RPC scanner now covers multiline signatures and requires exact declaration coverage; the four missing guards were added. |

### 15-net-multiplayer-3

**Trading and world events**. Shot tracking handles reused IDs. Trade retries preserve acceptance of unchanged offers. World state flushes on shutdown, and completed events avoid duplicate settlement.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905038811` | `NetProfilesConsole.cs` | Partial | Make a failed character deletion recoverable after restart.<br>Retry the rollback and resume faction departures from committed tombstones on startup. A persistent disk failure can still leave the in-memory and saved selections different. |
| `4905038814` | `NetProfilesConsole.cs` | Fixed | Restore the starting worth when identity setup retries.<br>Restore worth from the previously saved origin profile on retry. |
| `4905038817` | `NetProfilesConsole.cs` | Fixed | Authorization Bypass<br>Check the target profile and device ban before changing either account. |
| `4905038819` | `NetProfilesConsole.cs` | Fixed | Persist the device link before consuming the code.<br>Stage device changes, roll back a failed index write and consume the code only after success. |
| `4905038830` | `NetProfilesConsole.cs` | Fixed | Do not report a console deletion before the index records it.<br>Commit removal before disconnecting clients or archiving files. |
| `4905038833` | `NetProfilesConsole.cs` | Fixed | Keep the account active if its archive cannot be written.<br>Archive both metadata and available save data before committing removal, and count committed removals only. |
| `4905038837` | `NetProfilesConsole.cs` | Fixed | Do not delete the only remaining save during pruning.<br>Archive the backup when it is the only remaining save. |
| `4905038843` | `NetProfilesConsole.cs` | Fixed | Keep the archive until the restored account is committed.<br>Retain the archive through the index write, undo failed insertion and warn on cleanup failure. |
| `4905038824` | `NetProfilesConsole.cs` | Fixed | The leaderboard can omit a recorded arena win.<br>Include win-only pilots without summing potentially large counters. |
| `4905043456` | `NetProfilesSignIn.cs` | Fixed | Denial of Service<br>Use verified admission identity for registration throttling and reclaim expired histories at a 4096-key limit. |
| `4905043462` | `NetProfilesSignIn.cs` | Fixed | Persist a new account before issuing its token.<br>Require the initial account index write before issuing credentials. |
| `4905043467` | `NetProfilesSignIn.cs` | Fixed · **Corrected** | Keep the requested handover target until promotion succeeds.<br>Keep the selected target through failed promotion, including upload, disconnect and timeout paths. **Review.** Disconnect fallback could still bypass a pending handover. Guarded the fallback with the same pending-target check as Tick. |
| `4904960570` | `NetServerSettings.cs` | Fixed | Tell the administrator when a live change was not saved.<br>Report when a live setting cannot be persisted. |
| `4904955874` | `NetShotMirror.cs` | Fixed | Reset the primary sound selection when the loadout changes.<br>Reset the primary sound selection on replicated equipment, scene and mirror changes. |
| `4904960573` | `NetShotMirror.cs` | Partial | Expire only the projectile that produced the blast.<br>Limit visual expiry to the blast radius. Two overlapping shots still need an explicit ID on the blast message for exact attribution. |
| `4904960575` | `NetShotRegistry.cs` | Skipped | Do not accept a cancelled shot's hit after its record is pruned.<br>Shot registration is unreliable and hit delivery is reliable. Rejecting every missing registration loses valid hits, and distinguishing untagged effects requires a protocol change. |
| `4904960579` | `NetShotSender.cs` | Fixed | Do not evict a live shot when an earlier shot used the same ID.<br>Use a per-sender serial so an old queue entry cannot remove a newer shot. |
| `4905033802` | `NetSquad.cs` | Fixed | Keep the invitation available if the server refuses the join.<br>Leave pending invitations for the existing membership, decline and expiry checks. |
| `4904960586` | `NetState.cs` | Fixed | Remove stale-object timestamps when another path despawns the object.<br>Drop timestamps for objects absent from the spawn registry. |
| `4905033806` | `NetStateCareer.cs` | Fixed | Do not switch squads when `LeaveSquad` refuses the leave.<br>Stop if leaving did not clear the squad or joining failed. |
| `4904960590` | `NetStateCoop.cs` | Fixed | Denial of Service<br>Keep the first open timestamp, throttle opens and always permit closure. |
| `4904960592` | `NetStateMissions.cs` | Partial | Settle each random-event instance only once.<br>Consume a matching spotted event once and clear it on orbit or runner loss. The runner can still report another spotting without a server-issued instance ID. |
| `4905033809` | `NetStateMissions.cs` | Fixed | Denial of Service<br>Limit live mission records to eight per member and defer inserting empty lists until registration succeeds. |
| `4904960603` | `NetStateOrbits.cs` | Fixed | Authorization Bypass<br>Check the current owner and selected runner for inherited objects. |
| `4904960594` | `NetStateOrbits.cs` | Fixed | Denial of Service<br>Recheck admission and the current object cap at actual spawn. |
| `4904960609` | `NetStateOrbits.cs` | Fixed | Authorization Bypass<br>Elect the hangar runner consistently and consume only requested snapshots from that runner within ten seconds. |
| `4904960620` | `NetStateSocial.cs` | Fixed | Information Disclosure<br>Send local chat only to matching station, location and instance recipients. |
| `4904960627` | `NetStateSocial.cs` | Fixed | Require a verified death before announcing a kill.<br>Wait up to five seconds for recorded death or fatal hull and consume the report once before scoring. |
| `4904960631` | `NetStateStock.cs` | Skipped | Authorization Bypass<br>The legacy market is the only delivery source in standard sessions. Removing it disables those goals, and a verified replacement requires a new cargo settlement path. |
| `4904960636` | `NetStateStock.cs` | Fixed | Validate the trade-in before consuming the reservation.<br>Validate the trade-in before removing its reservation. |
| `4904960641` | `NetStateStock.cs` | Fixed | Return abandoned ship reservations to the dealer.<br>Return abandoned reservations only to the shipment that granted them and refresh stock. |
| `4904960650` | `NetStock.cs` | Fixed | Preserve resale counts when carrying rare stock into a new shipment.<br>Carry capped resale counts alongside rare stock, with managed rows replaced by the ledger. |
| `4904960653` | `NetStock.cs` | Skipped | Authorization Bypass<br>Legacy sales lack a profile transaction and quote. The journal path currently only supports managed commodities, so redirecting ordinary sales would disable them. |
| `4904960657` | `NetStock.cs` | Fixed | Do not remove a fresh dealer row when an earlier reservation completes.<br>Treat a reserved hull as already removed and attach a shipment token to returns. |
| `4904960643` | `NetStock.cs` | Fixed | A refused purchase refund can overflow before it reaches credits.<br>Widen the price product before adding credits with saturation. |
| `4904960661` | `NetTrade.cs` | Skipped | Verify the cargo debit on the server before settling the trade.<br>Both cargo legs and the clients' provisional hold changes need one coordinated settlement. A second server debit alone risks double charging. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4904960665` | `NetTrade.cs` | Partial | Restore paid cargo when the payer disconnects.<br>Reject provisional profile uploads during payment. A later upload racing cancellation or an unsaved starting hold still needs durable cargo reconciliation. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4905033814` | `NetTrade.cs` | Partial | Keep a durable credit obligation if the profile write fails.<br>Block payment while profile writes are suspended. A failure after payment starts still requires durable, replay-safe obligations across profiles. **Since 24 December** the server settles this itself, in [PR #32](https://github.com/DuIslingr/Galaxy-on-Fire-2-Unity-Remake/pull/32). |
| `4904960668` | `NetTradeClient.cs` | Fixed · **Corrected** | Send a reverted draft if a different offer is still in flight.<br>Serialize draft changes behind the outstanding acknowledgement so a reverted draft survives stale state. **Review.** A dropped offer could leave all subsequent edits waiting indefinitely. Retry the outstanding offer and acknowledge unchanged offers without resetting acceptance. |
| `4904960675` | `NetVoice.cs` | Fixed | Voice stays off after Vivox fails to recover the connection.<br>Detect lost Vivox login, clear the session through Stop and retry after five seconds. |
| `4904960679` | `NetVoice.cs` | Skipped | Broken Authentication<br>Display names cannot establish identity. A client-reported mapping alone cannot prove Vivox ownership and a trusted binding needs authentication service support. |
| `4904960685` | `NetVoice.cs` | Fixed | Recheck the requested channel before unmuting after the channel-selection await.<br>Mute on channel loss or change during selection and recheck the desired, ready channel after awaiting transmission mode. |
| `4905043487` | `NetWorld.cs` | Fixed | Count committed server-priced sales towards delivery goals.<br>Count committed negative player cargo deltas toward delivery goals. |
| `4905043472` | `NetWorld.cs` | Fixed | Keep world changes dirty until the write succeeds.<br>Only clear dirty state after a successful persistent write or an in-memory session save. |
| `4905043477` | `NetWorld.cs` | Fixed | Flush dirty world state on normal server shutdown.<br>Flush before server shutdown clears profile flags and again on despawn if needed. |
| `4905043479` | `NetWorld.cs` | Fixed | Preserve rewards that offline pilots have not collected.<br>Combine offline rewards by pilot when totals fit and preserve excess entries instead of discarding them. |
| `4905043489` | `NetWorld.cs` | Fixed | Reject contributions after the phase deadline.<br>Check the phase deadline in the shared contribution path. |
| `4905043496` | `NetWorldBoard.cs` | Fixed | Keep the complete world snapshot within the transport limit.<br>Trim the serialized snapshot to 4000 UTF-8 bytes, preferring live climaxes, and cache only accepted payloads. |
| `4905043502` | `NetWorldBoard.cs` | Fixed | Keep live phases bound to the definition they started with.<br>Retain the operation definition through the current phase and pick up replacement rules at the next phase. |
| `4905043492` | `NetWorldBoard.cs` | Fixed | Clear last week's results after an empty week.<br>Clear prior winners on every weekly rollover. |
| `4905043499` | `NetWorldBoard.cs` | Fixed | Keep the current operation if its replacement cannot start.<br>Keep the active operation until replacement definition and station checks succeed. |
| `4905048106` | `NetWorldChest.cs` | Fixed | Authorization Bypass<br>Bind charges to the issuing client and pilot before consuming a reply. |
| `4905048110` | `NetWorldChest.cs` | Fixed | Calculate sponsor boosts in bulk and announce once.<br>Calculate sponsor steps in bulk, bound the resulting duration to TimeSpan range and announce once. |
| `4905043507` | `NetWorldChest.cs` | Fixed | Reconcile charges that were paid before the reply arrived.<br>Keep expired charge records for 120 seconds to refund a late paid reply once. |
| `4905043510` | `NetWorldDefs.cs` | Fixed | Keep the previous operation when an override fails validation.<br>Retain superseded definitions through cross-file validation and resolve the newest valid candidate. |
| `4905043515` | `NetWorldDefs.cs` | Fixed | Validate the per-player battle budget.<br>Clamp the per-player budget to 0 through 2000. |
| `4905043518` | `NetWorldDefs.cs` | Fixed | Reject numeric delivery item IDs that do not exist.<br>Check the resolved numeric delivery item against the session database. |
| `4905043523` | `NetWorldEvents.cs` | Fixed | Use the final event station for conflict checks and announcements.<br>Use the effective station for skirmish conflicts and announcements. |
| `4905043526` | `NetWorldEvents.cs` | Fixed | Do not settle a completed climax again after reload.<br>Handle ended events before definition lookup and require a waiting operation for climax settlement. |
| `4905043533` | `NetWorldEvents.cs` | Fixed | A restarted server can record a win for an interrupted graph event.<br>Treat a saved running graph as interrupted on restart and cancel without a win. |
| `4905043530` | `NetWorldEvents.cs` | Fixed | Count only presence during the running event.<br>Exclude starting and expired ticks and limit presence credit to two seconds per update. |
| `4905043536` | `NetWorldHeist.cs` | Fixed | Do not award escort points to docked squadmates.<br>Require an escort to be in space at the delivery station. |
| `4905048117` | `NetWorldMarket.cs` | Fixed | Count pending listings against the seller's limit.<br>Count pending sell payments toward each seller's listing cap. |
| `4905048120` | `NetWorldMarket.cs` | Fixed | Reject an invalid explicit purchase quantity.<br>Reject explicit quantities outside available units or malformed syntax. |
| `4905048125` | `NetWorldMarket.cs` | Fixed | Do not persist an in-flight reservation as sold stock.<br>Compute availability from pending payments separately and decrement persistent amounts only on successful payment. |
| `4905048130` | `NetWorldMarket.cs` | Fixed | Calculate seller proceeds in integer credits.<br>Calculate the seller's 95 percent share using integer credits rounded down. |
| `4905048134` | `NetWorldMarket.cs` | Fixed | Do not evict the only record of an unresolved refund.<br>Retain late payment records for 120 seconds and limit each client to 16 outstanding requests. |
| `4905043540` | `NetWorldNemesis.cs` | Fixed | PvP deaths can still raise a nemesis.<br>Keep the PvP marker until the fatal pose has been processed or the pilot leaves space. |
| `4905043541` | `NetWorldNemesis.cs` | Fixed | Use a stable target ID for bounty payments.<br>Display and validate active event IDs instead of changing list positions. |
| `4905043564` | `NetWorldOperations.cs` | Fixed | Keep the climax at the operation station.<br>Keep climax events at the operation station. |
| `4905043545` | `NetWorldOperations.cs` | Fixed | Handle `/world op next` during a climax.<br>Explain why next cannot advance a pending climax. |
| `4905043551` | `NetWorldOperations.cs` | Partial | Resolve the old climax before replacing an operation.<br>Retire the prior climax and record its operation as lost when a valid replacement starts. Running external graphs have no scoped cancellation here. |
| `4905043555` | `NetWorldOperations.cs` | Fixed | Preserve the configured target at scale 1.<br>Scale using double precision before rounding. |
| `4905043560` | `NetWorldOperations.cs` | Fixed | Use the exact counters to decide whether the final goal was met.<br>Use exact counters for success and double precision for tiers. |
| `4905048141` | `NetWorldRecords.cs` | Fixed | Retain personal bests independently of the top-ten ranking.<br>Persist every personal best while displaying ten leaders. |
| `4905048145` | `NetWorldRecords.cs` | Fixed | Store the board mode instead of inferring it from scores.<br>Write the board mode with scores and infer it only for old rows. |
| `4905048153` | `NpcActivity.cs` | Fixed | Reject snapshots that can reuse a response ID.<br>Reject duplicates and response IDs at or beyond the next allocation. |
| `4905048155` | `NpcActivity.cs` | Fixed | Keep existing NPC groups moving when pilot IDs run low.<br>Check capacity only on recruitment and skip unavailable new raiders while allowing deliveries. |
| `4905048160` | `NpcResponseBoard.cs` | Fixed | Denial of Service<br>Allow only one active response claim per account while accepting idempotent retries. |
| `4905048162` | `NpcResponseBoard.cs` | Fixed | Apply the board limit only when creating a new offer.<br>Resolve existing offers before enforcing limits on creation. |
| `4905038847` | `PlayerIdentity.cs` | Fixed | Retry the race-specific hull lookup when the recorded hull is unusable.<br>Retry the race-specific emergency hull selection before its existing generic fallback. |
| `4905048165` | `WebAdmin.cs` | Fixed | Sensitive Data Exposure<br>Support -websecurecookie on both session creation and expiry for HTTPS deployments. |
| `4905048168` | `WebAdmin.cs` | Fixed | Sensitive Data Exposure<br>Tokenize whitespace before masking password commands in the web log. |
| `4905048180` | `WinConsole.cs` | Fixed | Preserve coalesced key repeats.<br>Return coalesced Windows key repeats before reading the next input record. |

### 16-reference-1

**Conversion and story tools**. Audio and story export share voice lookup rules. Sheet export respects flip settings, empty inputs are reported, and conversion resources are released after errors.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905505934` | `DecompAll.java` | Fixed | Decompiler processes are not shut down when the scripts finish.<br>Dispose both decompiler interfaces in finally blocks. |
| `4905505938` | `DecompAll.java` | Fixed | Close the index if opening the second output fails.<br>Close both output streams on every exit with try-with-resources. |
| `4905505943` | `DecompAll.java` | Fixed | Check both writers before reporting completion.<br>Use buffered writers that propagate write and close failures. |
| `4905505926` | `DumpFunc.java` | Fixed | Validate the function before opening the output.<br>Check for a function before opening output and scope its writer. |
| `4905510506` | `aei.py` | Fixed | Validate the ETC1 payload before decoding.<br>Validate block-rounded ETC1 length and declared payload before decoding. |
| `4905510513` | `aem.py` | Fixed | Include truncated child meshes in the file-level result.<br>Propagate nested truncation to the file result. Tested a cut-short V3 mesh. |
| `4905510520` | `aem2fbx.py` | Fixed | Normalise path separators before mapping resource paths on Windows.<br>Normalize platform separators before rewriting prefixes. |
| `4905510529` | `aem2fbx.py` | Fixed | Handle an empty selection before opening the batch log.<br>Create the output root and report empty input sets. |
| `4905510531` | `build_assemblies.py` | Fixed | Select the existing tuple to prevent a duplicate hull.<br>Retain the original main tuple so fallback layers contain each mesh once. Checked with a two-mesh fixture. |
| `4905510536` | `contrib_immersive_hangars.py` | Fixed | Resolve OBJ indices before accessing the vertex, UV and normal lists.<br>Resolve relative face indices independently for positions, UVs and normals and reject invalid offsets. |
| `4905510544` | `contrib_immersive_hangars.py` | Fixed | Reject a missing required OBJ object before exporting.<br>Reject missing or empty requested pieces before export. |
| `4905510551` | `emu_resources.py` | Fixed | Check guest fill lengths before reserving host memory.<br>Limit fills to 128 MiB within a mapped region and write bounded chunks. |
| `4905510556` | `emu_resources.py` | Fixed | Publish the resource table only after a normal guest return.<br>Require a clean return from emulation and replace the output atomically. |
| `4905510560` | `parse_bins.py` | Fixed | Reject a string length that exceeds the remaining input.<br>Reject truncated length-prefixed strings. |
| `4905510569` | `run_audio.sh` | Fixed | Make the working paths configurable.<br>Use script-relative defaults with environment overrides and check the audio directory. |
| `4905510573` | `run_audio.sh` | Fixed | Return failure when conversion or copying fails.<br>Fail on missing banks, extraction, encoding or copying errors and suppress the completion marker on failure. |
| `4905510577` | `split_spec.py` | Fixed | Isolate malformed images within each conversion job.<br>Catch image failures per file and report all errors before exiting nonzero. |
| `4905515094` | `fev_lgcy.py` | Fixed | Reject music chunks smaller than their header.<br>Reject negative reads and undersized music chunks. Verified malformed comp input. |
| `4905515098` | `combat_tables.py` | Fixed | Hull HP models disagree for campaigns 49, 50, 51, 52 and 56.<br>Apply the campaign hull override before fixed-object and difficulty scaling. |
| `4905515102` | `build_voice_table.py` | Partial | Resolve alternate wave names before filtering voice rows.<br>Share alternate and mapped wave resolution with the story exporter. The generated voice table is outside the authorized tools tree and was not regenerated. |
| `4905510583` | `fev_events.py` | Fixed | Export the exact system IDs in both output modes.<br>Use LGCY system order for text and JSON with a gap-aware fallback. |
| `4905515108` | `portrait.py` | Fixed | Pass `flip` to the sheet portraits.<br>Pass the requested flip setting to every sheet tile. |
| `4905515112` | `radio_tables.py` | Fixed | Reject traces that stop before a return instruction.<br>Report incomplete case traces and refuse to publish partial rows. |
| `4905515113` | `story_table.py` | Fixed | Include German-prefixed filenames in voice resolution.<br>Resolve German-prefixed stems alongside original and alternate names including mapped waves. |
| `4905515115` | `export.py` | Fixed | Reject mismatched recipe arrays before export.<br>Reject unequal blueprint arrays before pairing them. |
| `4905515122` | `export.py` | Fixed | Create the output directory before writing the tables.<br>Create the data output directory before writing. |
| `4905505948` | `inh.py` | Fixed | Read the library from the documented location.<br>Accept a supplied library path and default relative to the script. |
| `4905505951` | `inh.py` | Fixed | Validate the base table before allocating its entries.<br>Require full words and skip missing or excessive base counts with diagnostics. |
| `4905515127` | `mission_tables.py` | Fixed | Handle exhaustion of the eligible mission types.<br>Reset after exhausting eligible types and constrain fallback draws to unused eligible choices. |
| `4905519652` | `evacuation.py` | Fixed | Disable the destruction bonus before ordering the battleship to jump.<br>Disarm the bonus watcher before scripted departure. |
| `4905519656` | `eyes_in_the_dark.py` | Fixed | Convert the six-kilometre radius to game units.<br>Use 96000 units for six kilometres on the HUD. |
| `4905519660` | `highway_robbery.py` | Fixed | Count destroyed freighters, not departed freighters.<br>Hold surviving freighters at route end so departure cannot earn rewards. |
| `4905519664` | `mlib.py` | Fixed | Close the output file before reporting success.<br>Close the output before reporting success. |
| `4905519672` | `signal_fire.py` | Fixed | Relays destroyed just before completion are still paid.<br>Run the same loss checks again just before scoring. |
| `4905519674` | `silent_hunter.py` | Partial | A destroyed spy freighter that was never scanned can stall the mission.<br>Fail an unscanned spy loss with a localized message. Verified generated JSON in memory only since the shipped mission lies outside Reference/tools. |

### 17-reference-2

**Archive, image and source tools**. Image comparisons include alpha. Archive readers check record boundaries. Source splitting verifies enclosing types and generic parameters before combining files.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905519679` | `the_hive.py` | Fixed | The drone counter undercounts launches when several players are in the orbit.<br>Keep per-player scaling and clarify the cap for surviving pilots in the orbit. |
| `4905519683` | `the_twins.py` | Fixed | The bonus can be paid when the twins die more than 30 seconds apart.<br>Require both recorded times to fall within 30 seconds of each other for the bonus. |
| `4905505958` | `disasm.py` | Fixed | Reject unmapped reads instead of inventing instruction bytes.<br>Bound reads to loadable memory, pad only mapped zero-fill space and report invalid input ranges. |
| `4905515135` | `npc_tables.py` | Fixed | Load the systems table once for the orbit simulation.<br>Cache loaded data tables across simulation iterations. |
| `4905505962` | `parse.py` | Fixed | Reject truncated language records before export.<br>Reject short strings and incomplete trailing lengths. |
| `4905515139` | `inventory.py` | Fixed | Read Git paths with NUL delimiters.<br>Read NUL-delimited Git paths throughout inventory, tree and sparse checkout lists. |
| `4905515144` | `lang_map.py` | Fixed | Give empty run arrays an explicit element type.<br>Generate explicitly typed int arrays even for empty alignments. |
| `4905515155` | `original_refs.py` | Fixed | Allow an output filename without a directory.<br>Support writing a bare output filename. |
| `4905515158` | `packs.py` | Fixed | Include alpha in texture classification.<br>Include alpha in both same-size and resized error calculations. |
| `4905515164` | `packs.py` | Fixed | Unreadable audio can compare as an exact match.<br>Treat failed probes and malformed audio as unreadable instead of comparing sentinel durations. |
| `4905515169` | `packs.py` | Fixed | Normalise report asset paths to forward slashes.<br>Store portable slash-separated keys and join path components locally. |
| `4905515172` | `packs.py` | Fixed | Enumerate required tables independently of the edition caches.<br>Enumerate project tables from GameTables output names, including DLC patterns. Verified a missing table with an empty cache. |
| `4905515179` | `stripped_checkout.py` | Fixed | Enable worktree configuration before using `--worktree`.<br>Enable worktree configuration before setting sparse options locally for both creation and reapplication. |
| `4905505966` | `rf.py` | Fixed | Check that the complete four-byte constant is available.<br>Require a complete file-backed four-byte word. |
| `4905515185` | `build_default_mounts.py` | Fixed | Reject malformed mount headers before accepting the table.<br>Reject negative counts and leftover partial headers. Short field reads already raise struct errors. |
| `4905505969` | `rb.py` | Fixed | Distinguish unmapped addresses from `.bss`.<br>Restrict table reads to segment memory and zero-fill mapped BSS only. |
| `4905505973` | `show.py` | Fixed | Regenerated native dumps do not match the name that `show.py` reads.<br>Both readers select the newest available canonical or generator output filename. No dump edits required. |
| `4905519694` | `enhance_skies.py` | Fixed | Publish the star list only after the matching image is ready.<br>Check for the upscaler before processing and publish star data only after saving the associated image. |
| `4905515191` | `nebula_clouds.py` | Fixed | Include SciPy in the dependency list.<br>Document the SciPy dependency. |
| `4905510608` | `split_partial.py` | Fixed | Reject duplicate output destinations before cutting members.<br>Reject duplicate output areas and compare the final files against input, existing parts and generated wrappers. |
| `4905510589` | `split_partial.py` | Fixed | Do not move a second declaration on the same line.<br>Stop before moving a declaration with more code on its line. |
| `4905510594` | `split_partial.py` | Fixed | Copy imports from the class's namespace scope.<br>Carry namespace imports inside newly generated namespace blocks. |
| `4905510598` | `split_partial.py` | Fixed | Assign a moved section separator to one part.<br>Assign a moved separator to only the first part using it. |
| `4905510606` | `split_partial.py` | Fixed | Preserve blank lines inside C# strings.<br>Limit blank-line cleanup to splice boundaries. Checked multiple blank lines inside a verbatim string. |
| `4905510609` | `split_partial.py` | Fixed · **Corrected** | Check the full type identity before appending to an existing file.<br>Check namespace, enclosing type and depth before appending to an existing partial. **Review.** A partial struct or generic type could still receive members from a different same-named declaration. Compare type kind and generic parameters for both the member owner and enclosing type. |
| `4905510612` | `split_partial.py` | Fixed | Do not shorten the main file before its destinations are saved.<br>Stage all files and install the main file last. A failed later rename can leave copies in earlier parts, but the original source is preserved. |
| `4905519711` | `ba2_dx10.py` | Fixed | Path Traversal<br>Reject absolute, drive-qualified and escaping resolved output paths in both extractors. |
| `4905519697` | `ba2_dx10.py` | Fixed | Reject truncated LZ4 literal runs.<br>Validate LZ4 extension, literal and output lengths. |
| `4905519699` | `ba2_dx10.py` | Fixed | Validate the LZ4 match offset before copying.<br>Reject invalid offsets before match expansion. |
| `4905519702` | `ba2_dx10.py` | Partial | Write the compressed texture's top-level size.<br>Compute BC linear sizes and ordinary and packed format pitches. Unknown and planar formats omit the pitch flag instead of providing an unverified size. |
| `4905519705` | `ba2_dx10.py` | Fixed | Set `DDSCAPS_COMPLEX` for mipmapped textures.<br>Set texture, mipmap and complex caps according to surface count. |
| `4905519716` | `ba2_list.py` | Fixed | Require the complete filename before accepting it.<br>Require all declared name bytes across both extractors and the lister. |
| `4905519719` | `esm_blueprint.py` | Fixed | Reject subrecords whose payload exceeds the remaining data.<br>Validate extended headers and payload boundaries in all three readers. |
| `4905519724` | `esm_edids.py` | Fixed | Process records when no type filter is supplied.<br>Collect every record type when no filter is supplied. |
| `4905519725` | `esm_groups.py` | Fixed | Reject group sizes below the header size.<br>Reject groups smaller than their headers or extending beyond the file. |
| `4905519727` | `strings.py` | Fixed | Keep string reads inside the declared data block.<br>Enforce table bounds on offsets, terminators and prefixed lengths. |
| `4905510616` | `run_tests.py` | Fixed | Stop if the Editor rejects the reload request.<br>Stop on failed or timed-out reload requests and report the failure. |
| `4905510621` | `run_tests.py` | Fixed | Rejected test launches can report a previous run as passing.<br>Stop before polling on a rejected launch. Checked with a mocked CLI. |
| `4905510630` | `run_tests.py` | Fixed · **Corrected** | Apply the remaining timeout to each polling step.<br>Use a monotonic deadline and bound sleeps and subprocess waits by remaining time. **Review.** At the polling deadline an unfinished run's partial records could still be counted as passing. Discard incomplete data when the deadline expires, including during sleep. |
| `4905515195` | `contact_sheet.py` | Fixed | Constrain thumbnail dimensions to the requested sheet width.<br>Fit oversized tiles proportionally and omit the trailing gap. Checked a 123-pixel width. |
| `4905515199` | `wingmen_wanted.py` | Fixed | Count UTF-16 units when calculating the seed.<br>Use UTF-16 code units for ship choice and the printed seed. Verified a supplementary character. |
| `4905515205` | `wingmen_wanted.py` | Fixed | Detect an impossible station selection before retrying.<br>Bound the original sampling and fall back to enumerating eligible paths or clearly reject impossible maps. |
| `4905515210` | `wingmen_wanted.py` | Fixed | Validate the race before selecting a ship.<br>Reject out-of-range race IDs before ship selection. |

### 18-space-1

**Flight, navigation and effects**. Camera-facing effects update after the camera moves. Crate rotation uses elapsed time once, mine timers account for expiry, and arrival holds retain queued destinations.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905425578` | `CameraFacing.cs` | Fixed | Face projectile billboards after the camera moves.<br>Face rig billboards in the late driver after camera movement. |
| `4905425582` | `ChaseCamera.cs` | Fixed | Do not reapply the Hunt glide while paused.<br>Freeze the displayed glide pose on paused frames. |
| `4905425587` | `ChaseCamera.cs` | Fixed | Keep the Hunt glide separate from the chase camera's follow state.<br>Restore the unblended follow pose before each glide step. |
| `4905367341` | `CloakPass.cs` | Fixed | Cloaked ship lights show in cockpit view.<br>Use the rendering camera layer mask for deferred glow. |
| `4905373460` | `CombatRadar.cs` | Fixed | Keep the ship candidate when salvage is refused.<br>Exclude refused crates before ranking and clear refusal on leaving the box. |
| `4905373464` | `CombatRadar.cs` | Fixed | Reserve a tractor slot before starting a manual pull.<br>Free farthest extra beams as needed when starting the main pull. |
| `4905373463` | `CombatRadar.cs` | Fixed | Publish the new weapon lock before emitting scan effects.<br>Publish the lock before scan callbacks. |
| `4905425590` | `ControllerGyro.cs` | Fixed | Use the current controller pose when the player presses Level out.<br>Wait three smoothing time constants of valid sampling before storing rest. |
| `4905431016` | `Crate.cs` | Fixed | Apply the spawn pose to the fallback crate.<br>Preserve spawn pose on the empty model fallback. |
| `4905431019` | `Crate.cs` | Fixed | Scale crate rotation by elapsed time once.<br>Scale crate rotation by elapsed milliseconds once. |
| `4905425594` | `FreeLookCamera.cs` | Fixed | Include the ES2 close view in the camera-only cycle.<br>Use the same close-view step for keyboard and touch cycling. |
| `4905425598` | `FreeLookCamera.cs` | Fixed | Calculate orbit fling from pointer speed, not per-frame movement.<br>Track speed per original frame and integrate decay to the cutoff. |
| `4905367357` | `FxFog.cs` | Fixed | Release cached fog materials between play sessions.<br>Destroy cached fog copies and reset shader lookup at subsystem registration. |
| `4905367363` | `FxLights.cs` | Fixed | Select the nearest lights after the chase camera moves.<br>Retain offers and rank the nearest eight at late placement. |
| `4905425603` | `GameControls.cs` | Fixed | Call `done` when a flight-style change cancels rebinding.<br>Complete explicit cancellation through Finish after disposal. |
| `4905373465` | `Gun.cs` | Fixed · **Corrected** | Limit the final projectile sweep to its remaining lifetime.<br>Limit travel and age to the remaining active interval. **Review.** Final-frame mine attraction still applied the entire frame after travel was clipped. Subtract time past expiry in the shared immediate and deferred mine update. |
| `4905373469` | `Gun.cs` | Fixed | Resolve scenery before applying a homing goal hit.<br>Check scenery before accepting a homing goal. |
| `4905373470` | `Gun.cs` | Fixed | Apply the bomb fuse rules at a homing goal.<br>Use blast logic for armed homing bombs and bypass the shortcut while unarmed. |
| `4905373476` | `GunBlasts.cs` | Fixed | Check every nearby hostile for fuse contact before pulling the mine.<br>Check every eligible fuse contact before pulling toward the first nearby ship. |
| `4905373490` | `GunFiring.cs` | Fixed | Apply projectile spread to multi-shot salvos.<br>Apply spread independently to each salvo member. |
| `4905373482` | `GunFiring.cs` | Fixed | Centre partial salvos on the muzzle.<br>Centre offsets on the shots that fit in the pool. |
| `4905373492` | `GunHits.cs` | Fixed | Apply bomb arming to scenery contact.<br>Stop unarmed bombs on scenery without a blast, using contact time. |
| `4905373496` | `GunHits.cs` | Fixed | Use the actual previous position for the point test.<br>Sweep ordinary shots against boxes and cubes, scanning the list across grid boundaries. |
| `4905425609` | `GunHits.cs` | Fixed | Clip the wide-beam pass at blocking scenery.<br>Clip the wide pass at scenery even after a direct hit. |
| `4905373497` | `GunHits.cs` | Fixed | Centre the blast on the hull contact.<br>Move blast origin to hull contact or closest sphere point. |
| `4905436021` | `GunRig.cs` | Fixed | Apply `trail: false` before creating sprite trails.<br>Respect disabled mod trails before allocating particles. |
| `4905436032` | `Haptics.cs` | Fixed | Use the actual pulse duration to schedule continuous phone rumble.<br>Schedule phone refresh from actual pulse duration. |
| `4905436028` | `Haptics.cs` | Fixed | Cancel gameplay vibration when the pause menu opens.<br>Cancel phone vibration on entry into a halt. |
| `4905367373` | `HullCollision.cs` | Fixed | Remove mount colliders when detaching a hull.<br>Remove mount colliders and clear references on hull detach. |
| `4905373513` | `IncomingMissiles.cs` | Fixed | Store projectile generation with each incoming report.<br>Bind reports, selection and claims to the reported generation. |
| `4905431020` | `Mining.cs` | Fixed | Stop the mining beam when the player dies.<br>Quietly clear active mining beam state on death. |
| `4905431024` | `Mining.cs` | Fixed | Restore the asteroid's collision radius when drilling ends on death.<br>Save mining radius on the rock until local and remote miners have left. |
| `4905431029` | `Mining.cs` | Fixed | A beam can cut a rock that lies wholly behind the ship.<br>Reject surface intersections entirely behind the nose. |
| `4905373526` | `MissileWatch.cs` | Fixed | Evict expired missile records without clearing live owners.<br>Prune stale shot records without clearing live owners. |
| `4905373522` | `MissileWatch.cs` | Fixed | Fall back to the next newest missile still in flight.<br>Walk recent shots backwards for the newest live model per owner or globally. |
| `4905425618` | `Navigation.cs` | Fixed | Do not clear the docking weapon hold when closing the quick menu.<br>Track the menu hold independently and clear it on disable. |
| `4905425623` | `Navigation.cs` | Fixed | Do not announce autopilot activation if arrival still holds the ship.<br>Leave the destination queued during arrival hold. |
| `4905425628` | `Navigation.cs` | Fixed | Return the docking result from `Interact`.<br>Return docking acceptance from both interaction paths. |
| `4905425642` | `NavigationCruiseDrive.cs` | Fixed | Use a broad-phase bound that contains the asteroid cube.<br>Include the full expanded cube diagonal in the broad phase. |
| `4905425648` | `NavigationHyperJump.cs` | Fixed | Detect when settling loses control of the autopilot.<br>Recognize replacement steering by identity and keep it installed. |
| `4905425650` | `NavigationPlanetRun.cs` | Fixed | A planet run can leave the level after a travel refusal starts.<br>Recheck planet refusal and jump blocks before departure. |
| `4905425669` | `ObjectDocking.cs` | Fixed | Follow the current approach point during undocking.<br>Follow both local departure endpoints while the dock moves. |
| `4905425674` | `ObjectDocking.cs` | Fixed | Keep the cutscene camera in control when docking ends.<br>Respect scripted camera ownership and campaign control on release. |
| `4905367380` | `Obstacle.cs` | Fixed | Use a ray intersection to test entry into a host volume.<br>Use analytic volume entry for rays starting outside. |
| `4905367387` | `Obstacle.cs` | Fixed | Choose the nearest box face by distance in metres.<br>Select the nearest face by absolute clearance. |
| `4905367396` | `PartAnimation.cs` | Fixed | Count all wraps crossed in one update.<br>Count all positive-span wraps in the elapsed interval. |
| `4905367408` | `PartAnimation.cs` | Fixed | Apply the end pose before stopping an unseen one-shot.<br>Apply the final pose even when offscreen. |
| `4905367413` | `PlanetMeshes.cs` | Fixed | Reverse the sphere's triangle winding.<br>Reverse winding and omit collapsed pole triangles. |
| `4905431039` | `PlayerCloak.cs` | Fixed | Ending the personal cloak can briefly expose a ship inside a sensor cloud.<br>Retain cloud concealment when device cloaking ends. |

### 19-space-2

**Collision, devices and controls**. Movement checks cover the path between poses. Local transfusion uses actual damage, guidance ends before rig removal, and calibration waits for a valid sample.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905367427` | `PlayerCollision.cs` | Partial | Sweep the measured hull where the overlap check uses it.<br>Sweep the inscribed sphere of each measured slice from its previous pose and use the earliest translation fraction. This approximates corners and does not sweep pure rotation. |
| `4905373531` | `PlayerCollision.cs` | Fixed | Initialise the probe radius when there is no visual model.<br>Calculate radius immediately when creating the fallback probe. |
| `4905431044` | `PlayerDevices.cs` | Fixed | Keep the pending Senses input bound to its device.<br>Track the pressed action and entry through list changes and cancel if removed. |
| `4905431046` | `PlayerDevicesEffects.cs` | Fixed | Release the overcharge visuals when the device owner is destroyed.<br>Hide and release both overcharge effects at teardown. |
| `4905431048` | `PlayerDevicesRites.cs` | Fixed | Release only the jam applied by Rite of Control.<br>Use an independent Control expiry for NPC movement and firing so releasing it preserves other effects. |
| `4905431051` | `PlayerDevicesRites.cs` | Fixed | Resolve the throw at the first contact, not the first registered ship.<br>Compare first sphere contacts with the geometry stop and move only as far as the nearer impact. |
| `4905431057` | `PlayerDevicesStorm.cs` | Fixed | Carry elapsed time forward between Storm strikes.<br>Consume complete strike intervals while retaining elapsed remainder. |
| `4905431065` | `PlayerDevicesStorm.cs` | Fixed | Do not index `Target.All` across nested damage callbacks.<br>Snapshot targets in pooled lists around nested callbacks and skip unavailable entries. |
| `4905431073` | `PlayerDevicesStorm.cs` | Fixed | Apply EMP points to direct hits outside the blast-radius check.<br>Track reached targets and apply the full direct EMP effect once. |
| `4905431077` | `PlayerHealth.cs` | Fixed | Refresh shield resistances when the loadout changes.<br>Apply both shield resistances in setup and loadout refresh. |
| `4905431082` | `PlayerHealth.cs` | Fixed | Detect hits when damage is applied, not from the net pool change.<br>Use damage layer flags for feedback instead of net shield and hull changes, preserving gamma death feedback. |
| `4905373536` | `PlayerTurret.cs` | Fixed | Destroy the turret's model, effects and audio when removing the component.<br>Destroy the core and owned audio components on teardown. |
| `4905373545` | `PlayerTurret.cs` | Fixed | Skip unavailable mounts during the manual turret camera cycle.<br>Filter occupied or wrecked mounts out of the camera list and refuse wrecked mounts. |
| `4905373563` | `PointDefense.cs` | Skipped | Wait for confirmed cancellation before removing a mirrored shot.<br>Only the shooter receives the cancellation RPC. Reconciliation needs a defender acknowledgement and a policy for late replies after bullet reuse across the multiplayer layer. |
| `4905373558` | `PointDefense.cs` | Fixed | Recheck missile lock loss before completing an interception.<br>Recheck lockLost after releasing the claim. |
| `4905367445` | `RadialBlurPass.cs` | Fixed | Keep boost blur active in cockpit mode.<br>Project forward from the cockpit camera for a centred blur. |
| `4905425675` | `Radio.cs` | Fixed | Do not mark earlier radio lines complete from the current line index.<br>Replicate the leader's contiguous completed prefix explicitly and update the existing catch-up test. |
| `4905425681` | `Radio.cs` | Fixed | Raise `Shown` when the radio line becomes visible.<br>Apply the leader's completed prefix on subsequent snapshots including skipped lines. Kept the start event at Show as the checker requested. |
| `4905431086` | `RepairBeam.cs` | Fixed | Exclude cloaked ships from transfusion.<br>Check visibility on acquisition and during transfusion. |
| `4905431090` | `RepairBeam.cs` | Partial · **Decision** | Credit transfusion shield only for damage applied.<br>Limit local refill to actual pool loss and reject protected targets. Remote callbacks still provide no applied amount and retain estimated refill. **Review.** Remote transfusion still credits shield for estimated damage even when no whole point lands. Local drain is measured. Remote applied damage needs an acknowledgement or a gameplay decision on whether to disable remote drain. |
| `4905431089` | `RepairBeam.cs` | Fixed | Keep queued beam points with their original target.<br>Flush valid remote debt at release and carry fractions only to the same target on reselection. |
| `4905436036` | `RocketTrail.cs` | Fixed | Release the runtime trail mesh when its GameObject is destroyed.<br>Tie the generated mesh to a component on the trail object. |
| `4905431093` | `ShieldLook.cs` | Fixed | Start the restore fade when the shield comes back.<br>End the break effect as soon as restoration starts. |
| `4905436049` | `ShieldLook.cs` | Fixed | A same-frame rebuild can size the new shield bubble from the old one.<br>Deactivate obsolete geometry before deferred destruction. |
| `4905431097` | `ShieldShell.cs` | Fixed | Use the same expiry check for `Step` and `Alive`.<br>Use LifeAt for both expiry checks. |
| `4905425685` | `ShipController.cs` | Fixed | Reset the frame's slide values before external flight can return.<br>Clear slide vectors at frame entry. |
| `4905425688` | `ShipController.cs` | Fixed | Give the autopilot a turn direction when the target is directly aft.<br>Nudge an antiparallel desired direction along ship right. |
| `4905431102` | `ShipPresets.cs` | Fixed | Report a failed preset write instead of confirming it.<br>Publish through a sibling temporary file and restore the previous cached slot on failure. |
| `4905431107` | `ShipPresets.cs` | Fixed | Preserve zero ammunition when loading a preset.<br>Allow zero counts for secondary mounts. |
| `4905367452` | `Target.cs` | Fixed | Exclude inactive mesh parts from turret aim points.<br>Ignore colliders on inactive objects. |
| `4905425700` | `TiltSteering.cs` | Fixed | Calibration can overwrite stored values with the no-device sentinel.<br>Wait for an enabled sensor and nonzero sample before replacing calibration. |
| `4905431110` | `TimeExtender.cs` | Fixed | Reapply the time scale when jump settling cancels the extender.<br>Cancel the extender before fast-forward updates effective time scale. |
| `4905431115` | `TrafficPlan.cs` | Fixed | Informer orbits can receive Specter and fleet-battle ships.<br>Exclude Informer encounters from both late raid and fleet rolls. |
| `4905431121` | `TrafficPlanGate.cs` | Fixed | Give convoy escorts spawn positions outside the freighters.<br>Place escorts at their leader's transformed formation offset. |
| `4905431125` | `TrafficPlanGate.cs` | Fixed | Decoded escorts lose their follow order.<br>Version 4 carries the escort offset and leader proxy id and restores leaders before escorts. Readers still accept versions 1 through 3. |
| `4905431131` | `TrafficPlanRandomEvents.cs` | Fixed | Keep the Deep Science survey ship Terran.<br>Keep the survey ship Terran with hull 15. |
| `4905436052` | `TrafficPlanSpecials.cs` | Fixed | Check clearance with the hull that will spawn.<br>Resolve scaled override volumes before capital and fleet placement. |
| `4905436056` | `TrafficPlanSpecials.cs` | Fixed | Do not publish a spawn position after clearance fails.<br>Abort failed fleet rolls and move single encounters progressively beyond the random box until clear. |
| `4905436062` | `TrafficPlanSpecials.cs` | Fixed | Place pirate guards outside the outpost hull.<br>Use the actual outpost centre and enforce a minimum offset on both guard paths. |
| `4905373569` | `TurretAim.cs` | Fixed | Prevent the default aim step from overshooting the dead zone.<br>Bound each default step by remaining angular error. |
| `4905373572` | `TurretCore.cs` | Fixed | Check host obstruction from the muzzle that fires.<br>Check obstruction at the pending shot origin before advancing the firing side. |
| `4905431134` | `VolatileCargo.cs` | Skipped | Accumulate steering changes independently of render-frame sampling.<br>Raw action callbacks would bypass the ship's input locks and composed mouse, touch and external steering. Counting subframe input consistently needs a shared input sampling design. |
| `4905373574` | `WeaponSystem.cs` | Fixed | End Liberator guidance before removing its rig.<br>End guidance before clearing the previous rigs. |
| `4905373578` | `WeaponSystem.cs` | Fixed | Reset a primary group that does not exist after rebuild.<br>Reuse the mixed-primary check when rebuilding the loadout. |
| `4905425708` | `WeaponSystem.cs` | Fixed | Keep banned weapons silent.<br>Reuse firing eligibility for looping audio. |
| `4905425712` | `WeaponSystem.cs` | Fixed | Test the blast against the mesh surface, not two bounds directions.<br>Use sphere penetration against the real collider and derive the contact from penetration depth and normal. |
| `4905373583` | `WeaponSystem.cs` | Fixed | Set initial readiness after applying the reload modifiers.<br>Initialize primary reload progress after rate modifiers. |
| `4905425716` | `WeaponSystemLiberator.cs` | Fixed | Prevent turret view and Liberator guidance from owning steering at the same time.<br>Block manual view during guidance in both the camera and mount. |
| `4905436067` | `WeaponTint.cs` | Fixed | Textureless effect materials lose their colour.<br>Leave the original material intact when no texture can be tinted. |
| `codex-08-2` | `WeaponTint.cs` | Partial | Weapon tint cache retains every generated material and texture<br>Release generated resources on reset and cap cached materials at 256. New combinations beyond the cap use source colours to avoid invalidating live rigs. |

### 20-space-modbuilding

**Ship construction and visuals**. Player and NPC effects keep separate state. Model imports reject invalid geometry, clean up failed templates, and use consistent collision bounds for unreadable meshes.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905400446` | `DamageEmbers.cs` | Fixed | Clone only the material slots that show damage.<br>Clone only damage slots with usable masks and coordinate ownership with engine glow. |
| `4905400451` | `EngineFlame.cs` | Fixed | Reset the turn sample when the flame driver re-enables.<br>Reset the turn sample and angular velocity on enable. |
| `4905405209` | `EngineFx.cs` | Fixed | Restore the default ship exhaust when `EngineFx.Add` fails.<br>Report engine creation failure and restore standard glow discs before attaching extra parts. |
| `4905405227` | `EngineFx.cs` | Fixed | Release the mesh and material when part creation fails.<br>Resolve required textures before creating materials and defer mesh creation until material success. |
| `4905405219` | `EngineFx.cs` | Fixed | Reject effects that have no drawable mesh or emitter.<br>Only accept effects with usable nozzles or actual contrail emission points. |
| `4905405233` | `EngineMaterialGlow.cs` | Fixed | Do not instantiate materials that this component does not own.<br>Clone only matching emission slots and reuse copies owned by damage effects. |
| `4905400453` | `EngineMaterialGlow.cs` | Fixed | Use one emission target for a material that matches both lists.<br>Combine engine and boost targets in one update per slot. |
| `4905400456` | `EngineModel.cs` | Fixed | Do not return an unmatched key time as an animation value.<br>Ignore unmatched trailing key times. |
| `4905400459` | `Es2Contrails.cs` | Fixed | Do not add contrail points that have already expired.<br>Discard expired interpolated contrail births. |
| `4905400464` | `Es2EngineVfx.cs` | Fixed | Give player veils and NPC trails separate particle state.<br>Keep NPC trails and player veils in separate buffers. |
| `4905405239` | `Es2EngineVfx.cs` | Fixed | Batch custom trails by material as well as render kind.<br>Group smoke, ribbons and particles by trail definition and render type. |
| `4905400466` | `Es2EngineVfx.cs` | Fixed | Reset texture slots that the new trail does not specify.<br>Write every trail texture slot including absent maps. |
| `4905400469` | `Es2Headlights.cs` | Fixed | Determine headlight ownership without requiring `EngineFlame`.<br>Fall back to parent controller ownership when no flame driver exists. |
| `4905400472` | `Es2Trails.cs` | Fixed | Discard interpolated births that have already expired.<br>Skip interpolated particles already past their lifetime. |
| `4905400484` | `ForkParticles.cs` | Fixed | Carry elapsed time past a burst deadline into the next interval.<br>Preserve burst overshoot for up to four bursts per step. |
| `4905395126` | `ModCapitalShips.cs` | Fixed · **Corrected** | Cover the continuous hull between sampled vertices.<br>Include triangle intersections at slice boundaries and continuous bounds for unreadable meshes. **Review.** The new unreadable mesh fallback gave a flat hull zero thickness. Strict Contains rejected its midpoint, including in LongFacesCoverMiddleSlices. Feed unreadable bounds into every crossed slice to apply the same minimum thickness and boundary overlap as readable geometry. |
| `4905395132` | `ModCrates.cs` | Fixed | Release imports that complete after their revision is replaced.<br>Publish crate imports only with accepted templates and clean up rejected loads. |
| `4905395135` | `ModExhausts.cs` | Fixed | Keep the original exhaust until the replacement is ready.<br>Hide original exhausts only after the new effect succeeds. |
| `4905395138` | `ModHardpoints.cs` | Fixed | Keep followed weapons under explicit attachment ownership.<br>Apply color and layer before reparenting and track followed holders for root cleanup. |
| `4905395143` | `ModHardpoints.cs` | Fixed | Include the turret weapon in the hangar clearance measurement.<br>Measure the equipped turret attachment with the same gun and muzzle offsets used for display. |
| `4905395147` | `ModInteriors.cs` | Fixed | Malformed marker values stop station asset loading.<br>Validate finite coordinates before reading room arrays. |
| `4905395179` | `ModInteriors.cs` | Fixed | Reject decorative names as numbered room markers.<br>Require an integer suffix for numbered room markers and ignore decorative names. |
| `4905400489` | `ModLoading.cs` | Fixed | Count pending crate work in the loading-screen decision.<br>Include crate file counts in loading-screen selection. |
| `4905400493` | `ModShipBuilder.cs` | Partial · **Decision** | Give generated meshes and materials an owner.<br>Destroy superseded appearance copies before publishing a variant. Final meshes and materials remain shared with live instances and safe eviction needs lifetime tracking across instantiation paths. **Review.** The fix frees superseded appearance copies but variant eviction still leaves generated meshes and final materials without an owner. Choose a lifetime strategy across template consumers including inactive clones and network models. Destroying shared assets on eviction alone can break live ships. |
| `4905400501` | `ModShipIcons.cs` | Fixed | Include the ship's appearance in the icon cache key.<br>Include material colors and surface properties in icon keys using invariant formatting. |
| `4905400495` | `ModShipIcons.cs` | Fixed | Destroy the temporary cache texture when reading fails.<br>Read bytes before allocation and destroy cache textures on unsuccessful decode. |
| `4905395185` | `ModShipKits.cs` | Fixed | Preserve contrail and headlight mounts on kit ships.<br>Include contrail, headlight and external docking mounts with per-type fallback. |
| `4905400506` | `ModShipKits.cs` | Fixed | Make accepted palette IDs round-trip through build text.<br>Reject palette IDs with build delimiters or surrounding whitespace. |
| `4905400510` | `ModShipKitsBuilds.cs` | Fixed | Validate a requested exhaust against the ship before accepting it.<br>Validate requested and fallback styles against the ship in default, saved, traffic and variant builds. |
| `4905395189` | `ModShipKitsBuilds.cs` | Fixed | Reject ship-copy names with an invalid ship number.<br>Reject malformed ship tokens instead of selecting ship zero. |
| `4905400512` | `ModShipKitsReading.cs` | Fixed | Report invalid anchor coordinates as mod JSON errors.<br>Validate finite kit coordinates and anchor shape before conversion. |
| `4905400516` | `ModShipKitsReading.cs` | Fixed | Reject duplicate slots in an explicit `slots` list.<br>Reject duplicate explicit slots without regard to case. |
| `4905395193` | `ModShipKitsReading.cs` | Fixed | Reject incomplete trail-mesh positions.<br>Require complete position triples and valid integer indices. |
| `4905400526` | `ModShipSounds.cs` | Fixed | Validate both endpoints of a sound range before converting them.<br>Check both sound endpoints for finite numeric values before assignment. |
| `4905400519` | `ModShips.cs` | Fixed | Use the stand-in when no hull can be built.<br>Discard empty scenes before adding glow meshes and fall back to the default model on failed kit builds. |
| `4905400530` | `ModStations.cs` | Fixed | Dispose of imports that finish after their batch has been replaced.<br>Hold imports locally until acceptance and dispose stale imports and scenes, including secondary life scenes. |
| `4905400528` | `ModStations.cs` | Fixed | Keep stale loads out of the current progress display.<br>Guard progress counters and current labels by revision. |
| `4905400533` | `ModTextures.cs` | Fixed | Do not cache a partial set of texture replacements.<br>Count all tasks before dispatch and defer building replacements until the entire batch finishes. |
| `4905400535` | `ModTraffic.cs` | Fixed | Let later Most Wanted skins warm up after a failed load.<br>Rotate through wanted skins across dockings so failed entries cannot starve later builds. |
| `4905400540` | `ModWeapons.cs` | Fixed | Reject a malformed vector without discarding every weapon effect.<br>Convert malformed effect components to per-definition JSON errors. |
| `4905400546` | `ModWeapons.cs` | Fixed | Stop obsolete weapon builds before they allocate or register assets.<br>Recheck revision after texture preload and clean up unaccepted model imports and objects. |

### 21-space-world-1

**Encounters, hangars and detail levels**. Jump progression tolerates missing effects. Generated detail cleanup checks object structure. Collision correction rechecks contact, and drone checks follow the selected device.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905416685` | `AcidSackBase.cs` | Fixed | Reset the charge timer when a pouch regrows.<br>Reset charge on regrowth. Portable creation destroys a collider at runtime so the full growth path needs PlayMode. |
| `4905405241` | `ArrivalScale.cs` | Fixed | Restore the full scale even if growth has not finished.<br>Restore each surviving transform directly even during growth. |
| `4905405250` | `AutoLods.cs` | Fixed | Mirror per-material property blocks as well.<br>Mirror per-slot renderer overrides and clear stale blocks. |
| `4905405248` | `AutoLods.cs` | Partial · **Corrected** | Cleanup removes authored add-parts whose names contain `_lod_gen`.<br>Require a matching parent name, generated level suffix and renderer structure before cleanup. An authored exact structural match remains ambiguous. **Review.** Default integer parsing also accepted signed and whitespace-padded suffixes on authored parts. Restrict generated level suffixes to decimal digits. |
| `4905405252` | `Backdrop.cs` | Fixed | Release the supernova materials with the backdrop.<br>Register supernova materials for backdrop disposal. |
| `4905405254` | `Backdrop.cs` | Fixed | Track the material instance created for a custom render queue.<br>Track the explicit queue-specific material copy. |
| `4905405257` | `Backdrop.cs` | Fixed | Preserve the sun fade when the bloom style changes.<br>Read the existing property block before setting glow. |
| `4905405264` | `BarFlybys.cs` | Fixed | Release the render target if capture fails.<br>Restore the active target and release both capture resources in finally. |
| `4905405267` | `BarFlybys.cs` | Fixed | Retry when no ship spawns.<br>Report success only if a flyby was added. |
| `4905410818` | `CapitalRetreat.cs` | Fixed | Apply only the part of the frame spent jumping.<br>Restrict acceleration and travel to the jump portion of the frame. |
| `4905410824` | `CapitalShip.cs` | Fixed | Two capital ships can each store gear within one cooldown window.<br>Grant gear and start cooldown in the earlier death callback before fixed ships drop crates. Add 4-7 t to the base 4-8 t when eligible, preserving the range with a different distribution. |
| `4905410829` | `CapitalShips.cs` | Fixed | Initialise custom stock before building ammo offers.<br>Initialize custom inventory before resolving mounted ammunition. |
| `4905410834` | `CapitalShips.cs` | Fixed | Show energy cells in one resupply row.<br>Keep custom energy cells in the dedicated row only. |
| `4905410846` | `ChallengeOrbit.cs` | Fixed | Keep the respawn checks on the 7.5-second cadence.<br>Subtract a wave interval whenever the check runs. |
| `4905410863` | `EncounterWatch.cs` | Fixed | Measure abandonment from the encounter point, not from a raider.<br>Pass the encounter point through to the abandonment check. |
| `4905410888` | `FreelanceOrbit.cs` | Fixed | Preserve the inherited Junk Removal clock when the briefing closes.<br>Keep the adopted mission clock after briefing. |
| `4905410878` | `FreelanceOrbit.cs` | Fixed | Keep an adopted loose container at its original position without a prefab.<br>Place the fallback at the original world position. |
| `4905410881` | `FreelanceOrbit.cs` | Fixed | Apply the junk pose and parent when the prefab is missing.<br>Parent and position fallback junk with its intended rotation. |
| `4905405280` | `FxFlash.cs` | Fixed | Retain the emitter colour's brightness in the light intensity.<br>Suppress black lights while preserving the existing normalization for other colors. |
| `4905405282` | `FxFlash.cs` | Fixed | Do not start a delayed flash after drift stops.<br>Cancel pending flashes when looping stops before their delay. |
| `4905405289` | `GameLods.cs` | Fixed | Keep or destroy meshes built before a later level throws.<br>Release partially generated meshes on failure. |
| `4905405296` | `HangarFlight.cs` | Fixed | Preserve the mod hangar’s route markers as waypoints.<br>Exclude authored waypoints from corner rounding and sample each control. |
| `4905405299` | `HangarFlight.cs` | Fixed | Distinguish an obstructed route from a clear direct route.<br>Return null when blocked and finish the flight immediately instead of flying through pillars. |
| `4905405306` | `HangarInspect.cs` | Fixed | Treat `Blocked` as an upper limit.<br>Leave the camera in place when wall and hull constraints conflict. |
| `4905405303` | `HangarInspect.cs` | Fixed | Check floor clearance against the rendered orbit pose.<br>Recheck floor clearance at the actual distance and recast after adjusting pitch. |
| `4905405315` | `HangarShipShadow.cs` | Fixed | Release the camera depth override when the last shadow stops using it.<br>Keep the settings callback active for the captured station camera while shadows are disabled. |
| `4905410901` | `HangarTraffic.cs` | Fixed | Guest orders can match NPC orders that have the default ID 0.<br>Exclude NPC orders from guest ID matching. |
| `4905405318` | `HangarTraffic.cs` | Fixed | Cancel a queued take-off when the guest docks again.<br>Cancel a queued guest departure on redocking. |
| `4905416692` | `HazardLooks.cs` | Fixed | Cloud and mote materials stay allocated after their zone is torn down.<br>Track generated cloud and mote materials in the zone owner. |
| `4905405327` | `InterstellarField.cs` | Fixed | Destroy the generated sun mesh when the field is destroyed.<br>Release the generated sun quad at teardown. |
| `4905410912` | `IntroCutscenes.cs` | Fixed | Complete the time-jump transition even if the effect cannot play.<br>Advance the jump with or without the optional effect. |
| `4905410924` | `MainCampaignLevels.cs` | Fixed | Run the follower's station shrink without explosion meshes.<br>Separate follower shrink timing from optional explosion visuals. |
| `4905410937` | `MobileStation.cs` | Fixed | Measure launch clearance from the right edge of the hull.<br>Measure hull bounds in station space and use their offset for launch. |
| `4905395201` | `ModBuilderGizmo.cs` | Fixed | Exclude a collapsed axis from hit testing.<br>Skip near-zero projected axes. |
| `4905410940` | `ModDeathFx.cs` | Fixed | Use the standard explosion when no custom emitter starts.<br>Count started emitters and allow standard fallback for an empty effect. |
| `4905410944` | `ModDeathFx.cs` | Fixed · **Corrected** | Bound the burst count before converting it to `short`.<br>Clamp bursts to 2000 before narrowing. **Review.** Burst values above the integer range could overflow during rounding before being capped. Clamp the float before rounding and narrowing. |
| `4905410950` | `ModDriftFx.cs` | Fixed | Keep looping drift trails until their particles expire.<br>Include trail lifetime in looping emitter cleanup. |
| `4905410955` | `NpcCloak.cs` | Fixed | Fade out from the current cloak percentage.<br>Begin fading at the current visibility. |
| `4905410959` | `NpcCloak.cs` | Fixed | Base panic cloak rolls on elapsed time.<br>Scale panic probability by elapsed original frames. |
| `4905410965` | `NpcCloud.cs` | Fixed | Apply the final damage interval before destroying the cloud.<br>Clamp elapsed time to remaining life and process all final ticks. |
| `4905410970` | `NpcDevices.cs` | Fixed | Check whether this device still has a living drone.<br>Check surviving drones for the device being evaluated. |
| `4905410972` | `NpcShip.cs` | Fixed | Make `Cloak(0)` stop the cloak.<br>Correct the sub-millisecond duration documentation to match existing behavior. |
| `4905416727` | `NpcShip.cs` | Fixed | Balance EMP count changes after the Jammer medal is earned.<br>Track EMP transitions independently of medal eligibility. |
| `4905369134` | `NpcShipCrewOrders.cs` | Fixed | Let a guard move out to its holding distance.<br>Use absolute separation error for guard pacing. |
| `4905369138` | `NpcShipCues.cs` | Fixed | Do not leave a cue boost active when the boost update cannot run.<br>Ignore boosts when speed or evasion settings prevent their update. |
| `4905369144` | `NpcShipEs2.cs` | Fixed | Refresh the attacker count when the player target changes.<br>Invalidate the count timer on target changes. |
| `4905369148` | `NpcShipEs2Flight.cs` | Fixed | Keep braking available when a crew task requests zero speed.<br>Preserve braking acceleration at zero requested speed. |
| `4905369151` | `NpcShipRoles.cs` | Fixed | Use the equipped gun's reload interval for `GunDps`.<br>Compute DPS using the equipped reload interval. |
| `4905369157` | `NpcShipSmep.cs` | Partial | Reciprocal contact can return with the NPC still inside a second player box.<br>Recheck contacts at the corrected pose for up to three passes. Complex overlapping shapes can still require further separation. |
| `4905369173` | `NpcShipSteering.cs` | Fixed | Keep scripted orders on conventional flight.<br>Keep scripted orders on conventional steering. |
| `4905369179` | `NpcShipSteering.cs` | Fixed | Use the actual station position for Dock orders.<br>Use the station position for both approach and arrival. |
| `4905369162` | `NpcShipSteering.cs` | Fixed | Limit push displacement to the time remaining.<br>Limit push motion and rotation to remaining time. |
| `4905369169` | `NpcShipSteering.cs` | Fixed | Reconstruct velocity using the interval that produced the displacement.<br>Use the previous steering interval for reconstructed velocity. |
| `4905369187` | `NpcShipTargeting.cs` | Fixed | Clear the engagement when its enemy index is no longer valid.<br>Reidentify the engaged enemy after list changes and preserve script-only targeting. |

### 22-space-world-2

**Orbits, stations and hazards**. Rift enemies retire on exit. Repair follows the configured rate, expired fields stop renewing corrosion, and stale docking ports cancel their approach.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905369205` | `OrbitAmbience.cs` | Fixed | Do not start new orbit ambience while the player is docked.<br>Suspend orbit ambience scheduling while docked. |
| `4905390021` | `OrbitBuilder.cs` | Fixed | Return if the station prefab could not be spawned.<br>Guard club light placement when the station failed to spawn. |
| `4905390014` | `OrbitBuilder.cs` | Fixed | Release the previous runtime sky material when replacing it.<br>Destroy only the previous sky owned by the orbit builder. |
| `4905369208` | `OrbitStorm.cs` | Fixed | Carry the overdue time into the next flash interval.<br>Carry flash timing across frames with a four-flash catch-up limit. |
| `4905396291` | `PlayerCapitalMissiles.cs` | Fixed | A pending salvo can keep firing at a pirate the toll has made neutral.<br>Recheck salvo eligibility with the selection predicate. |
| `4905396299` | `PlayerHull.cs` | Fixed | Include same-race hostiles in player turret target lists.<br>Include hostile candidates regardless of race for player turrets. |
| `4905396294` | `PlayerHull.cs` | Fixed | Destroy retired hull turrets and remove them from traffic.<br>Unregister and destroy removed turrets and refresh enemy lists. |
| `4905396297` | `PlayerHull.cs` | Fixed | Restore can lose its restore point when the saved ship fails to load.<br>Propagate failed hull swaps and preserve the previous hull selection. |
| `4905390028` | `Portable.cs` | Fixed | Check the pouch's flight segment for an impact.<br>Check the swept segment and burst at the closest point. |
| `4905369217` | `RebuiltPlanets.cs` | Fixed | Clear cached planet misses between Play sessions.<br>Clear planet caches at subsystem startup and on content refresh after installation. |
| `4905390041` | `RebuiltPlanets.cs` | Fixed | Treat invalid planet metadata as an unavailable rebuild.<br>Catch malformed planet data and release generated textures on failure. |
| `4905390061` | `RiftEncounter.cs` | Fixed | Retire living rift enemies when the player leaves.<br>Retire remaining ships and clear boss invulnerability on teardown. |
| `4905390069` | `RiftEncounter.cs` | Fixed | Apply continuous hull repair at the configured rate.<br>Accumulate fractional healing per ship independently of one-off bonuses. |
| `4905390050` | `RiftEncounter.cs` | Fixed | Keep survivors visible until the transition portal opens.<br>Disarm survivors while the portal opens and retire them once open. |
| `4905390081` | `RiftHazards.cs` | Fixed | Stop refreshing corrosion when the field expires.<br>Stop refreshing corrosion after the field expires. |
| `4905396301` | `RiftHazards.cs` | Fixed | Release each sphere's instantiated material.<br>Set sphere tint through a property block on the shared material. |
| `4905390093` | `ShipInNeed.cs` | Fixed | Accumulate fractional repair before converting to whole hull points.<br>Carry fractional repair points across updates. |
| `4905390135` | `SkyStars.cs` | Fixed | Release evicted grid textures after their last consumer.<br>Defer grid disposal until sky setup and check material and global blend references first. |
| `4905390103` | `SkyStars.cs` | Fixed | Validate the record count without overflowing.<br>Validate the record count before multiplying. |
| `4905390156` | `SpaceLevel.cs` | Fixed | Recheck the fallback when a hidden system becomes escapable.<br>Retry fallback selection without repeating the closure warning. |
| `4905390180` | `SpaceLevelPlayerStations.cs` | Fixed | Remove the old pad port when replacing the station.<br>Track and unregister stale pad ports and abort their docking sequence. |
| `4905390195` | `SpaceLevelPlayerStations.cs` | Fixed | Refresh Traffic when the station becomes available.<br>Refresh traffic station availability and coordinates after lifecycle changes. |
| `4905390203` | `SpaceLevelStationPads.cs` | Fixed | Apply the station translation even without a rotation override.<br>Set pad position even without a custom rotation. |
| `4905390206` | `SpaceLevelWormholes.cs` | Fixed | Update Traffic when a player jumpgate changes.<br>Synchronize the traffic gate on replacement and destruction. |
| `4905396304` | `StationLevel.cs` | Fixed | Stop station initialisation after a lost-session redirect.<br>Stop both level initializers after a lost-session redirect. |
| `4905396307` | `StationLevelBuilderCamera.cs` | Fixed | Exterior docks with no custom hangar keep the stock pad camera.<br>Leave exterior dock framing to the orbit camera. |
| `4905396312` | `StationLevelInteriors.cs` | Fixed | Reserve the visitor slot only after a successful spawn.<br>Reserve visitor slots only for available prefabs. |
| `4905390219` | `StationLife.cs` | Fixed | Keep the weld spark rate consistent below 30 fps.<br>Accumulate welding sparks per drone with bounded catch-up. |
| `4905396316` | `StorySpace.cs` | Fixed | The add-on call can open during the gate cinematic.<br>Use the reminder travel guards for add-on entry. |
| `4905396322` | `StorySpace.cs` | Fixed | Do not let a guest's death suppress crew failure recovery.<br>Separate cooperative failure handling from local bookkeeping. |
| `4905396328` | `SupernovaLevelsBomb.cs` | Fixed | Let mission 105 continue if the bomb visual cannot load.<br>Advance the cinematic after one launch attempt even if the model is absent. |
| `4905396332` | `SupernovaLevelsCoop.cs` | Fixed | A late guest's plasma beam can start at the Valkyrie's spawn point.<br>Place a late follower's beam at the leader's position. |
| `4905396339` | `SupernovaLevelsEvacuation.cs` | Fixed | Scale the blast front's full displacement by elapsed time.<br>Scale the proportional movement by elapsed original frames. |
| `4905396334` | `SupernovaLevelsEvacuation.cs` | Fixed | Assign the second fighter group to its own patrol route.<br>Assign each fighter its own side's route. |
| `4905396344` | `SupernovaLevelsFinale.cs` | Fixed | Separate the opening blast flag from the repeat timer.<br>Latch the opening blast independently of the cooldown on leader and follower. |
| `4905396349` | `SupernovaLevelsPlasmaArray.cs` | Fixed | Stop Specter fire during the plasma-array aftermath.<br>Measure elapsed impact time across the aftermath states. |
| `4905396346` | `SupernovaLevelsPlasmaArray.cs` | Fixed | Make the cloak probability independent of frame rate.<br>Convert the per-frame cloak chance to an elapsed-time probability. |
| `4905390226` | `SystemJump.cs` | Fixed | Apply misjump penalties after the arrival flag has been consumed.<br>Capture travel arrival before player setup clears the flag. |
| `4905390232` | `TrafficGate.cs` | Fixed | Cancel pending gate arrivals when the orbit runner changes.<br>Clear queued gate arrivals on becoming passive while retaining flash reset. |
| `4905390242` | `TrafficRadio.cs` | Fixed | Do not report the orbit runner as the killer for an NPC kill.<br>Require the server-assigned active runner of the reported orbit. Close NPC kills without crediting the runner and require a connected killer in that orbit for payout. |
| `4905390249` | `TrafficRadio.cs` | Fixed | Apply the five-second delay to the first Void line.<br>Delay only the first Void transmission by five seconds. |
| `4905390255` | `TrafficRandomEvents.cs` | Fixed | Stop advancing random events when this client loses orbit authority.<br>Block updates while passive and retire an active local event on handoff so vanished ships cannot award a win when authority returns. |
| `4905390263` | `TrafficRandomEvents.cs` | Fixed | Record participants after joining and before checking for victory.<br>Record participants after joining on the same update. |
| `4905390271` | `TrafficRandomEvents.cs` | Fixed | Do not add an out-of-range orbit runner to the reward list.<br>Send only recorded participants and omit empty payouts. |
| `4905390279` | `TrafficSpecials.cs` | Fixed | Do not mark a restricted blueprint as recovered.<br>Report restricted blueprints without consuming discovery progress. |
| `4905390290` | `TrafficSpecials.cs` | Fixed | Fade in the intro track before returning.<br>Advance the intro track fade while suppressing track changes. |
| `4905390302` | `TrafficToll.cs` | Fixed | Pirate base fog materials survive an additive swap.<br>Release owned fog materials when traffic is destroyed. |
| `4905396356` | `ValkyrieLevelsCoop.cs` | Fixed | Hide the battlestation immediately when catch-up reaches step 14.<br>Hide the station immediately when catching up past the jump. |
| `4905396360` | `ValkyrieLevelsCoop.cs` | Fixed | Skip the impact explosion when a follower joins late.<br>Restore persistent fires without replaying the impact during catch-up. |
| `4905396367` | `ValkyrieLevelsFrame.cs` | Fixed | Remove the mission 78 turrets even if the station model is missing.<br>Remove the turrets once regardless of station visibility. |
| `4905396370` | `ValkyrieLevelsMission80.cs` | Fixed | Keep the original flame renderer if the split produces no pieces.<br>Keep the source renderer when no flame pieces were built. |
| `4905390315` | `Wormhole.cs` | Fixed | Accumulate elapsed time before rounding it.<br>Preserve sub-millisecond elapsed time between timer updates. |
| `4905369221` | `WreckBreakup.cs` | Fixed | Calculate the rotation pivot before damping velocity.<br>Rotate about the centre after the actual displacement before damping. |

### 23-tests-flight

**Flight tests**. Tests check velocity against an independent control, inspect which hits survived a full buffer, and fail if a simulation exceeds its step limit.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905421856` | `ArrivalTrafficTests.cs` | Fixed | Destroy the second object when an assertion fails.<br>Release both objects even when an assertion fails. |
| `4905421861` | `AspectAndRandomTests.cs` | Fixed | Use a seed that actually requires rejection.<br>Add a seed whose first draw must be rejected at the largest bound. |
| `4905421868` | `CapitalWeaponTests.cs` | Fixed | Test the firing behaviour named by this test.<br>Name the test for the charge readiness it actually exercises. |
| `4905421873` | `ChorusFlightTests.cs` | Fixed | Check all velocity components during the dash.<br>Compare all velocity components against an undashed twin at every step. |
| `4905421877` | `CollisionVolumeTests.cs` | Fixed | Use geometry that distinguishes one pass from two.<br>Use overlapping boxes with distinct first and second pass results. |
| `4905421880` | `FlightModelTests.cs` | Fixed | Assert that each roll reduces the supplied lean.<br>Assert both restoring signs as well as symmetry. |
| `4905421882` | `GunEchoTests.cs` | Fixed | Assert which hits remain after the buffer fills.<br>Drain the full buffer and check exactly which hits survived, allowing unordered simultaneous callbacks. |
| `4905421888` | `HazardTests.cs` | Fixed | Restore the random state after the storm test.<br>Restore random state in finally after storm sampling. |
| `4905421890` | `HudMessageQueueTests.cs` | Fixed | Assert the specified capacity of twenty.<br>Assert the literal twenty-message limit. |
| `4905421896` | `ManeuverTests.cs` | Fixed | Bound the simulation independently of `Active`.<br>Bound the simulation to 120 steps and assert completion. |
| `4905421900` | `MiningGameTests.cs` | Fixed | Assert that the drill left the ring.<br>Fail when the drill never leaves the ring. |
| `4905421903` | `NavigationWaypointTests.cs` | Fixed | Check the event waypoint before clearing the new route.<br>Check both waypoint slots immediately after replacing the route. |
| `4905421907` | `SfxPanTests.cs` | Fixed | Require a positive pan amount.<br>Pin the intended 0.85 pan amount. |
| `4905421910` | `TrafficPopulationTests.cs` | Fixed | Assert that fractional rounding produces both outcomes.<br>Seed sampling, require both possible values and restore random state. |
| `4905421916` | `TurretFriendlyFireTests.cs` | Fixed | Check the first missile after the target changes.<br>Change the turret target then advance the shots and check opposite steering for pinned and free shots. |
| `4905421923` | `WarpBandsTests.cs` | Fixed | Stop the stopwatch before logging.<br>Stop and capture elapsed time before logging. |
| `4905421931` | `WingmanDeviceTests.cs` | Fixed | Assert the three-second repair duration.<br>Verify half the repair at 150 steps and completion after 300. |

### 24-tests-savesmods

**Save and mod tests**. Tests verify decoded dimensions, exercise Lua listener removal on attached controls, and change state between save and load to detect ineffective restores.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905442561` | `AnimatedTexturesTests.cs` | Fixed | Assert the returned texture's height.<br>Check the loaded texture and both actual dimensions. |
| `4905442567` | `EngineModelTests.cs` | Fixed | Drive emission past the limit before checking `max`.<br>Continue moving for three seconds with long-lived particles and require saturation without overflow. |
| `4905442569` | `EntryPatchTests.cs` | Fixed | Check the original before restoring the returned value.<br>Check the original before restoring the patched value and compare with an independent fixture. |
| `4905442573` | `EntryPatchTests.cs` | Fixed | Use a move whose numeric destination changes meaning after removal.<br>Move the first element to numeric index one and check all three entries. |
| `4905442580` | `EventLuaStepTests.cs` | Fixed | Assert the Lua step’s stored result.<br>Keep the event alive with a wait and check both Lua variable writes. |
| `4905442587` | `ExampleModsTests.cs` | Fixed | Check the manifest’s description value.<br>Parse manifests and require a nonblank description or translation. All 17 shipped examples use translation objects. |
| `4905442592` | `ExampleModsTests.cs` | Partial | Require a behavioural test for each example.<br>Check named loading calls and local constants after filtering comments. This is a source heuristic and cannot prove a behavior assertion runs. |
| `4905437960` | `ModCratesTests.cs` | Fixed | Do not report success when the fallback cannot be checked.<br>Mark the missing original crate asset as an unmet assumption before checking its mesh. |
| `4905437969` | `ModHardpointsToggleTests.cs` | Fixed | Require both model variants before comparing their names.<br>Require both variant assemblies before comparing names. |
| `4905442604` | `ModPackBrowserTests.cs` | Fixed | Exercise the pack navigation instead of setting its private state.<br>Send navigation submissions to the attached view buttons and keep the stale install check. |
| `4905442612` | `ModScriptMoreTests.cs` | Fixed | Dispatch a click before removing the UI callback.<br>Dispatch clicks on an attached element before and after removing its Lua listener and check the complete output. |
| `4905442617` | `ModScriptPatchTests.cs` | Fixed | Assert that the throwing call enters the C# patch.<br>Require the native wrapper to record entry before the exception. |
| `4905442622` | `ModScriptPatchTests.cs` | Fixed | Assert that the throwing call enters the Lua patch.<br>Require a Lua marker for each normal and throwing invocation. |
| `4905442625` | `ModShipAnimatorTests.cs` | Fixed | Test-created animation clips are never destroyed.<br>Collect created clips for destruction in teardown after the roots. |
| `4905437973` | `ModWeaponEffectsTests.cs` | Fixed | Use a second mod to test a foreign effect key.<br>Separate the effect library and consuming item into independently enabled mods. |
| `4905442600` | `ModdingGuideTests.cs` | Fixed | Check that the advertised line resumes the guide without a gap.<br>Match the continuation number to the rows emitted and request the next row. |
| `4905476065` | `PatchExampleModsTests.cs` | Fixed | Assert that valid style assignments change the element.<br>Inspect actual UI styles before and after a late update. Use the explicit Null keyword because a nil table entry is absent in Lua. |
| `4905476068` | `PatchExampleModsTests.cs` | Fixed | Exercise the Lua comparison used for sorting.<br>Sort a known unsorted stock list with a Lua comparator and assert the full result. |
| `4905476072` | `QuestGraphTests.cs` | Fixed | Compare executable lines in order.<br>Require the normalized graph script to preserve line order. |
| `4905476075` | `RoomParticlesTests.cs` | Fixed | Assert that the diagnostic is an error.<br>Assert the malformed entry is reported specifically in warnings. |
| `4905471441` | `SaveGameTests.cs` | Fixed | Make the convoy test require a successful round trip.<br>Require successful saves and loads with sentinel state between each pair. |
| `4905476083` | `ScavengerExampleTests.cs` | Fixed | Scavenger tests leave `AgentGenerator.Rng` advanced.<br>Seed and restore AgentGenerator.Rng in the shared mod test fixture, covering both affected suites. |
| `4905476087` | `ShieldLookTests.cs` | Fixed | Destroy the mesh in a finally block.<br>Release the generated sphere even on assertion failure. |
| `4905476091` | `SkyStarsTests.cs` | Fixed | Restore the previous sky setting on every exit.<br>Restore the prior sky setting via SettingsScope. |
| `4905476094` | `SkyStarsTests.cs` | Fixed | Release the plain material when an assertion fails.<br>Destroy the secondary material in its own finally block. |

### 25-tests-root

**Play mode and session tests**. Tests wait for windows and camera movement, reject empty encounter samples, and verify that playback resumes with the same audio source.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905471442` | `BaseEncounterPlayTests.cs` | Fixed | Reject an empty encounter sample.<br>Reject empty encounter samples including empty overrides. |
| `4905471444` | `BaseMissionPlayTests.cs` | Fixed | Reject an empty mission sample.<br>Reject empty mission samples before iterating. |
| `4905487101` | `CrewTurretAudioTests.cs` | Fixed | Count the audio sources after repeated firing.<br>Requery the loop source and require exactly the same sole instance after the burst and resume. |
| `4905487112` | `InterstellarFlightTests.cs` | Fixed | Difficulty set in the flight fixture is not restored.<br>Preserve difficulty across play tests in the shared sandbox lifecycle. |
| `4905471446` | `InterstellarRecording.cs` | Fixed | Reset the frame counter for each recording.<br>Restart capture numbering with each new output folder. |
| `4905487120` | `IssueFollowupSessionTests.cs` | Fixed | Restore the original resolution after the test.<br>Restore original dimensions and fullscreen mode in finally after the resolution-dependent checks. |
| `4905487148` | `MultiplayerHandOverTests.cs` | Fixed | Reject disappearance of the persistent wreck.<br>Require the destroyed freighter's proxy to remain spawned and kept through handover. |
| `4905487135` | `MultiplayerHandOverTests.cs` | Fixed | Restore the absence of `mp_name`.<br>Restore the multiplayer name or delete the key when originally absent across all five fixtures. |
| `4905487156` | `PlanetRunTests.cs` | Fixed | Wait for camera alignment instead of a fixed delay.<br>Re-aim until the camera-relative angle is below two degrees with a timeout. |
| `4905487164` | `RebuiltPlanetsCheck.cs` | Fixed | Dispose of capture textures when the PNG write fails.<br>Restore both render targets and release capture resources on all exits. |
| `4905487173` | `RecaptureFlightTests.cs` | Fixed | Assert that hull destruction marks the mission as failed.<br>Check the retained mission record for explicit failure. |
| `4905487181` | `SaveEditorPlayTests.cs` | Fixed | Assert that the Kaamo row changes the state.<br>Check the Kaamo state changes before saving. |
| `4905487189` | `SceneSmokeTests.cs` | Fixed | Assert that each station window opens and closes.<br>Wait for each window or lounge view to open and for all to close after Back. Pre-mark first-visit tutorials. |
| `4905487194` | `SceneSmokeTests.cs` | Fixed | Test the docking save without explicitly creating it.<br>Change credits in orbit, dock and wait for the actual autosave before loading it. |
| `4905471451` | `ScreenRecorderTests.cs` | Fixed | Assert the stream types, not the number of `trak` strings.<br>Traverse bounded movie, track and media boxes and require one audio and one video handler. |
| `4905471457` | `ScreenRecorderTests.cs` | Fixed | Restore the previous encoder environment setting.<br>Restore the original recorder environment setting. |
| `4905487206` | `SeamlessPlanetJumpTests.cs` | Fixed | Check the music precondition before the jump.<br>Capture playback state before jumping and require the same live playing source after arrival. |
| `4905487210` | `SeamlessPlanetJumpTests.cs` | Fixed | Do not exclude every ship whose survival the test must check.<br>Require a nonempty ship sample and the original level at the clearing milestone, then check every ship. |
| `4905487228` | `SpaceDustLifetimeTests.cs` | Fixed | Assert that both builds produce live resources.<br>Require live generated resources before both lifetime checks. |
| `4905487238` | `StabilityOverlayTests.cs` | Fixed | Assert that the FPS counter refreshes while paused.<br>Clear the label and wait for it to refill while paused, even at constant FPS. |
| `4905487244` | `StationLifeCheck.cs` | Fixed | Check every weld spot instead of accepting aggregate results.<br>Document the existing miss ratio and median tolerance for the optional mod check. |
| `4905487260` | `StationScaleFlightTests.cs` | Fixed | Assert the effective scale in the story test.<br>Assert chosen scale for every step and verify orbit and model scale for stations. |
| `4905487266` | `TurretStatusExampleTests.cs` | Fixed | Wait for the changed HUD text.<br>Wait for the expected HUD text with a timeout and keep the script error check. |

### 26-docs

**Player and modding guides**. Guides update menu paths, host saves, docking slots, remote builds, decals, equipment, mining and station orders.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905499773` | `combat-equipment.md` | Fixed | Reconcile the Hunt upgrade descriptions.<br>Remove implemented Hunt upgrades from the outstanding list. |
| `4905499777` | `free-flight.md` | Fixed | Describe the Flight style selector consistently.<br>Describe the Flight style selector and default. |
| `4905499783` | `input.md` | Fixed | Reconcile the controller turret binding.<br>Explain contextual D-pad down behavior. |
| `4905499786` | `input.md` | Fixed | Reconcile the camera cycle with separate turret control.<br>Distinguish touch camera cycling from keyboard and controller turret control. |
| `4905499788` | `kaamo-club.md` | Fixed | Reconcile the setting’s menu path.<br>Point to Cosmetics and Convenience. |
| `4905499796` | `mining.md` | Fixed | Clarify the mining beam’s core reservation.<br>Explain full core yield reservation. |
| `4905499804` | `mod-builder-mcp.md` | Fixed | Include Movie mode in the server's availability.<br>Include Movie mode in the listener lifecycle. |
| `4905499809` | `mods-ship-kits.md` | Fixed | Correct the customisation button's scope.<br>Include mod-customized ships without kits. |
| `4905499813` | `mods-ship-kits.md` | Fixed | Update the multiplayer and decals limitations.<br>Remove the obsolete limitation on remote builds and decals. |
| `4905499816` | `mods-weapons-audio.md` | Fixed | Voice-over folder rule contradicts the language list.<br>Document offered language folders and fallback. |
| `4905499828` | `multiplayer-progression.md` | Fixed | Reconcile the squad mission player limit.<br>Align the squad limit with the six-pilot base mission documentation. LFS mission data was left untouched. |
| `4905499831` | `multiplayer.md` | Fixed | Include siege combat in the PvP exceptions.<br>Document all PvP conditions checked by PvpWith. |
| `4905499835` | `multiplayer.md` | Fixed | Save rules conflict for co-op host sessions.<br>Explain the host save exception and docking slot in both sections. |
| `4905499838` | `navigation.md` | Fixed | Include the hostile-contact exception.<br>Include the single-player autopilot exception. |
| `4905499841` | `navigation.md` | Fixed | Reconcile whether Ship cruise disables the preference.<br>Describe the disabled cruise row and retained value. |
| `4905499842` | `options.md` | Fixed | Reconcile the Gameplay Experience descriptions.<br>Document scoped gameplay presets and persistent Custom selection. |
| `4905499846` | `player-built-stations.md` | Fixed | Update the factory status.<br>Link the timed job and repeat order update. |
| `4905499848` | `player-built-stations.md` | Fixed | Correct the jumpgate contribution location.<br>Specify in-space delivery in the construction orbit. |
| `4905499851` | `player-built-stations.md` | Fixed | Clarify ownership of sponsored gates after a transfer.<br>Explain ownership on transfer, reconstruction and reclamation. |
| `4905499854` | `saves.md` | Fixed | Link to the proposed policy.<br>Link the existing gameplay preset values section. |
| `4905499862` | `shop.md` | Fixed | Reconcile the free-roam economy description.<br>Clarify that Android is the default economy. |
| `4905499863` | `shop.md` | Fixed | Reconcile the held-buy capacity limit.<br>Explain how held buying counts stock when cargo is already full. |

### 27-app-and-more

**Platform, graphics and capture**. Incomplete file listings cannot authorize deletion. Failed uploads preserve the local project. Capture checks encoder completion and releases resources after output errors.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905471387` | `ClipEncoder.java` | Fixed | Restore the source limit before reading HDR chroma.<br>Reset the HDR buffer after copying a frame. |
| `4905471397` | `ClipEncoder.java` | Fixed | Failed encoder starts can leak codec instances.<br>Release codecs independently even when stopping fails. |
| `4905471392` | `ClipEncoder.java` | Fixed | Do not report successful finalisation without encoder EOS.<br>Drain while retrying EOS with a bounded two-second wait and timeout diagnostics. |
| `4905471407` | `ClipProvider.java` | Fixed | Handle failures across the full gallery export.<br>Handle MediaStore creation and publishing failures and clean up incomplete entries. |
| `4905476038` | `ModImportActivity.java` | Fixed | Restored picker results can crash the app.<br>Restore import paths after activity recreation and reject missing state. |
| `4905471417` | `SaveFolderActivity.java` | Fixed | Reject incomplete provider listings before applying deletions.<br>Fail incomplete or loading document queries before reconciling files. |
| `4905476041` | `SaveFolderActivity.java` | Fixed | A failed upload can make the next sync overwrite the intact local project with a partial remote copy.<br>Journal an upload before writing and retry interrupted transfers from the local file. |
| `4905471412` | `SaveFolderActivity.java` | Fixed | Report a failed lookup instead of reporting absence.<br>Propagate unavailable lookup cursors instead of treating them as absent documents. |
| `4905471420` | `SaveFolderActivity.java` | Fixed | Abort synchronisation when local enumeration fails.<br>Abort on unreadable local directory listings. |
| `4905471424` | `SaveFolderActivity.java` | Fixed | Check deletion success before discarding its history.<br>Stop before advancing the baseline when deletion or directory cleanup fails. |
| `4905471430` | `SaveFolderActivity.java` | Fixed | Preserve local descendants when a remote file conflicts with a directory.<br>Check file and directory conflicts before sync. |
| `4905476044` | `SaveFolderActivity.java` | Fixed | Checkpoint only versions that were reconciled.<br>Persist observed transfer metadata through a staged baseline file. |
| `4905471434` | `SaveFolderActivity.java` | Fixed | Use a temporary filename that cannot collide with a mirrored file.<br>Use a unique staging file and replace only on successful copy. |
| `4905471436` | `SaveFolderActivity.java` | Fixed | Propagate recursive deletion failures to the mirror caller.<br>Report unsuccessful recursive deletes. |
| `4905476050` | `PhoneHaptics.mm` | Fixed | Keep engine failures separate from hardware support.<br>Allow later haptics initialization after transient failures. |
| `4905476055` | `PhoneHaptics.mm` | Fixed | Prevent an old idle-stop notification from clearing a new player.<br>Ignore stale pulse cleanup callbacks with a generation counter. |
| `4905471437` | `HazardVolume.shader` | Fixed | Use the scaled render-target dimensions for screen UVs.<br>Use scaled screen dimensions for hazard coordinates. |
| `4905457621` | `RebuiltPlanet.hlsl` | Fixed | Move the ring gradient calls out of the visibility branch.<br>Compute ring derivatives ahead of divergent sampling. |
| `4905457629` | `HdrCalibration.shader` | Fixed | Rename the reserved identifier `half`.<br>Rename the reserved shader variable. |
| `4905457631` | `PhotoBlur.shader` | Fixed | Use the same source texels for colour and depth weighting.<br>Point-sample prefilter colour with its weight. |
| `4905457635` | `PhotoZoom.shader` | Fixed | Exclude foreground colour before filtering zoom samples.<br>Match zoom colour sampling to the weight tap. |
| `4905468742` | `WebAdmin.html` | Fixed | Do not load mutable third-party JavaScript on the admin page.<br>Serve local inline CSS and remove the CDN from the page policy. |
| `4905463861` | `WebAdmin.html` | Fixed | Do not let an old request log out a new session.<br>Discard responses from earlier sessions and avoid stale timers. |
| `4905463867` | `WebAdmin.html` | Fixed | Broken Authentication<br>Keep the app open for retry after an unconfirmed logout. |
| `4905468750` | `WebAdmin.html` | Fixed | Sensitive Data Exposure<br>Hide password commands from output and history and clear session buffers on logout. |
| `4905468754` | `WebAdmin.html` | Fixed | Overlapping log polls can duplicate entries and reset the buffer.<br>Serialize log pulls within each session. |
| `4905468746` | `WebAdmin.html` | Fixed | Expose which login mode is selected.<br>Expose login modes as grouped pressed buttons. |
| `4905463872` | `WebAdmin.html` | Fixed | Close pending admin dialogues when the session ends.<br>Cancel open dialogs on session loss. |
| `4905463879` | `WebAdmin.html` | Fixed | Keep keyboard focus on the navigation during polls.<br>Retain tab buttons and update their labels and selection in place. |
| `4905457636` | `ChorusPlanet.shader` | Fixed | Keep the macro textures continuous across the longitude seam.<br>Round horizontal macro repeats and scale gradients consistently. |
| `4905457642` | `KhadorFx.shader` | Fixed | Khador sprite quads keep an object-space offset.<br>Build the sprite from the object origin. |
| `4905457645` | `NebulaCloud.shader` | Fixed | Calculate the cloud fade from the fragment's distance.<br>Interpolate displacement and compute distance and direction per fragment. |
| `4904968946` | `AppHooksInstaller.cs` | Fixed | Return success only when the flight HUD accepts the message.<br>Return the HUD queue availability through both UI layers. |
| `4904968953` | `Bootstrap.cs` | Fixed | HDR settings stop reaching the rendered volume after a scene load.<br>Leave the shared HDR profile under ApplyHdr control. |
| `4904968950` | `Bootstrap.cs` | Fixed | HDR state can go stale after a startup request.<br>Use the requested mode only during an outstanding output change. |
| `4904968956` | `FrameGeneration.cs` | Fixed | Show the restart requirement for Streamline features after turning off FSR.<br>Include other offered graphics features when checking for a restart. |
| `4904968959` | `FrameGeneration.cs` | Fixed | Anti-Lag can cap benchmark runs at the saved frame rate.<br>Disable the Anti-Lag frame cap during benchmarks. |
| `4904968986` | `FrameGenerationPass.cs` | Fixed | Destroy the diagnostic texture even if writing the PNG fails.<br>Handle dump failures and always destroy the temporary texture. |
| `4904968991` | `HitchLogger.cs` | Fixed | Handle write failures after the hitch log opens.<br>Disable a failed log writer and close it during teardown. |
| `4904968994` | `MouseButtonDebounce.cs` | Fixed | Preserve distinct clicks when one input update processes both.<br>Track alternating edges per button and drain them in order, tested independently of the input runtime. |
| `4904969002` | `PlayerAssetsCheck.cs` | Fixed | Restore the selected interface style after the capture.<br>Capture each menu style explicitly and restore the original preference. |
| `4904969005` | `PlayerAssetsCheck.cs` | Fixed | Count a missing UI capture as a check failure.<br>Count missing UI panels as failures. |
| `4904969007` | `PlayerAssetsCheck.cs` | Fixed | Stop the dependent check when readiness times out.<br>Stop dependent capture steps after timeouts and close a timed-out map. |
| `4904969010` | `PlayerAssetsCheck.cs` | Fixed | Count a missing main camera as a check failure.<br>Count missing cameras alongside renderer errors. |
| `4904969013` | `PlayerAssetsCheck.cs` | Fixed | Release capture resources if PNG output fails.<br>Restore render targets and camera state and dispose screenshot resources on errors. |
| `4904969022` | `SteamDeckRelaunch.cs` | Fixed | Preserve raw Linux arguments across the relaunch.<br>Preserve raw Linux argument bytes and free native argument buffers on failure. |
| `4904923884` | `VrRig.cs` | Fixed | Keep a captured UI press active until trigger release.<br>Latch presses at trigger-down and retain them over blank areas and off-screen until release or return to flight controls. |
| `4904923891` | `AeiImage.cs` | Fixed | Reject zero-sized images before decoding pixels.<br>Reject empty decoded images while retaining header inspection. |
| `4904923896` | `AeiImage.cs` | Fixed | Check the compressed length without adding it to the offset.<br>Check the compressed size against remaining bytes. |
| `4904923913` | `AeiImage.cs` | Fixed | Validate DXT block and output sizes before allocating pixels.<br>Check required block bytes and output size before allocating, including direct DXT and ETC1 calls. |
| `4904923928` | `AeiImage.cs` | Fixed | Reject unsupported PVRTC dimensions before looking up words.<br>Validate padded PVRTC dimensions and word grids. |
| `4904923904` | `AeiImage.cs` | Fixed | Check crop bounds against each image axis.<br>Check crop bounds before copying rows. |
| `4904923932` | `AeiImage.cs` | Fixed | Reuse interpolation scratch storage.<br>Move interpolation scratch storage to the stack. |
| `4904923936` | `AemMesh.cs` | Fixed | Handle truncation while reading the mesh header.<br>Normalize incomplete mesh header failures. |
| `4904923954` | `AemMesh.cs` | Fixed | Bound mesh tree depth before descending into children.<br>Limit nested mesh parsing to 256 levels. |
| `4904923946` | `AemMesh.cs` | Fixed | Mark the mesh as truncated when the final animation is incomplete.<br>Propagate animation truncation to the mesh and sidecar. |
| `4904923965` | `DerivedImages.cs` | Fixed | Do not publish a HUD sprite when its atlas rectangle does not fit.<br>Skip out-of-atlas cuts and report them through the converter. |
| `4904923975` | `FsbBank.cs` | Fixed | Validate each FSB section before reading sample records.<br>Validate bank sections, chunks, names and sample ranges. |
| `4904924012` | `FsbBank.cs` | Fixed | Reject zero channels before calculating the IMA block count.<br>Reject zero channels in banks and the IMA decoder. |
| `4904923980` | `FsbBank.cs` | Fixed | Sample channel counts and data offsets read the wrong header bits.<br>Decode both channel bits and use 32-byte sample offsets. |
| `4904924014` | `GameTables.cs` | Fixed | Validate the item type before indexing `Types`.<br>Report invalid item types with the item index. |
| `4904924023` | `LangFile.cs` | Fixed | Handle language decoding errors as format errors.<br>Wrap malformed UTF-8 in FormatException. |
| `4904996080` | `OriginalConverter.cs` | Fixed | Path Traversal<br>Check normalized output paths against the cache directory. |
| `4905033136` | `OriginalConverter.cs` | Fixed | Do not use raw macOS string IDs when remapping fails.<br>Report unexpected edition string counts before mapping or assigning English. |
| `4905033142` | `OriginalConverter.cs` | Fixed | Preserve the macOS edition when the selected folder is the app bundle.<br>Preserve the app directory prefix during folder conversion. |
| `4905457649` | `Backdrop.shader` | Fixed | Apply the streak cap after HDR colour adjustments.<br>Cap the final streak contribution after tint and glow. |
| `4905457655` | `GoF2Deband.hlsl` | Fixed | Use two decorrelated noise samples for triangular dither.<br>Use a second noise gradient with swapped axes. |
| `4905457670` | `Hull.shader` | Fixed | Set the instance and eye before evaluating wreck coverage.<br>Set instance and stereo state before reconstructing depth-pass positions. |
| `4905457679` | `HullForwardPass.hlsl` | Fixed | Wrap elapsed time before converting the glow phase to `half`.<br>Wrap time in float precision before computing wave intensity. |
| `4905457681` | `HullForwardPass.hlsl` | Fixed | Hangar key-light swap darkens shadowed mod hull pixels.<br>Use the shadowed key light for subtraction and unshadow the replacement. |
| `4905457682` | `HullWreck.hlsl` | Fixed | Wreck depth prepasses reconstruct the wrong world point on OpenGL-family backends.<br>Convert depth to clip range on forward-Z platforms. |
| `4905457696` | `SpaceSky.shader` | Fixed | Apply HDR debanding to the rift's destination sky too.<br>Use the shared debanded warp path for the rift. |
| `4905457701` | `SpaceSkyCore.hlsl` | Fixed | Do not apply the outgoing exposure to the destination sky.<br>Deband and expose each sky before blending without dividing by exposure. |
| `4905457707` | `SpaceSkyCore.hlsl` | Fixed | Preserve a single sky direction at the rear warp pole.<br>Fade distortion and bands at the rear pole. |
| `4905463882` | `GoF2Common.uss` | Fixed | Reduce motion still animates Load rows.<br>Override slot transitions in reduced motion mode. |
| `4905463890` | `GoF2Original.uss` | Fixed | High contrast values lose to Original values when both classes apply.<br>Restore high contrast tokens and remove textured panel backgrounds in Original style. |
| `4905463894` | `MainMenu.uss` | Fixed | Preserve the primary style for Join and Host.<br>Apply primary action styling after generic multiplayer actions. |
| `4905463903` | `OriginalFlight.uss` | Fixed | The key legend can sit behind the map action buttons in Original style.<br>Anchor the key above the full height of its action column. |
| `4905463908` | `OriginalMainMenu.uss` | Fixed | Keep the 64-unit touch minimum on the Original title menu.<br>Restore the phone button minimum height to 64 pixels. |
| `4905463912` | `OriginalStation.uss` | Fixed | Give level and XP a separate position from cargo.<br>Give the level label its own left-hand area clear of the cargo label. |

### 28-native-and-more

**Native graphics and interface tests**. GPU completion governs XeSS cleanup. Timing checks ignore old results. Content refresh releases unused resources, and tests exercise scrolling and equipment delivery.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `codex-08-0` | `OriginalContent.cs` | Fixed | Shader-template enumeration leaks temporary materials<br>Builder and test scope temporary shader materials through their last use. |
| `4905367347` | `OriginalModels.cs` | Fixed | Release the persistent template hierarchy before discarding its owner.<br>Destroy the persistent template holder on Play mode refresh. |
| `codex-08-1` | `OriginalSkies.cs` | Partial | Content refresh drops generated GPU objects without destroying them<br>Release inactive sky materials and cubes. Active ones stay alive and later detachment is not tracked. This change crashed player builds at startup until a8f618d0c on 22 December. |
| `4905416654` | `DragScroll.cs` | Fixed | Normalise drag velocity by elapsed time.<br>Normalize movement by elapsed milliseconds and suppress inertia after an idle release. |
| `4905416662` | `LanguageFlags.cs` | Fixed | Reuse the constant painter arrays.<br>Reuse painter coordinates and pattern arrays. |
| `4905416666` | `UiFont.cs` | Fixed | Invalidate the font caches after removing an imported file.<br>Invalidate the full path and loaded font on removal and evict the install target. Test uses a cache sentinel. |
| `4905416676` | `UiLayout.cs` | Fixed | Apply the physical-size check to detected handhelds.<br>Apply the physical threshold to detected handhelds and test both sides. |
| `4905371323` | `CubeStripTests.cs` | Fixed | Destroy both transient textures on every exit.<br>Destroy strip and cube in finally. |
| `4905371332` | `DataUiTestKit.cs` | Fixed | Check for the originals before skipping a missing generated asset.<br>Gate the Vossk test on source availability before requiring generated assets. |
| `4905371335` | `DataUiTestKit.cs` | Fixed | Restore the unloaded localisation state.<br>Restore an unloaded table via Forget. |
| `4905371339` | `DataUiTestKit.cs` | Fixed | Require four hexadecimal digits in a JSON Unicode escape.<br>Reject whitespace mixed with Unicode hex digits. |
| `4905371343` | `LocalizationDataTests.cs` | Fixed | Read the current English table on a test rerun.<br>Count current English entries each run. |
| `4905371346` | `LocalizationDataTests.cs` | Partial | Require a localisation call to establish that a key is used.<br>Exclude tests and comments and narrow dynamic key families. Exact literals and known prefixes still approximate actual calls. |
| `4905371352` | `OriginalModelsTests.cs` | Fixed | Use the sandbox fixture for this stateful test.<br>Restore the previous content override and refresh after both fixtures. |
| `4905371354` | `PlayerCopyTests.cs` | Fixed | Release the atlas when an assertion fails.<br>Destroy the atlas in finally. |
| `4905371361` | `PlayerCopyTests.cs` | Fixed | Exclude assemblies without renderers from the success count.<br>Only count assemblies containing renderers. |
| `4905371364` | `VosskBarBotsTests.cs` | Fixed | Require the room material before comparing assignments.<br>Require a non-null room material. |
| `4905371370` | `VosskBarBotsTests.cs` | Fixed | Require a renderer before checking its material.<br>Require a renderer on each bot. |
| `4905371377` | `VosskBarBotsTests.cs` | Fixed | Check each end-arm start against the 22-second period.<br>Check each end-arm time modulo 22 seconds. |
| `4905426320` | `FacilitiesTests.cs` | Fixed | Capture the fallback product before buying the facility.<br>Read the fallback choice before purchase. |
| `4905371386` | `FacilitiesTests.cs` | Fixed | Verify that a refused purchase preserves construction goods.<br>Compare cargo before and after refusal. |
| `4905426324` | `HangarMountTests.cs` | Fixed | Mount the cloak with the ordinary slots full.<br>Check the full-slot refusal and then mount via the enabled bay. |
| `4905371391` | `HangarShipTests.cs` | Fixed | Check the ammunition on the hull that goes into storage.<br>Check the stored stack amount. |
| `4905426326` | `HangarSlotTests.cs` | Fixed | Assert the packed slot positions on the new hull.<br>Verify packed slot numbers alongside IDs. |
| `4905426329` | `HangarSlotTests.cs` | Fixed | Verify that the trade-in returns the overflow gun to the hold.<br>Require overflow cargo. |
| `4905426336` | `HangarTradeTests.cs` | Fixed | Capture stock order before the first `ShopItems` call.<br>Snapshot before sorting and compare after both calls. |
| `4905371392` | `HangarTradeTests.cs` | Fixed | Exercise the hold limit through the bulk-buy operation.<br>Share the held purchase count with the UI and test one free ton and a full hold. |
| `4905371395` | `HangarTradeTests.cs` | Fixed | Bound the transaction loops so regressions fail the test.<br>Bound both loops and assert refusal on the fourth attempt. |
| `4905371401` | `InventoryTests.cs` | Fixed | Check the cloned amount before changing it.<br>Assert copied amount before mutation. |
| `4905426338` | `InventoryTests.cs` | Fixed | Do not use the removed row to check for a copy.<br>Mutate the original mod list after insertion to verify copying. |
| `4905426356` | `KaamoPurchaseDeliveryTests.cs` | Fixed | Check the equipment and mod contents after delivery.<br>Compare equipment and mod values as well as references. |
| `4905426359` | `WasteProcessingTests.cs` | Fixed | Exercise a second sorting before checking counter continuity.<br>Compare split and whole sortings with the same run ID and totals. |
| `4905426363` | `EventBarMissionOfferTests.cs` | Fixed | Assert the mission title after the conversation.<br>Register a named offer and verify the title after conversation. |
| `4905426370` | `EventGraphFilesTests.cs` | Fixed | Fail when an executable step has no node marker.<br>Require valid markers outside metadata and generated declarations. |
| `4905426376` | `SiegeMissionTests.cs` | Partial | Assert the operations in the selected wave branches.<br>Check healing and a distinct final spawn. The LFS mission was unavailable to confirm the flagship ID. |
| `4905421936` | `LodMeshesTests.cs` | Fixed | Restore the LOD preference after this test.<br>Scope LOD settings to the test. |
| `4905421943` | `MapAnimationPreferenceTests.cs` | Fixed | Assert each sound dispatch, not `AudioSource` existence.<br>Remove the first sound source before checking click dispatch. |
| `4905421946` | `MouseGestureTests.cs` | Fixed | Test scrolling through the registered pointer callbacks.<br>Send drag events through an attached list row and check the scroll offset. |
| `4905421956` | `OptionsCatalogTests.cs` | Fixed | Register the interface-style test with NUnit.<br>Register the interface reset test. |
| `4905421953` | `OptionsCatalogTests.cs` | Fixed | Check more than the first setting on each other tab.<br>Exercise changeable options individually and include tools and accessibility in overlap checks. |
| `4905421958` | `OptionsOrganizationTests.cs` | Fixed | Remove the consent assertion on the disconnected block.<br>Remove the disconnected consent assertion. |
| `4905426361` | `PhotoModeTests.cs` | Fixed | Restore the photo settings after each test.<br>Restore the default FOV and reset photo state. |
| `4905426368` | `PhotoModeTests.cs` | Fixed | Assert each reset value separately.<br>Assert each reset channel independently. |
| `4905421960` | `RecorderYuvTests.cs` | Fixed | Restore the previous active render texture.<br>Restore the prior active render target before disposal. |
| `4905421963` | `RemakeDefaultSettingsTests.cs` | Fixed | Check the visible preset selection after refresh.<br>Check the refreshed gameplay choice and narrow the test name to that preset. |
| `4905421968` | `ScreenCutoutTests.cs` | Fixed | Distinguish layout invalidation from layout application.<br>Name the test for layout revision invalidation. |
| `4905421973` | `SettingsTests.cs` | Fixed | Require the Android render scale to be below 100%.<br>Require Android scale at or below 95 percent. |
| `4905421977` | `SettingsTests.cs` | Fixed | Request enabled MSAA when testing the temporal override.<br>Apply temporal MSAA suppression in the shared helper and test enabled samples. |
| `4905421984` | `TouchFreeFlightTests.cs` | Fixed | Assert the diagonal's sign as well as its slope.<br>Assert positive horizontal direction. |
| `4905463931` | `gof2_fsr.cpp` | Fixed | The wave64 wrapper can request a subgroup size the device does not support.<br>Gate wave64 on device feature enablement, supported sizes and compute stage. |
| `4905463950` | `gof2_fsr.cpp` | Fixed | Release the last FSR context after it becomes safe.<br>Poll a native retirement flag and submit null destroy events until the Vulkan safe frame permits cleanup. |
| `4905463940` | `gof2_fsr.cpp` | Fixed | Do not count a timestamp result from an earlier use of the slot.<br>Skip timestamp reuse until the recorded frame is safe. |
| `4905463946` | `gof2_fsr.cpp` | Fixed | Calculate timestamp differences at the queue family's counter width.<br>Read the queue family timestamp width and mask wrapped deltas. |
| `4905463961` | `gof2_streamline.cpp` | Fixed | Cache DLSS-G options only after the SDK accepts them.<br>Cache only accepted DLSS-G options. |
| `4905463963` | `gof2_streamline.cpp` | Fixed | Report the Reflex cap as active only when Reflex can pace the frame.<br>Require availability, accepted limit and successful Reflex sleep. |
| `4905463955` | `gof2_streamline.cpp` | Fixed | Match launch switches against parsed arguments.<br>Parse Windows arguments and compare complete switches. |
| `4905463957` | `gof2_streamline.cpp` | Fixed | Do not give Unity the DXGI handle that the pace worker uses.<br>Publish the worker handle only on duplication success and preserve failed worker state. |
| `4905463969` | `gof2_streamline.cpp` | Fixed | Read and reset the presentation counters as a pair.<br>Accumulate and drain presentation counts in one atomic operation. |
| `4905463975` | `gof2_xess.cpp` | Fixed | Use GPU completion to retire XeSS contexts.<br>Wait for the D3D12 frame fence with time fallback only without a fence value. |
| `4905463979` | `gof2_xess.cpp` | Fixed | Service retirement after the final destroy event.<br>Poll pending XeSS retirement once per rendered frame even after switching providers. |

### 29-tests-multiplayer-and-more

**Texture encoding, tests and server builds**. Mipmaps average colour in linear light and retain odd edges. Tests exercise serialization, route length and story progression. Server builds separate licensing from project execution and report return failures.

[Index](#pack-index)

| Finding | File | Status | Issue and outcome |
|---|---|---|---|
| `4905396398` | `ModTextureEncoder.cs` | Fixed | Filter sRGB colour channels in linear space.<br>Filter sRGB channels in linear light with an input lookup table and rounded conversion back. Reference the encoder from EditMode tests. |
| `4905396384` | `ModTextureEncoder.cs` | Fixed | Keep the alpha channel when any pixel is below 255.<br>Preserve all alpha values below 255 and check block length even without DXT upload support. |
| `4905396392` | `ModTextureEncoder.cs` | Fixed | Include the last row and column when downsampling odd mip dimensions.<br>Weight odd dimensions by exact source pixel overlap while preserving the even box filter. |
| `4905396405` | `ModTextureEncoder.cs` | Fixed | Test multiplier 2 when the initial EAC multiplier is 1.<br>Check both adjacent EAC multipliers independently within 1 to 15. |
| `4905437870` | `CoopCampaignTests.cs` | Fixed | Use different won flags to test preservation.<br>Exercise both initial guest win states against a losing leader. |
| `4905437872` | `FactionBountiesTests.cs` | Fixed | Record pending kills before switching bounties off.<br>Track a second unposted target through disable and re-enable. |
| `4905437882` | `MiningSiteTests.cs` | Fixed | Restore `Random.state` in a `finally` block.<br>Restore random state in finally around field creation. |
| `4905437889` | `NetAggressionTests.cs` | Fixed | Check that a negative hit does not subtract damage.<br>Verify a negative hit cannot offset subsequent positive damage. |
| `4905437891` | `NetAggressionTests.cs` | Fixed | Check hostility after the first deadline expires.<br>Shorten the hostile deadline and verify a new hit refreshes it. |
| `4905437895` | `NetAggressionTests.cs` | Fixed | Require an intermediate position for a small move.<br>Pass an explicit frame delta and require movement strictly between endpoints. |
| `4905437898` | `NetCommandsTests.cs` | Fixed | Assert that `/restrict` changes what the pilot can do.<br>Check both applied flag masks and restore prior state. |
| `4905437900` | `NetFactionsTests.cs` | Fixed | Check the public snapshot before reading it back.<br>Reject private identifiers in the serialized public snapshot itself. |
| `4905437902` | `NetGuardTests.cs` | Fixed | Check the exact drop that kicks the client.<br>Probe fresh clients on either side of the exact 1500-drop boundary. |
| `4905437905` | `NetGuardTests.cs` | Fixed | Confirm that the client is kicked before testing reset.<br>Require an actual kick before clearing it. |
| `4905437908` | `NetGuardTests.cs` | Fixed | Exercise an out-of-range infrastructure override.<br>Exercise both storage capacity boundaries, item count overflow and negative rename price. |
| `4905437910` | `NetWireTests.cs` | Fixed | Restore the random state after the rotation test.<br>Restore random state even on rotation assertion failure. |
| `4905437911` | `NetWireTests.cs` | Fixed | Exercise serialisation in the status round-trip test.<br>Serialize all status fields with Netcode buffers and test equality separately. |
| `4905437914` | `PlayerIdentityTests.cs` | Fixed | Assert that player identity is disabled by default.<br>Assert identity is disabled by default. |
| `4905437917` | `MusicTracksTests.cs` | Fixed | Check the tracks that are off when Sound resets.<br>Check both Specter settings after sound reset. |
| `4905437925` | `NpcHullGunTests.cs` | Fixed | Test the default before the fixture overwrites it.<br>Test the empty mission constant directly and drop the fixture initialization claim. |
| `4905437928` | `TrafficGateTests.cs` | Fixed | Test whether the economy caller disables civilian gate traffic.<br>Share the production freight decision with the test and check enabled and disabled convoy controls. |
| `4905437930` | `TrafficPlanCountTests.cs` | Fixed | Require raiders on every Extreme Loma visit.<br>Require raiders in every build, both count endpoints and no civilian groups. |
| `4905437933` | `TrafficPlanCountTests.cs` | Fixed | Check raider counts and ship properties at both pirate loot orbits.<br>Run the same count and individual checks for both pirate orbits. |
| `4905437936` | `TrafficPlanCountTests.cs` | Fixed | Check that the local fighters can share one spawn centre.<br>Bound the full spread along each coordinate axis. |
| `4905437941` | `TrafficPlanSpecialsTests.cs` | Fixed | Require free hold space before testing the cargo transfer.<br>Use an empty hold with positive free capacity and restore prior cargo in finally. |
| `4905437945` | `TrafficPlanSpecialsTests.cs` | Fixed | Check the carrier's x bound.<br>Check the carrier horizontal coordinate as well. |
| `4905437951` | `TrafficPlanSpecialsTests.cs` | Fixed | Test the option-off case in an orbit that can spawn fleet battles.<br>Use Union with capital ships disabled and a matching enabled control. |
| `4905437957` | `TrafficPlanSpecialsTests.cs` | Fixed | Exercise the campaign cutoff in story mode.<br>Check Union at 103 and 104 and during free play. |
| `4905487015` | `AchievementsTests.cs` | Fixed | Restore the original medal setting.<br>Restore the previous session medal setting through scope disposal. |
| `4905476095` | `ChallengeRivalTests.cs` | Fixed | Use an independent oracle for rival dialogue.<br>Pin outcome-specific localization keys independently of the line selection. |
| `4905487022` | `CrewTests.cs` | Fixed | Restore `Settings.CrewCargoDrop` in the two tests that change it.<br>Snapshot and restore preferences around crew tests. Per-game rules are reset with the sandbox. |
| `4905476097` | `CrewTests.cs` | Fixed | Assert that the loaded lounge retains its offers.<br>Check crew count and the original named mission after re-entry. |
| `4905476098` | `GameNamesTests.cs` | Fixed | Reject missing-text placeholders for known names.<br>Reject fallback identifiers for known names. |
| `4905476101` | `GameNamesTests.cs` | Fixed | Scan C# invocations, not raw file text.<br>Ignore line comments and allow whitespace before the opening parenthesis. |
| `4905476108` | `RadioTests.cs` | Fixed | Check that repeated catch-up does not restart the line.<br>Compare duplicate catch-up timing and final idle state with a control radio. |
| `4905476114` | `StoryAdvanceTests.cs` | Fixed · **Corrected** | Fail the mission-table test if the campaign stops advancing.<br>Require each advance to move forward. **Review.** The loop tests Story.Index but the new progress assertion checked only the returned step. Advance could return next without updating the campaign and leave this test looping. Also assert that Story.Index matches the advancing return value before any continue. |
| `4905476122` | `StoryAdvanceTests.cs` | Fixed | Assert that returning the player's ship restores its equipment.<br>Check restored mounted items after both loaners. |
| `4905476132` | `StoryMissionSelectTests.cs` | Fixed | Assert the exact replay reward.<br>Require the exact replay balance. |
| `4905476140` | `StoryRulesTests.cs` | Fixed | Check all stations for a hunt marker.<br>Check every station for a marker and the documented mission centre separately. |
| `4905476142` | `StoryTableTests.cs` | Fixed | Check that radio speaker IDs identify known speakers.<br>Bound page speakers by the table and allow the extra radio sentinel. |
| `4905476146` | `StoryTableTests.cs` | Fixed | Check that disabling tutorials preserves the other dialogue.<br>Compare every filtered page sequence including order with a separate step-zero check. |
| `4905487046` | `GalaxyMapTests.cs` | Fixed | Compare route lengths with an independent shortest-distance result.<br>Check reachability and shortest path length against breadth-first traversal and honor null for identical endpoints. |
| `4905487057` | `OrbitScaleTests.cs` | Fixed | Test depends on a shared station-scale preference.<br>Reset only the station scale key inside a restoring scope. |
| `4905487065` | `SkySphereSmoothingTests.cs` | Fixed | Assert the midpoint UV values, not only their spacing.<br>Require all 81 distinct UV grid points and the unchanged four corners. |
| `4905487077` | `SpinJobTests.cs` | Fixed | Keep expected membership independent of `Spin.index`.<br>Track expected membership separately and assert registration on enable. |
| `4905499881` | `README.md` | Fixed | Use the current Unity Editor version.<br>Match the project version in the badge and setup instructions. |
| `4905499884` | `SERVER.md` | Fixed | Broken Authentication<br>Clarify configured token precedence and restart instructions in both places. |
| `4905505909` | `build-server.sh` | Fixed | Sensitive Data Exposure<br>Isolate activation and return from project execution using a temporary volume and private build copy. Container behavior was mocked only. |
| `4905505913` | `build-server.sh` | Fixed | Report a failed licence return.<br>Return the licence on build failure and propagate return errors after successful builds. Mocked success and failure combinations passed. |
| `4905505918` | `unity-sh` | Fixed | Preserve valid, already assembled shell commands.<br>Only repair fragmented commands with an open quote. Wrapper checks ran under sh with the interpreter substituted because dash is absent. |
