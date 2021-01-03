# Welcome to the primi_runner wiki!

The title of this game for Unity 2020.1.15f is "up into the light", and it's partly a puzzle platformer with some slightly creepy overtones, and partly a way to explore various technologies that I hope to use in more fully featured games

**Core Loop**
The basic structure of the game follows a very simple core loop - use the blocks in the level to climb to a certain height within a certain time. Once you reach the target height, you win the level.

**Additional Mechanics**

Most of the blocks have a mechanical effect.
* Green 'Bouncer' blocks double the character's jump force, and invoke the Jump event
* Yellow 'Points' blocks add a set amount of time to the time remaining
* Blue 'Slomo' blocks halve the character's move speed - this shortens the jump distance, as the jump is physics based
* Orange 'Speedster' blocks increase the character's move speed by a certain multiplier. As above, this has an effect on the physics based jump distance
* Silver 'Phaser' blocks teleport the character from the initial block to a second phaser, which must be manually paired in level creation
* Red 'Damager' blocks kill the character on touch

Some of these blocks were easier to implement than others, but the basics are that when the player is on solid ground (determined by a call to Unity's built in Physics.OverlapCircle() method), a ray is cast downwards to determine the blockType of the ground. This blockType is passed back to the blockInteraction class, and used as the argument of an event called BlockAction. BlockAction is subscribed to by multiple methods in PlayerController, which allows the block functions to work. Each method checks if the argument is of the correct type, and yields if not.

**Menus and Loading**

This event driven pattern is followed by the various menus in game, with scene loading and quiting being handled as events. This caused a small problem with the fact that the event Action exists within the MainMenu class, an instance of which exists on each scene. The metaManagement class (a do not destroy on load class, called in the loader scene and retained throughout the lifetime of the game instance) performs scene management functions after subscribing to actions defined in MainMenu. However, as the MainMenu objects are not necessarily active in the hierarchy at the point of loading the level, this can cause null reference exceptions. To work around this I have had to tightly couple the MainMenu and metaManagement classes - the main menu calls a public function in metaManagement that then sets up the event subscriptions. I'll need to learn more about the loading process in Unity to resolve this technical debt.

**Art and Lighting**
Currently placeholder - to be updated

**Audio**
No audio at the moment