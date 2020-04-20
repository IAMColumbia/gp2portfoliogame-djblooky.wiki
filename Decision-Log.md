* The game is limited to a single player, I would need to add structure into my game to allow for multiple
* The strategy pattern largely maintained my structure - I was missing an interface
* Command pattern added a lot of new structure
* MovableWindows are dependent on a window controller and a window state
* There is currently an issue where the player will fall when the window is moved - I want to handle this by parenting the player to the window its in so it will move with its window