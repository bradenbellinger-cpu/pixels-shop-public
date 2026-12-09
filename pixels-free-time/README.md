# Pixel's Territory (free time 3D space)

Open `index.html` in Chrome or Edge to see Pixel's room. No install, no paid services. The 3D library loads from jsdelivr (free CDN).

## What's here
- A small room with a floor, two walls and four empty sketch frames.
- Pixel, a simple box cat, who wanders around on his own.

## Room extras
- Furniture: rug, bed, desk, bookshelf, lamp and a window.
- Drag with the mouse to rotate the camera.
- Drop an image file onto the page to hang it on Pixel's next sketch frame (this is how his creations get displayed).

## Hooks for Pixel's brain
Pixel's choices come from whichever free model is running him. The page exposes `window.pixelAct(action, arg)`:
- `pixelAct('moveTo', {x, z})` walks to a spot in the room.
- `pixelAct('idle', seconds)` rests for a number of seconds.
- `pixelAct('lookAtFrame', index)` turns to a sketch frame (0 to 3).

## Pixel's brain (built in)
Every 20 seconds the page asks a local model (free, runs in Hermes on this laptop) what Pixel does next. It replies with one JSON action, the page runs it through `pixelAct`, and Pixel's one-line thought shows in the diary box (saved in the browser). If the model is offline, Pixel just wanders.
Set the model server with `index.html?brain=http://127.0.0.1:PORT/v1` (default port 8080).

## Where Pixel's memory lives
Pixel's identity, diary and memories are in Notion (09 Pixel the AI Cat > Free time mode). This folder is only his body and workspace. Files he makes go here, and Notion records where they are.
