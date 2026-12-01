# 3D Solar System

An interactive 3D solar system built with [Three.js](https://threejs.org/). Planets, moons, and an asteroid belt orbit the Sun automatically, with no Play button needed.

*Demo:** 
<img width="1297" height="560" alt="image" src="https://github.com/user-attachments/assets/c1fe964a-40a8-48cd-a261-686efcf52c4c" />


## Features

- The Sun, 8 planets, and the dwarf planet Ceres
- 13 moons, including the Moon, Io, Europa, Ganymede, Callisto, Titan, and Triton (which orbits retrograde)
- Saturn's rings
- An asteroid belt of 1,500 particles
- Click any planet or moon to fly to it and follow it
- Pause button and speed slider (0.1x to 20x)
- Quick-jump buttons for the Sun and each planet
- Hover tooltips and always-readable labels

## Controls

| Action | Control |
|---|---|
| Zoom | Scroll |
| Rotate | Left-drag |
| Pan | Right-drag |
| Fly to and follow a body | Click it |
| Show a body's name | Hover |
| Return to the default view | Reset view button |

## Run locally

```bash
python solar_system.py
```

This writes `solar_system.html` and opens it in your browser. In Google Colab or Jupyter, paste the script into a cell and run it to display the solar system inline.

You can also open `solar_system.html` directly in any modern browser.

## Requirements

- Python 3 (standard library only)
- A browser with WebGL support
- An internet connection (Three.js is loaded from a CDN)

## Notes

Distances, sizes, and moon orbits are scaled for visibility and are not to true scale. Planet orbital periods use real values.

## License

MIT
