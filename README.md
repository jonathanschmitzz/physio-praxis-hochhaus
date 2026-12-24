# Physio Praxis Hochhaus

A website for a physiotherapy practice, with a logo that comes alive.

![The logo intro, playing in a loop](images/intro.webp)

Practice for physiotherapy and osteopathy in Cologne. The website is finished and goes live with the new photos.

## Intro

Two bubbles become the logo. The figures inside wave and pull the page up.

### Eleven versions

![Five of the eleven versions](images/process.png)

The idea was there from the start, the movement wasn't. For ten versions it moved, but it didn't feel alive.

- Version 9 filled the screen with bubbles. Too loud, so I went back to two
- Version 10 was calm, but still stiff
- Version 11 was built again from scratch

### What made the difference

![Flight path of both circles](images/flight-path.png)

One circle = 1/30 s. Close together = slow, far apart = fast.

- One continuous curve instead of single pieces
- Path and speed are set separately
- Motion blur, like a camera shutter
- Green follows grey 0.27 s later, on its own path
- 4.7 seconds, drawn live in the browser

## 3D map

![Map turning and zooming to the entrance](images/map.gif)

The practice is in one of many similar tower blocks. The map shows which one, and where the entrance is.

- Drag to rotate, one click zooms to the stairs

### How it is built

![Map in layers](images/map-layers.png)

- 49 buildings with real roof shapes, from the state's 3D survey data
- About 780 trees in their real positions
- Entrance and stairs measured by hand from aerial and street photos
- 122 KB, no 3D library

## Background

![15 seconds of bubbles in one image](images/bubbles.png)

The bubbles from the intro carry on behind the whole page, only quieter. The image shows 15 seconds at once.

- They fade behind text (grey boxes) and move away from the cursor (dotted line)
- Off when the visitor has reduced motion turned on

## Design system

![Design system: colour, type, space, shape, components, motion](images/design-system.png)

---

Built with Claude. HTML, CSS, JavaScript, no website builder.

Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, Geobasis NRW
