# Junk Drawer

A Pocket Lint Games web game about tidying up a junk drawer: sort the batteries, toss the soy sauce, and decide what's worth keeping before the drawer won't close.

## Run it

It's one self-contained file, with no build step. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## How it plays

- Drag each item from the drawer into the right compartment of the organizer tray. Tap an item, then a compartment, also works (touch and keyboard).
- Compartments: Batteries, Writing, Cords & chargers, Hardware, Loose change, Office bits.
- **Toss it** takes real junk. Tossing something useful bounces back.
- **Just in case** takes anything, but only 3 things.
- Right spots in a row build a combo (up to ×5). A wrong spot sends the item back and resets the combo.
- **Mystery items** (key, remote, tiny screw) are secretly useful or junk. You find out on the results screen whether keeping or tossing was right.
- **Hint** shows where an item goes and resets your combo.

### Modes

- **Daily:** a drawer seeded by the date, so everyone gets the same drawer. Tracks streak and best score in `localStorage`.
- **Endless (run mode):** your score carries over from drawer to drawer.
  - Each drawer adds 2 more items (more mysteries too), and par drops by 0.75 s per item each round (min 4 s).
  - Clear a drawer with at least 75% first-try, under par, without overflowing. Fail and you lose a heart (start with 3) and retry that drawer; lose the last heart and the run ends.
  - After each cleared drawer, pick 1 of 3 cards: two **perks** (last the run: +1 Just in case slot, higher combo cap, +1 heart, +1 s par per item, slower junk drops) or one **curse** (next drawer only, score ×1.5: No hints, Lights out, Avalanche).
  - From drawer 3, new junk falls in while you sort, faster each round. If the unsorted pile grows to 8 more than the drawer started with, it overflows.
  - Rooms rotate each drawer: Desk (the original drawer), Kitchen, Garage, Bathroom, then back to Desk. Each room has its own 6 compartments, junk and mystery item. A retry stays in the same room. Failed drawers bank no points. Daily is always the Desk.
  - Best run (drawers cleared and total points) is saved in `localStorage`. Quitting mid-run abandons it.

### Scoring

- Sorting: 100 × current combo per item; 25 for "Just in case".
- Loose change: its cents value.
- Mystery: kept & useful +250, tossed & useful −100, tossed & junk +50.
- Time bonus: 5 pts per second under par (8 s per item in Daily; tighter each Endless drawer).

## Art

`rooms-art.html` is a preview sheet of every Kitchen, Garage and Bathroom item. The game reads the same item data, copied into `index.html`.

## Design mockup

https://claude.ai/artifact/CCFnuuCq1fB6tDr49mzzGR

## Studio branding: Pocket Lint Games

Same rules as Crossings: a "pocket lint PRESENTS" splash once per browser session (the puff dots the i), a "Made by" card in How to play (big puff, normal i), a "pocket lint games" credit on copied results, and a tab icon. Branding stays off the gameplay screens.
