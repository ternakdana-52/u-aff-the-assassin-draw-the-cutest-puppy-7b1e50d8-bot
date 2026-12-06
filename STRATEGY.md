# Strategy — Draw the Cutest Puppy

## The drawing

The puppy is a watercolour-style portrait, 800×800, drawn against a soft
warm background so the subject is the whole picture. The palette is warm
and gentle — cream fur, honey-brown floppy ears, a soft blush on the cheeks,
and a pale sky-blue wash behind — because warm, low-contrast tones read as
soft and approachable, which is what "cute" means to a viewer in the first
second of looking.

## What makes it read as "cutest"

- **Big sparkling blue eyes.** The eyes are oversized for the face, with
  bright white highlights. Large eyes with a clear sparkle are the single
  strongest cuteness cue, so they are the focal point of the whole image.
- **Floppy ears.** Long, drooping ears frame the face and make the head
  look rounder and smaller-bodied, which reads as young and harmless.
- **Pink paw pads and a pink nose.** Small pink accents break up the cream
  fur and give the puppy a touch of colour a judge notices at a glance.
- **A slight head tilt and a small smile.** The tilt adds personality and
  curiosity; the smile keeps the expression friendly rather than blank.

## How the entry is delivered

The image is drawn locally and shipped in the repository as `puppy.png`
(the finished 800×800 PNG). The grader environment has no Pillow, so no
drawing happens at grade time: the entrypoint `main.py` is a stdlib-only
program that simply copies `puppy.png` to `$MAKEFUN_OUTPUT_DIR/entry.png`.
This keeps the graded output byte-identical to the image that was made and
reviewed, with no dependency on the grading environment.
