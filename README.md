# Willow Circus — 3D horror

First-person horror in an abandoned circus fairground (Three.js + React + Vite).

- `src/game/circusMap.ts` — the fairground map, built from stamps (big top, backstage, freak show, mirror maze, fun house, menagerie, midway).
- `src/game/circus.ts` — all circus scenery (round big top, bleachers, ring, rigging, carousel, wagons, booths, arch…).

    npm i
    npm run dev      # development
    npm run build    # single-file game: dist/index.html

## Barney & menu scene

- `src/game/bearModel.ts` — the animatronic: lumpy fur volumes, tapered limbs, elbows/knees/ankles, jointed fingers with claws, torn chest with endoskeleton + glowing core, mechanical right eye, wind-up key, cables, torn ear, straw hat. Static parts are merged per bone for cheap drawing.
- `src/game/bearAnim.ts` — one animator for patrol / chase / caught / menu: damped channels, walk cycle with knee bend, predator lunge, twitches, blinking, menu gestures (wave, talk, dance, look, scare).
- `src/game/menuWorld.ts` — main-menu fairground: wet paving + reflective puddles, iron gate with dying sign, big top, ferris wheel, carousel, flickering lamp with light cone, dead trees, mist, dust, red balloon. Click on the right side of the menu to make Barney lunge.
