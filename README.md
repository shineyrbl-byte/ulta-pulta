# Ulta Pulta

A house where gravity is only an opinion. Tilt it, find the key, get to the door.

**Play it: https://shineyrbl-byte.github.io/ulta-pulta/**

![Ulta Pulta](screenshot.png)

## How to play

Tilt the house with the arrow keys, by swiping, or with the arrow buttons. You and the trunks slide until something stops you. Get the key, then slide into the door. Do not touch the chillies. Fifteen houses, with undo and hints.

## How it works

The computer makes random houses and solves each one by trying every tilt in order. It keeps a house only if the shortest way out is long enough. The hint is the first tilt of the shortest way out from where you are now.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
