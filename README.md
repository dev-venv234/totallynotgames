# Totally Not Games

Black-and-white hub for three browser games. Hosted on GitHub Pages, no build step.

## Layout

```
index.html           the hub (this is the landing page)
404.html             off-the-map page
gravity-line/        put the Gravity Line game here as index.html
fall-line/           put the Fall Line game here as index.html
holeshot/            put the Holeshot game here as index.html
op-helma/            put Op Helma here as index.html
voxel-24/            Voxel 24 (included)
voxel-24-maps/       Voxel 24 with six maps (included)
rarity-dive/         Rarity Dive (included)
full-time/           Full Time, 7v7 soccer with online rooms (included)
```

## Adding or updating a game

Each game is one self-contained HTML file. Save it as `index.html` inside its folder
(for example `gravity-line/index.html`), commit, and push. The card on the hub flips from
"Loading soon" to "Playable" by itself once the file exists.

If a game ever needs extra files (images, sounds), put them in the same folder.
