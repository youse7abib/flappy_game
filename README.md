# Flappy Bird

A Flappy Bird clone on canvas: tap to flap, pass the pipes, don't hit anything.

## How it works

`main.js` runs the game loop: gravity pulls the bird down, each input applies an upward impulse, pipes scroll in from the right with a gap, and a collision with a pipe or the ground ends the run. Score increments per pipe passed. The bird sprite is drawn from `birdFav.png`.

## Stack

HTML5 canvas and vanilla JavaScript.

## Run it

Open `index.html` and click or press space.

## Files

- `index.html` - canvas and page shell
- `main.js` - physics, pipes, collision, score
- `style.css` - page styling
- `birdFav.png` - sprite
