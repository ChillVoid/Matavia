GAME TITLE: Matavia [Dodge The Creeps]

DESCRIPTION:
This game was developed using the Godot Engine. It is a simple project focused on gameplay mechanics, character movement, and collision-based interactions.
The project also explores animation handling and debugging during development.

DEVELOPMENT NOTES:
During development, several issues were encountered, especially related to collision behavior after restarting the game.
At times, collisions between the player and mobs would stop working properly after a game over event.

To address animation and movement improvements, a custom "4-dimension move checker" system was introduced.
This system helps manage character movement states and ensures smoother transitions between animations such as walking in up, down, left, and right.

FEATURES:

* Player movement with animation transitions
* Enemy (mob) spawning system
* Score tracking system
* Game over and restart mechanics
* Custom animation control logic

KNOWN ISSUES:

* Collision may break after restarting the game
* Game ending logic may not always trigger correctly
* Some animation states may not sync perfectly during rapid movement changes

FIXED IMPROVEMENTS:

* Fix collision reset issues after replay
* Improve game over system reliability
* Optimize animation handling system
* Add more gameplay features and polish

CONTROLS:
  Controls as you see 
* Arrow Keys / WASD: Move character
*  added with enter button with funtion to start game

CREDITS:
Developed by: Me Matavia, in gaming world Chill_Void

ENGINE:
Godot Engine

NOTES:
This project is still in a working state and might contain bugs yet its playable.
It serves as both a learning experience and a foundation for future improvements.
