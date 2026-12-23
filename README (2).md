# 🏎️ Lamborghini Portal Drive

[HTML5](https://img.shields.io/badge/HTML5-single%20file-orange)
[CSS3](https://img.shields.io/badge/CSS3-animations-blue)
[JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)
[GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen)

A yellow Lamborghini and two red spiral portals.

Start the engine, turn on the lights, open the portals, then click the car to build speed. Push it far enough and something happens. That part is yours to figure out. 🥚

---

## 🎮 How to play

| Step | Action | What happens |
| --- | --- | --- |
| 1 | **ENGINE** | Wheels start spinning counterclockwise |
| 2 | **HEADLIGHTS** | Headlight and taillight glow |
| 3 | **PORTALS** | Both red portals open |
| 4 | **Click the car** | Speed climbs with every click |
| 5 | **Keep clicking** | ??? |
| 6 | **RESET** | Back to the start, speed 0 |

All three systems have to be on before anything interesting can happen. The status message tells you what is missing.

---

## 🌀 The portal trick

The car does not drive in front of the portal or behind it. It drives **through the middle**, using three layers:

```
   front rings of portal   <- over the car, center masked open
   the car                 <- through the middle
   back of portal tunnel   <- behind the car
```

As it enters, a radial feather mask dissolves the car into the exact center of the portal. Coming out the other side, it materializes back out of the center. No rectangle, no straight cut line.

---

## ✨ Details

- Wheels are a separate layer behind the body, spinning around their true centers inside clean arch cutouts
- Scene fades in only after every image has loaded, so you never see the car without wheels
- Portals are anchored to the car's center, so they stay aligned on any screen size
- Headlight glow sits on the lamp itself, no beam shooting across the scene
- Two portal designs kept in the repo, swap by changing one filename

---

## 📁 Repository structure

```
index.html               the whole game, HTML + CSS + JavaScript
pixel-car-no-rims.png    starting car body, empty wheel arches
pixel-car-tristan.png    returning car body, driver in the window
rim.png                  black Scorpion wheel
r-portal.png             red spiral portal, currently in use
portal.png               blue grid portal, kept for swapping
```

---

## 🛠️ Built with

Plain HTML, CSS, and vanilla JavaScript in a single `index.html`. No frameworks, no build step. Hosted on GitHub Pages.

---

*Part of the interactive projects on [tchidley.github.io](https://tchidley.github.io)*
