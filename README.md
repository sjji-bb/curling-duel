# Curling Duel

A complete single-file HTML5 curling game: you vs a tactical AI over 4 ends, 4 stones per end.

## Play
Open `index.html` in any desktop browser. No build step, no dependencies, works offline.

## Features
- Real curling rules: hog line, back line, house scoring, hammer passes to the scoring side
- Physics: sliding friction, elastic stone collisions, rotational curl that grows as the stone slows
- Slingshot aiming with a trajectory preview that uses the exact same physics simulation as the real throw
- Left / straight / right curl selection, sweeping to carry the stone farther and straighter
- Tactical AI: simulates 20+ candidate shots (draws, guards, takeouts with both curls) and picks by position evaluation that weighs score, stones remaining and end situation; announces its intent
- Coach hints that suggest guard / draw / takeout based on the current position
- Broadcast-style presentation: arena spotlights, glass scoreboard, shot-stone marker, end-by-end settlement, final match statistics
- Fully synthesized WebAudio sound: throw whoosh, sliding rumble, granite collisions, sweeping, scoring chimes

Built with an AI coding agent for the make.fun curling game bounty.
