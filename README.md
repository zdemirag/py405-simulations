# PY 405 student simulations

A static site: one index page and 16 student-built simulations, listed by lecture and Griffiths section.

## Look at it

Open `index.html` in a browser. Everything works offline from this folder.

## What is in the folder

- `index.html`: the list page.
- `view/`: one page per simulation, with a title bar, credit, and a link back to the list.
- `sims/`: the students' files, as submitted. The only change is in `b-h-m-linear-media.html`, which now loads its two libraries from `vendor/` instead of the internet.
- `vendor/`: three.js (MIT License) and MathJax (Apache License 2.0), used by that one simulation.
- `assets/`: the Boston University logo.

## Before it goes public

- The index page carries a "Preview copy" notice, and student names are shown pending each student's permission. Both are set in the build script and removed in the release build.
- Three simulation files also show the student's name inside the simulation itself: `dielectric-spheres-lesson.html` (Whittington), `gauge-freedom.html` (Coombs), and `bound-currents-block.html` (DiNovi-McDonald). If any of them asks to be listed without a name, that line has to come out of the file too.

## Publish on GitHub Pages

1. Create a public repository and upload the contents of this folder to it.
2. In the repository, go to Settings, then Pages, and choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.
