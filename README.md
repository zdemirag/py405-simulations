# PY 405 student simulations

A static site: one index page and 25 student-built simulations, listed by lecture and Griffiths section.

## Look at it

Open `index.html` in a browser. Everything works offline from this folder.

## What is in the folder

- `index.html`: the list page, with a credits list at the bottom (student and tool).
- `view/`: one page per simulation, with a title bar, the student's name, and a link back to the list.
- `sims/`: the students' files. Seven differ from what was submitted:
  - `b-h-m-linear-media.html` and `e-and-v-shells.html` load their libraries from `vendor/` instead of the internet.
  - `dielectric-spheres-lesson.html`, `gauge-freedom.html`, `bound-currents-block.html`, and `capacitor-two-experiments.html` no longer show the student's name. Nothing else in them changed.
  - Three one-line corrections from the December 12 audit: in `jumping-ring.html` the narration at t = 0 now says the coil current is growing, and the ring mass is shown in grams; in `b-h-m-linear-media.html` the finite-slab note gives N ≈ 0.74 to match the model.
- `vendor/`: three.js (MIT License), MathJax (Apache License 2.0), and KaTeX (MIT License), each used by one simulation.
- `assets/`: the Boston University logo.

## Publish on GitHub Pages

1. Create a public repository and upload the contents of this folder to it.
2. In the repository, go to Settings, then Pages, and choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.
