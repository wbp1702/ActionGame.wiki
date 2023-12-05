# Classes

## Weapon
A class that describes a generic weapon (laser, rifle, launcher, etc).

## Entity
A class that is used as a base class for all game objects that physically interact with one another.
Holds a health value, has virtual methods for damage and healing, and describes how much damage entities take when they collide.

## Asteroid
A class that specifies how an asteroid behaves. Initializes the game object with a random velocity and angular velocity.

## Enemy
Controls enemies' movement, shooting, and if they are attacking the player.

## Mine
Used to detonate a mine if its health reaches zero.

## Player
Process input from the user to control the player.

## Projectile
Used to indicate how much damage a projectile causes.

## FollowCam
Used to make the main camera follow the player.

## Explosion
A simple explosion effect that is used when detonating mines.

## Level
Used to describe the bounds and initialization of a level.

## Main
Used for global state and methods, such as for UI and PlayerPrefs.

## RoomTrigger
Used to track if all enemies in a room are dead.