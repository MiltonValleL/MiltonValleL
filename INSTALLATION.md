# Electric Blue Edition — Installation and validation

## Install

Copy README.md and the entire assets/ directory to the root of your profile repository (MiltonValleL/MiltonValleL). Keep the relative paths unchanged. Try the files on a separate branch before merging into main. Existing unrelated assets do not need to be deleted.

## Design

- Palette: #080E1C, #10244A, #2563FF, #00F0FF, #F0F6FF; secondary text #70B7FF.
- Three locally animated SVGs (SMIL, no JavaScript); each has a static alternative selected by picture/source when reduced motion is requested.
- 18 monochromatic technology badges and 3 contact badges; text-only by design.
- GitHub Stats Extended and Streak Stats remain remote and dynamic.

## Validation

- 27 SVG files parsed as valid XML; 27 relative image paths resolve.
- 10 H2 sections and 10 spacing breaks preserved; non-image content matches previous Modern AI Engineer README.
- Chromium: all 24 default images loaded as img elements; frame comparisons confirmed motion in banner, typing and footer. With picture/source and reduced motion, all three became stationary. Tests embedded the exact SVG bytes as data URLs because file navigation was restricted in the test environment.
- Markdown parsed locally with all 10 H2 sections and 26 default images (24 local + 2 remote).
- Remote statistics response and GitHub's production Markdown sanitizer/proxy were not tested. GitHub documents limitations on SVG animation, so browser success is not a guarantee of motion in the profile. If motion is unavailable, static versions can be used directly or converted to GIF in a later revision. If reduced-motion source selection is stripped, use the -static.svg image directly.

No external scripts, API keys or tokens are required. No repository has been changed remotely.
