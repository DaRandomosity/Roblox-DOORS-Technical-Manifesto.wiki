The player is the character you control when playing DOORS.

# Variables
Multiple variables come into play when handling the player.

| **Variable** | Default Value | Use |
| :--- | :--- | :--- |
| **Health** | 100 | How much damage the player can take until they [die](##Death). |
| **Max_Health** | 100 | How high **Health** can be. |
| **Star_Shield** | 0 | The amount of star shield a player has. Star shield acts as extra health. |
| **Walk_Speed** | 15 | The player's movement speed, measured in studs. |

# Movement
## Walking
Walking is handled by Roblox's default avatar system. The higher **Walk_Speed** is, the faster you walk. Inversely, the lower **Walk_Speed** is, the slower you walk.

Unlike most other Roblox games, DOORS' movement is unique in the sense that, when walking backwards, you actually go slightly slower. The amount/percentage is to be determined.

## Jumping
Jumping is disabled for most of the game.

* In [[The Mines | Floors#The Mines]], jumping is only enabled when actively running from [[Seek]] (and not in the minecart), or in [[The Dam | Floors#The Mines##The Dam]] (once Seek's animation is finished playing).
* In [[The Lobby]], jumping is enabled (with much lower gravity), and it uses Roblox's default jump as opposed to the one used in the main game.
* In any other case, jumping is entirely disabled without the use of the [[Admin Panel]].

# Health
The health system is pretty similar to Roblox's default health system, but with some slight tweaks.

## Health System
**Health** is capped by **Max_Health**, meaning that the former can not exceed **Max_Health**.

## Health Bar
The health bar displays how much health you have left. It doesn't appear as long as the following conditions are meant:
1. **Star_Shield** is equal to 0.
2. **Health** is equal to **Max_Health**.
3. **Max_Health** is equal to 100.

In any other case, the health bar is visible. Whenever **Health** changes, the health bar smoothly tweens its size to reflect your new health.

Roblox's default health bar is disabled all throughout the game.

## Star Shield
**Star_Shield** acts as extra health for the player.

## God Mode
God Mode can be enabled through various methods, such as the Admin Panel or [[Glitch Cubes | Items#Glitch Cubes]]. When God Mode is enabled, you are not able to take damage or die.

## Death
When **Health** is less than or equal to 0, the player dies. A death animation plays, and you are greeted by either [[Guiding Light]], [[Curious Light]] or nobody depending on which [[floor | Floors]] you died on.

To other players, when a player dies they ragdoll.

# Camera
In The Lobby, the camera is locked in third person. During normal gameplay (and not in cutscenes), the camera is locked in first person. Cutscenes disable the player's camera movement. Here are the values for the camera.

| **Location** | Min_Zoom | Max_Zoom | Locked_First_Person
| :--- | :--- | :--- | :--- |
| The Lobby | ??? | ??? | False
| Normal Gameplay | N/A | N/A | True

## Speed
The higher **Walk_Speed** is past the default value, the higher the camera's field of view is. However, this is capped at 8 speed past the default. That means, in the case that the default **Walk_Speed** is 15, the field of view increase stops at 23 speed.