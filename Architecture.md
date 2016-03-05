# Architecture #

### Game State ###

`window.game` should, for any moment in the game, reflect the state of the game at that moment. We render this state by passing it through React.

### Rendering ###

All rendering is done declaratively through React. Most gameplay entities can be rendered via the `Entity` component, but that will probably not cover everything, so feel free to create your own components to render other parts of the game, be it menus or textboxes or whatever.

### Op ###

The adventurer, when moved by the player, iterates through entities and, if they have an `op` method, executes their `op`. At the moment, this is done in no particular order.