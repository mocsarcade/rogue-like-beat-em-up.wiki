# Architecture #

This is very much a work-in-progress. Help expand it! :D

### Game State ###

`window.game` should, for any moment in the game, reflect the state of the game at that moment. We render this state by passing it through React.

### Rendering ###

All rendering is done declaratively through React. Most gameplay entities can be rendered via the `Entity` component, but that will probably not cover everything, so feel free to create your own components to render other parts of the game, be it menus or textboxes or whatever.

### Op ###

The adventurer, when moved by the player, iterates through entities and, if they have an `op` method, executes their `op`. At the moment, this is done in no particular order.

### Playgrounds ###

If there is one thing we learned from Nothingness, it's that trying to test your stuff while the game is completely randomized is hellish. Always allow the users to set the randomness so they have a "playground" to play in.