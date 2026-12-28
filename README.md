# Atmospheric Systems

A real-time 3D mountain valley for trying 116 atmospheric techniques one at a time, each with its own on/off switch. It runs in the browser on WebGL2, from a single file with no build step.

Play it: https://dstewart3919.github.io/atmospheric-systems/

## What's in it

- **Sky:** Rayleigh, Mie and ozone scattering, multiple scattering, aerial perspective, Earth's shadow, green flash, the view from orbit
- **Fog:** linear, exponential, height, fog cards, a volumetric grid, ground mist, sea of cloud, sea smoke, smog
- **Light in the air:** light shafts, sunbeams through clouds, mountain shadows, lamp glow, a lighthouse beam
- **Clouds and weather:** volumetric clouds, cirrus, contrails, rain, snow, hail, lightning, tornado, dust storm, mirage
- **Bows and rings:** rainbows, fogbow, glory, halo, sun dogs, corona
- **Night and other worlds:** stars, Milky Way, moon, aurora, airglow, meteors, Mars, Titan
- **Camera and eye:** glare, lens flare, eye adaptation, dithering
- **Unreal systems:** two suns, Beer shadow maps, local fog volumes, light functions in fog, underwater, painted clouds, ground to orbit, sun by place and date
- **Rare skies:** solar eclipse, blood moon, moonbow, comet, lenticular, mammatus, thunderhead, waterspout, red sprites, wildfire sky

The Properties panel has sky, fog, cloud and light settings, most named as in Unreal Engine.

## Controls

| Action | Touch | Mouse and keyboard |
| --- | --- | --- |
| Look | Drag | Drag |
| Fly | Stick and up/down buttons, or pinch | WASD, E up, Q down, Shift for speed, wheel |
| Change technique | Arrows, or See all | Left and right arrow keys |
| Turn it on or off | Switch on the card | T |

Tap to strike lightning, push fog or paint clouds in the scenes that have them. Add a technique's id to the address to open it directly, for example `#eclipse` or `#anvil`.

## Running it

Open `index.html` in a browser with WebGL2. If it runs slowly, choose Low under Settings, Quality.
