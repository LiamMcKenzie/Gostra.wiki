# Scene Setup
This is a third person game with a static camera. The scene contains the player, a path leading up to the Gostra pole, the Gostra pole with the three flags, and a costal environment.

![40de2b78-c6a4-4fde-9981-6983dde4cf2f](https://github.com/LiamMcKenzie/Gostra/assets/90590035/08d254f3-ba48-416e-a1e8-35d16686393e)


# Animations
The animations needed will be an idle pose, running animation, and a rag doll state. Additionally, there could be animations for teetering left/right while moving forward, and a tripping forward animation.

# Gameplay
The gameplay is based on two main elements: speed and balance.

## Speed
Speed is increased by successfully making an input when the speed meter is within a certain threshold. Speed will decrease if an input is missed, causing the player to trip. The frequency the meter fills is initially static but increases as the player's height increases. Also, the speed will decrease increasingly fast as the player's height increases. If the speed decreases beyond a certain point, the player will ragdoll and fall.
One suggestion for increased difficulty is randomising the point on the meter a successful speed input needs to be made.

## Balance
As the height increases, the player's balance becomes increasingly fraught. The goal for the player is to maintain their balance within a given threshold on the balance meter. The player can adjust their balance using the arrow keys.
The exact mechanics for balance have not been defined, but it has been suggested it should somehow be randomised.

# Gameloop
The player wins the game by successfully reaching one of the three Gostra flags.
