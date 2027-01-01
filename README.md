# Don't Fucking Say It

An adults-only comedy game about not pointing out the obvious. Swearing and bad taste throughout.

Twelve scenes, nine endings each. Be polite while everything around you begs you not to be.

## Play

Play online at https://rosc0.github.io/dont-say-it/ or open `index.html` in a browser. There is no build step and nothing to install.

## How it works

Every question has four answers:

- **One good answer:** costs only the time you took, and lowers Suspicion by 5.
- **Two dodgy answers:** lower the Urge by 12 and raise Suspicion by 34.
- **One bad answer:** ends the scene straight away.

There are two bars, and either one can end the scene at 100:

- **The Urge** climbs while you dither, by up to 20 a question. At 100 you blurt it out.
- **Suspicion** is how close they are to losing their temper.

Running out of time counts as silence, which raises both. Each question is about 7% quicker than the last. When time is nearly out, a red flash hops between random answers to put you off.

## Editing scenes

Everything is in `index.html`. Scenes live in the `scenes` array, and the helpers `D`, `L`, `S` and `B` make good, good-but-a-lie, dodgy and bad options. Each beat needs one bad option, two dodgy ones (the second half of `D` counts as one) and at least one good one. A beat can be a function of the flags set by earlier lies. The drawings are inline SVG in the `art` object.

Found endings are saved in the browser's local storage.
