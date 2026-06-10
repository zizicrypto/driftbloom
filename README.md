# Drift Bloom

Drift into stillness. Guide a glowing seed through the wind, catch the lights, and bloom.

A single-file HTML5 prototype. No dependencies, no build step.

## Play

Open `index.html` in any modern browser, desktop or mobile.

- Touch and hold (or click and hold) to steer the seed toward your finger.
- Wind currents constantly push the seed. Work with them, not against them.
- Catch light particles to bloom flowers and score points.
- Chain catches within 2.5 seconds for up to a x5 multiplier.
- Golden lights are rare (6%). They are worth 3x and bloom golden flowers.
- Each run lasts 75 seconds. Every flower is added to your persistent garden (localStorage).

## Prototype scope

This build validates the core loop: one-finger drift control, procedural wind flow field, light collection, reactive pentatonic audio (every catch plays the next note of a scale, so each run generates its own melody), combo chains, rare mutations, and a persistent garden counter.

Not in this prototype yet: visual garden island, biomes, daily wind pattern, leaderboard, monetization hooks.
