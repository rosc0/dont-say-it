# Don't Fucking Say It

An adults-only comedy game about not pointing out the obvious. Swearing and bad taste throughout.

Twelve scenes, eight endings each. Be polite while everything around you begs you not to be.

## Play

Play online at https://rosc0.github.io/dont-say-it/ or open `index.html` in a browser. There is no build step and nothing to install.

## How it works

- **Dodge:** safe, but raises the Urge by 17.
- **Lie:** raises the Urge by 9. Some lies change a later part of the scene.
- **Slip:** lowers the Urge by 14. The third slip ends the scene.
- **Blurt:** ends the scene straight away.
- **Timer:** each question is about 7% quicker than the one before it.
- **Silence:** when the timer runs out, the Urge goes up by 24.

At 100 the Urge wins. From 35, one polite option can turn rude while you read it.

## Editing scenes

Everything is in `index.html`. Scenes live in the `scenes` array, and the helpers `D`, `L`, `S` and `B` make dodge, lie, slip and blurt options. A beat can be a function of the flags set by earlier lies. The drawings are inline SVG in the `art` object.

Found endings are saved in the browser's local storage.
