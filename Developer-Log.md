* Window Manager script keeps track of windows relative to each other
* Each window's state is managed in its window controller
* Patterns used: command pattern, strategy pattern
* The game is structured so that an arbitrary number of windows may be added and will be able to function based on their states so long as there is a window manager
* Movement bug with command pattern where player will turn around unexpectedly
* Need to finish level progression - get key to unlock door