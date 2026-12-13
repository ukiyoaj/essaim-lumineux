# Essaim lumineux

Thousands of streaks of light that follow your cursor across a night sky, with a clock at the bottom of the screen. Move the mouse and the swarm chases it in a wave; stop and it settles into a spinning disc.

[Live demo](https://ukiyoaj.github.io/essaim-lumineux/)

![Essaim lumineux](apercu.png)

## What you can do

- Move the mouse (or your finger on a phone) to lead the swarm
- Click to scatter it, double-click for full screen
- Open the "Couleurs" panel to pick one of 6 themes or set your own 4 colors, change the number of streaks and the size of the disc, and hide the clock. Settings are saved in the browser.

![The color panel](apercu2.png)

The interface is in French. All the text is in `index.html` and `js/essaim.js`.

## Use it

There is nothing to install. Clone the repo and open `index.html` in a browser.

To change the defaults, edit the top of `js/essaim.js`: `AMBIANCES` for the color themes, `POIDS` for how much of each color is used, and `DEFAUT` for the number of streaks and the clock.

## How it works

Each streak is a damped spring pulled toward a point around the cursor. Every streak has its own stiffness, so the slow ones lag behind and draw the wave. When the mouse stops, the target points spread over a rotating disc.

Each frame, every streak becomes two triangles (a transparent tail and a bright tip), and everything is drawn in one WebGL call with additive blending, which gives the glow. No library is used.

Works in recent Chrome, Edge, Firefox and Safari, on desktop and mobile.

## License

[MIT](LICENSE), Amine Jebali ([ukiyoaj.github.io](https://ukiyoaj.github.io))
