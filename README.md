# The Punishment: Loser’s Kick-Off — V4.10

Requires Node.js 18+. Run `npm start` in this directory, then open http://localhost:3000. For remote play deploy this directory to Railway as a Node service, expose its HTTP port and share the public URL. Create or join a room with the same six-character code. Races run independently on each device; room scores refresh once per second. Configure `DATA_DIR` to a mounted persistent volume (e.g. `/data`) for server leaderboard storage. Room state is in memory and resets on restart. Use only one server instance. Optional real trophy: place `trophy.png` in `public/`. Local achievements are stored in the browser; server rankings are stored separately. The server checks kick inputs and computes outcomes but is not cheat-proof.

Controls: arrows to aim; Space starts power, locks power, locks accuracy. Click cooler to start the virtual drink minigame; tap Space in the green zone twice for a virtual beer or three times for a virtual Smirnoff Ice, at your own pace. No real drinking required. Royal abilities: Jack Golden Ice (+2 fictional units); Grant Gust (+10 mph for next kick); Greg Quake (shakes accuracy meter); Jimmy Jinx (hides target). All regular ice events add one fictional unit after the minigame. Each spectator can ice once per kicker. Skip the remaining timeout after the minigame. Nikita's ghosts, park interruptions, walks of shame, rare double doinks, achievements and text heckles are enabled.


## Version 4.2
Six fictional impairment levels (16+ = Shitfaced); all four kickers visible on the field; clickable trophy; corrected title years; stylized NYC skyline; rare Peanut Butter Cowboy (0.6% per attempt, 3.5% effective power loss for one kick). Rare gameplay events are issued by the room server in online mode. Install and host using the instructions above. All consumption and impairments are simulated only. The skyline is an artistic interpretation, not a surveyed view.

V4.3 patch: McCarren Park Chaos probability reduced to 12% per eligible attempt.

V4.5: Progressive virtual sip difficulty based on cumulative fictional drink count, capped at 16 units. Two timing hits for beer; three for Ice. The target shrinks and the marker speeds up. No penalty for missing. Server scoring and drink effects are unchanged.

## V4.6 high scores
Each make earns 100 + 10 × (distance − 25) points, each miss costs 50, and five makes earn a 500-point completion bonus. Scores have a zero floor; maximum 2,000. Rank by points, then fewer attempts, then fewer virtual drink units. Existing records with distance statistics are recalculated. Livvy encounter: 0.6% per eligible attempt; once per kicker per game. Other rare-event odds remain unchanged.

## V4.7 celebrity substitution
Rare event roll per attempt: Joseph Gordon-Levitt 0.3%, Livvy 0.9%, Cowboy 0.6%, poop 1.1%, Mamdani 1.7%; Park Chaos independently 10% when eligible; tax remains 0.2% per eligible Golden Ice. Existing per-player eligibility limits remain. Joseph enters, automatically kicks a guaranteed make at the current distance, and earns normal points and one attempt. Server authorizes this effect from the rolled event and clears it after the shot. Fictional cameo with a stylized illustrated character.


V4.8: skippable tutorial, kneeling virtual Smirnoff Ice, frozen uprights until a make, Terror Kick (1% eligible attempt; stylized supernatural movie scene), Baby Kick (1%; toy doll, 4% power penalty, +150 on make). Bonus points are scored on the server and persisted. Maximum base score remains 2,000 before event bonuses.


## V4.9
Unique text heckles drawn without replacement per game: 24 for each character plus 48 shared lines. If the pool is exhausted no insult is repeated. New rates per eligible attempt: Livvy 1.7%, Mamdani 2.5%, poop 2%, Justin 1.4%. Park Chaos remains 10%. Justin steals the ball and runs for a touchdown without changing points or attempts; the following shot is a Justin Kick worth +200 bonus points if made, consumed on either result. Voice chant depends on browser speech support and sound settings. Justin is an illustrated character.

## V4.10 — event frequency and uniqueness
Per attempt: poop 7%, Livvy 5.5%, Justin 5%, Baby Kick 3%, Mamdani 2.9%, Cowboy 2.5%, Terror Kick 2%, Joseph Gordon-Levitt 1%. Park Chaos is separately checked at 10% when eligible. Tax the Champion is 0.5% per eligible Golden Ice. Park Chaos, poop, Cowboy and Baby Kick can repeat. The other six are limited to one occurrence across all kickers in a local game or online room. A draw that lands on an already-used or otherwise ineligible event becomes a normal attempt (no redistribution). Online room draws and tax decisions are atomic on the server. Use the matching V4.10 client/server together; previous rooms do not carry over.


Update: Livvy Dunne reference photo refreshed in v4.10.1.


Update: Grant, Greg, and Jimmy spectator portraits refreshed in v4.10.2.


V5.0: select iPhone or Desktop on startup. On iPhone, open the hosted HTTPS URL in Safari and use Share > Add to Home Screen. Landscape or portrait supported.

## V5.1
Names required before play. Hosted solo and online races write server scores; standalone/local multiplayer write browser scores. New one-time room events: Carrie 1.5%, Rat 2%, Pride 2.2%. Perfect +100, three consecutive makes +150, Pride first make +100. Fictional Nikita boost +12% for one kick at 11+ virtual drink units, miss incurs permanent −10%. Kick analysis is arcade arc extrapolation, not measured physics. Existing leaderboard JSON retained.


## V5.2 additions
- 5-goal or 10-goal mode
- Justin face + Justin stays on field
- Rat King at 1%
- Piss Kick and Paddy Pop events
- Golden Ice visual tweaks
