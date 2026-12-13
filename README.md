# Breakout Game

A browser-based clone of the classic Atari Breakout, built with the HTML5 Canvas API and plain JavaScript. Move the paddle with the arrow keys, keep the ball in play, and clear the 9x5 grid of bricks to rack up points.

## Overview

Everything you see is drawn frame by frame on a single `<canvas>` element — the paddle, the ball, the bricks, and the score are all just shapes redrawn on every animation tick. There's no game framework involved, just `requestAnimationFrame` and some coordinate math.

## Why I Built It

This project was about getting comfortable with the Canvas API and the game-loop pattern: tracking mutable state for a handful of objects, redrawing the whole scene every frame, and detecting collisions between simple shapes (a circle and several rectangles) using axis-aligned bounding box checks. It's a small enough scope that the loop, the drawing calls, and the collision logic all stay easy to reason about at once.

## Features

- Paddle movement with the left/right arrow keys, clamped to the canvas edges
- A ball that bounces off the walls and the paddle
- A 9-column by 5-row brick grid that breaks brick-by-brick on contact
- Score tracking, incremented per brick destroyed
- A slide-out "How To Play" rules panel toggled by a button
- Clearing every brick briefly hides the ball and paddle, then resets the board and score after a short delay

## JavaScript Concepts

- **Canvas 2D API**: `ctx.arc`, `ctx.rect`, `ctx.fill`, and `clearRect` for drawing and erasing shapes each frame
- **Animation loop**: `requestAnimationFrame` driving a continuous `update()` -> `draw()` cycle
- **Collision detection**: AABB-style overlap checks between the ball and the paddle/bricks, comparing edges rather than centers
- **Object/array state modeling**: paddle and ball as plain objects, bricks as a 2D array of objects with a `visible` flag toggled on hit
- **Keyboard events**: `keydown`/`keyup` listeners setting a velocity (`dx`) rather than moving the paddle directly, so movement stays smooth while a key is held
- **`setTimeout`**: used to pause briefly before resetting the board once all bricks are cleared

## How It Works

`update()` runs on every animation frame: it moves the paddle by its current `dx`, moves the ball by its `dx`/`dy`, checks the ball against the canvas walls, the paddle, and every visible brick, then calls `draw()` to clear and redraw the scene. Paddle movement is edge-clamped so it can't leave the canvas. Ball-vs-paddle and ball-vs-brick collisions both reverse the ball's vertical direction when the ball's edge overlaps the target's bounding box. Missing the ball entirely (letting it pass the bottom edge) resets the score and redraws every brick, and play continues immediately — there's no lives system or game-over screen by design.

## How to Run

Open `index.html` directly in a browser, or serve the folder with any static file server. No build step or dependencies are required.

## Technologies

- HTML5 Canvas
- Vanilla JavaScript (ES6)
- CSS for the page chrome and the sliding rules panel

## What I Learned

Getting the paddle collision right was the trickiest part: checking whether the ball is *entirely* inside the paddle's x-range (rather than just overlapping it) means a ball hitting near either edge of the paddle slips through without bouncing. Switching to a proper overlap check (`ball.x + size > paddle.x && ball.x - size < paddle.x + paddle.w`) fixed that. It was a good reminder that "the ball is on the paddle" and "the ball's edge overlaps the paddle" are different conditions, and only the second one is what you actually want for collision response.

## Future Improvements

- Add a lives counter and a real game-over screen instead of resetting indefinitely on a miss
- Support touch controls so the paddle can be played on mobile
- Increase difficulty over time (faster ball, narrower paddle) as more bricks are cleared
