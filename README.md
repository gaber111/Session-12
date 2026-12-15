# Session 12 — CSS transform, transition and animation

Session 12: practise CSS transforms, transitions and keyframe animations on the supplied reference image (t.png).

## What the page does

A demo page that takes the reference image and animates it: 2D transforms (translate, scale, rotate, skew), smooth transitions on hover, and a keyframe animation loop. Each example is labelled so the effect can be compared side by side.

## Screenshot

![Session 12 page](screenshot.jpg)

## Tech used

HTML5, CSS3 (transform, transition, @keyframes).

## How to open it

Open `index.html` in any modern browser. Nothing to install and no build step.
The Bootstrap stylesheets and scripts are kept inside the repository, so the page also works offline.
Some sessions need an HTTP server instead of a double click (the Bootstrap JavaScript is an ES module, which browsers block on `file://`); in that case run `python3 -m http.server` in the folder and open `http://localhost:8000`.

## File structure

```
index.html — page markup with the labelled examples
css/style.css — transforms, transitions and keyframes
img/ — reference image
NOTES.pdf — written notes for the session
OUTPUT.pdf — rendered output
```

## Notes

Written as part of the Creativa Front-End course, Bootstrap track.
