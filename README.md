# Cube Quest

A small desktop-first Rubik’s Cube learning game. It runs as a static web app with no build step.

## Run locally

Open `index.html` in a modern desktop browser. If your browser blocks local JavaScript modules from `file://`, serve this folder over HTTP, for example:

```sh
npx serve .
```

The interface uses Google Fonts when online and falls back to system sans-serif fonts when offline.

## Controls

- Drag the cube to orbit the view.
- Press `U D L R F B` to turn a face; hold `Shift` to reverse the turn.
- In Practice, choose **New scramble** and solve the cube to time a solve.
- Use **Undo move** to reverse the latest practice move.

Lesson completion, best time, and recent solves are stored in browser local storage.

