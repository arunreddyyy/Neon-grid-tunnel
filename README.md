Neon Grid Tunnel 

A retro neon tunnel that you steer with your mouse and speed up with a click.

Description

Neon Grid Tunnel is a small animation that runs in the browser. It looks like flying down a glowing grid road toward a striped sun, in the style od 80s synthwave posters. Grid lines rush toward you from the middle of the screen, stars twinkle in the dark sky, and thin beams of light sweep slowly around the sun.

You can play with it:

Move your mouse to steer.The whole view leans toward where you point.

Click to boost. THe grid speeds up, the sun pulses, and the screen gives a quick white flash. Then it slows back down by itself.

Pick a colour theme from the small round buttons.There are four:
Miami,Dusk,Cyber,and Ember

on top of everything there are faint scan lines and a dark edge around the screen to give it an old moniter feel.

It is made with HTML, CSS and Javascript.

Getting Started

Dependencies
A modern browser(chorme, safari..)

installing 

Download or clone this repo

   https://arunreddyyy.github.io/Neon-grid-tunnel/

   keep index.html, neon,js and neon.css in the same folder.

   Executing program

   open index.html in your browser
   Move the mouse to steer
   click to boost
   click a coloured circle to change the theme

   screenshots
   
<img width="1366" height="768" alt="Screenshot (163)" src="https://github.com/user-attachments/assets/46960c4f-bbac-445d-b581-b8c2940c3fb4" />
<img width="1366" height="768" alt="Screenshot (164)" src="https://github.com/user-attachments/assets/dc913687-1cd2-4983-9187-9ae55c67b0f7" />


Help

Iit runs slowly. This project draws a lot os lines with glow. Try making the browser window smaller, or lower the numbers numH and numV in the drawGrid function in neon.js. THey set hoe many grid lines are drawn.

I want it faster or slower. Change baseSpeed near the top of the animation part od neon.js. The boost on click is the 0.9 inside drawGrid.

I want my own colours, Look at the palettes list in neon.js. Copy one block, give it a new name and change the colors. A new round button is added for it automatically.

The file names don't work on my sever. The files are called Neon.css and Neon.js with the N. make sure the names in index.html match exactly.

AI Usage 

I wrote this project myself. I used AI for drawSun, drawScanBeams and drawgrid.

Estimated AI share of the project code id 15 %