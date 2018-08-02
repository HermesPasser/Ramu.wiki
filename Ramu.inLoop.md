``static bool`` [Ramu](Ramu).inLoop  

## Description
If false the game loop will stop and start/update/checkCollision will not be called. Is set to false when [init](init) is called so if you want to set it to true, do so after init is called.

**Note** that draw is still called even if the value is false.