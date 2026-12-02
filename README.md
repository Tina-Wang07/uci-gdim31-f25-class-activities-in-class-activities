# in-class-activities
## Devlogs
### W1

When I remove the camera from cat, the camera will not follow the cat when game playing. Because after moving out, the Camera becomes an independent object.
https://qingw7.itch.io/week1


### W2
1. Because the color values r, g, b in Unity are decimal numbers ranging from 0 to 1, using float allows the color to change gradually. Integers can only represent whole numbers, booleans can only represent true or false, and strings are text.
2. Because _bounces is used to record how many times the ball has bounced. The number of bounces is an integer and does not require decimals, so the int data type is the most appropriate choice.
3. This error indicates that when modifying variables, one must use the correct operators and syntax.

### W3
Activity 1:
1. I think this method can take the player's liking for the character as a numerical input, such as an int or a float, and then use a bool to   indicate whether the player knows the character's secret. Since this method ultimately needs to return the character's words, the return type   should be a string.
2.The input of this method can be the player's current sanity value. I think using float is more appropriate as it can be a value ranging       from 0 to 100. This method simply changes the brightness of the light and does not need to return anything, so the return type should be void.
3.This method can take the player's key-pressing time as the input. I think we can use float. Since all we need to do at the end is to          determine whether the player has accurately hit the beat, the output should be bool, which is either true or false.

Activity 2:
I think the relationship between "class" and "component" is similar to that between a Lego instruction manual and Lego itself. The instruction manual specifies exactly where each part must be placed and which part must be used. Component refers to Lego parts and tools.
  
Activity 3:
This is because each time there is a collision, the code multiplies the color value by a multiplier based on the speed of the ball. The ball then keeps accelerating with each collision. The more collisions there are, the more the color accumulates, so in the end, it will appear very bright.

### W4
1. I think Cat and SoccerBall need Rigidbody. Only Goal need "is Trigger."
2. I let the collider activity just cover the Cat. Because this can let Cat not "fly" and hit the SoccerBall. I add Ridigbody to Cat and SoccerBall and I check Is Trigger on Coal.
3. I recheck the code of "_timeText", but I didn't find where is wrong. And I also check the Capsule Collider because my Cat is flying, and I change the collider. I think the most important thing I need to check first is code.


### W6
1. One is Transform-type target, and another is a NavMeshAgent.
2. This class need to use Unity's Start() method because we only need to set the deer's destination once at the beginning of the game.
3. In the Start() function, first use GetComponent<NavMeshAgent>() to obtain the NavMeshAgent on the Deer GameObject. Then, let this NavMeshAgent set the position of the target as the destination. In this way, the deer will automatically move towards the destination specified in the Inspector.


### W7
Activity1: I finished Unity Engine and Unity Coding. https://docs.google.com/document/d/14FCrpMpAOE2QP1yT5UPCaBEYXaUTrDWGMuJivwHKa4Q/edit?usp=sharing
1. A _speed variable is needed to control the movement speed of the bat, and this variable should be adjustable in the Inspector. Additionally, a Transform type variable is required to store the position of the player, which is the Cat.
2. We need Update(), and LateUpdate(). And We need to write EnableChase() 和 DisableChase().
3. EnableChase() used to make the bats start chasing the player, and record the player's transform. DisableChase() used to stop chasing player. The Update() function runs in every frame and uses Vector3.MoveTowards() to make the bat move towards the player's position.


### W8
In Step 2, the movement was using the wrong coordinate space. After changing it, the Muskrat could move based on the direction it was facing. I also added movement on the bubble and set the animations to idle, running, and flying.


### W9
11.23 I finished the A/D movement and animation of player kicking, Idle, jumping and walking. And also I finished the tile map.https://docs.google.com/document/d/1SYW49XZWZWClZ_oHEewMA39_3Rs7P_EdozaBswgfE1c/edit?usp=sharing


### W10
11.30 in class: I finished destroyed, sound effect, and explosion VFX. https://docs.google.com/drawings/d/1DJT0UwVPRoBatstTAxclinn38MQ8MLmVE7FdcHt02TI/edit?usp=sharing


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
