Extension: Play Mode, an interactive physics sandbox for drawings.

A "Play Mode" toggle button in the control panel turns the current drawing into a
physics simulation. When Play Mode is on, the drawing becomes a rigid body: it keeps
its shape but falls under gravity, bounces off the floor of the canvas, and is
damped when it hits the walls or ceiling, so it settles instead of bouncing
forever. Turning Play Mode off immediately throws away the simulation and shows the
original drawing again, complete and unchanged.

While playing, you can click and drag any body with the mouse to pick it up and
move it around. Releasing the mouse throws the body with the velocity the cursor
was moving at, so a quick flick tosses it across the canvas.

A "Drop in" drop-down menu lists every drawing in the library. Choosing one runs
that drawing's draw function (at the current shape_slider value) and drops the
result into the arena from the top of the canvas as a new rigid body. Bodies
collide where their actual lines touch, with collision responses that conserve
momentum. A drawing's mass grows with its size, so throwing a big drawing into a
small one sends the small one flying, but not the other way round. A line marks
the floor. While Play Mode is on, Pause and the sliders are locked, so the
simulation always runs at normal speed. Reset restarts the simulation from the
original drawing.

Play Mode is also a game. It opens with a short intro: the drawing falls, lands,
and says "I hate mosquitoes!" in a speech bubble, then a faint hint in the
background tells you to drag the shapes to squash the mosquitoes as the first
swarm arrives. Swarms of mosquitoes fly in from the edges of the canvas, buzz
toward the nearest shape, land on its lines, and drain it: the shape turns pink and
shrinks until it disappears, faster the more mosquitoes are feeding on it. To fight
back, pick up a shape and smash it into them (by throwing it, or swinging it while
holding it). A shape you have picked up that moves fast enough squashes every
mosquito it touches; shapes you only dropped in don't count. Shaking a shape
knocks off the mosquitoes riding on it. Each squash bursts with a splat effect, and hitting several at once shows a combo
message. The game gets harder every second: swarms arrive more and more often,
each one bigger and faster than the last, until the screen is swarming with
mosquitoes. A scoreboard counts mosquitoes squashed, shapes lost, and how many
mosquitoes are alive. The game never ends until Play Mode is turned off; Reset
starts it over. When there are no shapes left to drain, the mosquitoes stop roaming
and fly into formation, spelling out "CS61A" in the middle of the canvas: each one
takes an evenly spaced spot along the letters' strokes, so the bigger the swarm,
the denser and easier to read the letters become.

The game has sound, synthesised in the browser with the Web Audio API (no sound
files). The swarm buzzes: a bank of detuned, wobbling whines, where more mosquitoes
switch on more voices and turn the volume up, so the noise builds as the swarm
grows. Every squash plays a crunch and a thump, and combos add a ding that climbs
higher the more mosquitoes were squashed at once. A mute button in the control panel
silences everything.

None of this changes the draw language, the Point, Line, or Path records, or the
interpreter. The physics lives in its own module (physics.gleam) and the game in
another (game.gleam). They work on the paths a drawing produces and give back
moved copies of them to render.
