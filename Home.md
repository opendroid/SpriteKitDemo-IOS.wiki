Welcome to the SpriteKitDemo-IOS wiki!

This project is a simple demo of SpriteKit. The game has three scenes:

1. Scene 1: A start game scene. Tapping on this will progress SpriteKit to load next scene.
2. Scene 2: A game scene. This scene has following nodes:

* A PhysicsBody enclosure within which all nodes stay
* A background Sprite [An image of sky]
* A vortex field at the center. That provides rotation to all the moving bodies. 
* A set of Astroid (that do not move) placed as rectangles on top of screen.
* A set of balls that (rotate, move) and collide with:

Other balls: Making a sound kick.wav 
Astroid rectangles: Making a sound ping.wav
A single tap on the screen with reorient the balls and velocities
A multiple finger touch will move scene to next scene - "GameOverScene"

3. Scene 3: A ending game scene. This scene has following nodes:

* A ball connected with a spring to another ball
* A Label
* A enclosing container

A tap on this scene takes back to scene 2.
