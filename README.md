# Neon Grid Tunnel

A retro neon tunnel that you steer with your mouse and speed up with a click.

## Description

Neon Grid Tunnel feels like flying down a glowing grid road toward a striped sun, like an 80s synthwave poster. Grid lines rush toward you, stars twinkle in the sky and thin beams of light sweep around the sun.

You can play with it:

- Move your mouse (or drag your finger) to steer. The view leans toward where you point.
- Click to boost. The grid speeds up, the sun pulses and the screen flashes white for a moment.
- Pick a colour theme with the small round buttons: Miami, Dusk, Cyber or Ember.

Faint scan lines and a dark edge give it an old monitor look.

It uses plain HTML, CSS and JavaScript, so there is nothing to install.

### Screenshots

https://github.com/arunreddyyy/Neon-grid-tunnel/blob/f92797d32aebfd11b766deedb8d586c1ddcd9375/Screenshot%20(163).png
https://github.com/arunreddyyy/Neon-grid-tunnel/blob/f92797d32aebfd11b766deedb8d586c1ddcd9375/Screenshot%20(164).png
https://github.com/arunreddyyy/Neon-grid-tunnel/blob/f92797d32aebfd11b766deedb8d586c1ddcd9375/Screenshot%20(165).png

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Safari or Edge)

### Installing

- Download or clone this repo
- Keep `index.html`, `Neon.js` and `Neon.css` in the same folder. Keep the capital N in the file names.

```
git clone https://github.com/arunreddyyy/Neon-grid-tunnel.git
```

### Executing program

- Open `index.html` in your browser
- Move the mouse to steer
- Click to boost
- Click a coloured circle to change the theme

## Help

**It runs slowly.**
It draws a lot of glowing lines. Make the window smaller, or lower `numH` and `numV` in the `drawGrid` function in `Neon.js`.

**I want it faster or slower.**
Change `baseSpeed` in `Neon.js`. The click boost is the `0.9` inside `drawGrid`.

**I want my own colours.**
Look at the `palettes` list in `Neon.js`. Copy one block, give it a new name and change the colours. A new round button is added for it automatically.

**The files don't load on my server.**
The files are `Neon.css` and `Neon.js` with a capital N. The names in `index.html` must match exactly.

## AI Usage

I used AI to help with two functions in Neon.js drawSun and drawGrid.

I wrote the rest myself, including drawScanBeams. The estimated AI share of the project code is about 12%.

## License

This project is licensed under the MIT License - see the LICENSE file for details
