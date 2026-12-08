# Fort Builder – project layout
index.html – the game (relative paths, edit this one)
assets/ – optimised sprites + terrain (WebP). assets/extra/ – iso gatehouse / tower+wall / generic gate sprites (not used yet)
fort_builder.html (separate download) – same game with images embedded, opens by double-click

## Porting to Ren'Py
Ren'Py cannot run HTML/JS directly, so port the code by section (the file is split on purpose):
1 CONFIG+DATA -> Python dicts   2 LOGIC (makeTour, pickHouses, analyze) -> plain Python, line for line
3 RENDER -> Ren'Py displayables / Camera (assets are already WebP-friendly; Ren'Py supports WebP)
4 INPUT -> `draggroup` for cards, or a custom Displayable with event()
