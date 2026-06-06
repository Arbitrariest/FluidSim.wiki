Client/Window:
- Abstraction of rendering (#include Renderer)
- Cares about IO, e.g. buttons
- Want to be able to step through frames, pause, play at a speed, slicing for all axes, camera swivel 

Renderer:
- Takes a list of positions with their associated texture maps and draws them
- One frame per function call

// physics roadmap later