# Neon Grid Tunnel

A retro neon tunnel that you steer with your mouse and speed up with a click.

## Description

Neon Grid Tunnel is a small animation that runs in the browser. It looks like flying down a glowing grid road toward a striped sun, in the style of 80s synthwave posters. Grid lines rush toward you from the middle of the screen, stars twinkle in the dark sky, and thin beams of light sweep slowly around the sun.

You can play with it:

- Move your mouse (or drag your finger) to steer. The whole view leans toward where you point.
- Click to boost. The grid speeds up, the sun pulses, and the screen gives a quick white flash. Then it slows back down by itself.
- Pick a colour theme from the small round buttons. There are four: Miami (pink and cyan), Dusk (blue and purple), Cyber (green and pink) and Ember (orange and red).

On top of everything there are faint scan lines and a dark edge around the screen to give it an old monitor feel.

It is made with plain HTML, CSS and JavaScript. No libraries and no build step.

### Screenshots

![Neon Grid Tunnel screenshot](screenshot.png)

(Add your own screenshot and name it `screenshot.png`.)

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Safari or Edge)
- Nothing else to install

### Installing

- Download or clone this repo
- Keep `index.html`, `Neon.js` and `Neon.css` in the same folder. The file names are case sensitive on some systems, so keep the capital N.

```
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### Executing program

- Open `index.html` in your browser
- Move the mouse to steer
- Click to boost
- Click a coloured circle to change the theme

To run it with a local server instead:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Help

**It runs slowly.**
This project draws a lot of lines with glow. Try making the browser window smaller, or lower the numbers `numH` and `numV` in the `drawGrid` function in `Neon.js`. They set how many grid lines are drawn.

**I want it faster or slower.**
Change `baseSpeed` near the top of the animation part of `Neon.js`. The boost on click is the `0.9` inside `drawGrid`.

**I want my own colours.**
Look at the `palettes` list in `Neon.js`. Copy one block, give it a new name and change the colours. A new round button is added for it automatically.

**The file names don't work on my server.**
The files are called `Neon.css` and `Neon.js` with a capital N. Make sure the names in `index.html` match exactly.

## AI Usage

I wrote this project myself. I used AI to help write this README. [Add any code parts here only if AI really helped with them, or delete this sentence.]

Everything else, including the idea, the design and the settings, is my own work. Estimated AI share of the project code: [your honest number]%.

## License

This project is licensed under the MIT License - see the LICENSE.md file for details
