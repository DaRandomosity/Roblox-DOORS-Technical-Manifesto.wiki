# Variables and Constants
There are various variables and constants in DOORS that play different roles when it comes to how they function. The following is a list of them.
| ***Constant*** / **Variable** | Default Value | Use |
| :--- | :--- | :--- |
| ***Seed*** | N/A | The game's seed, used to predict randomness. |
| **Movement_Speed** | 15 | Any given [[player]]'s movement speed. |
| **Room_Number** | 0 | The furthest opened door. |

# Seeds
DOORS is a roguelite, meaning that every run is different from the last. The game uses a 7-digit seed to handle the randomness through Roblox's native `Random.new(seed)`. This function takes a number (the seed) and outputs numerical results based on that initial number, ensuring that the game is always the same when using the same seed. Unless specifically stated otherwise, every instance of randomness in this guide uses the game's seed. If no seed is given upon starting a run, a random one is generated.

> _Note: Using custom seeds is a feature that was added in [[The Content Update]]. Before this update, seeds were not even viewable, meaning all seeds from before The Content Update are lost media._

# Measurements
Speeds and distances are measured in Roblox's unit of measurement, studs. One stud roughly equates to 0.28 meters, meaning 16 studs (the player's default walking speed) is 4.48 meters.

# Physics
Unless specifically stated (like [[the player's jump | Player##Jump]]), all physics are Roblox's default physics. That means the same gravity, movement speed and jump velocity.

# Weighting & RNG
All chances and weights in this guide are purely hypothetical. They are obtained through observation, and may not be fully accurate.