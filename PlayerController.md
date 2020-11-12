# PlayerController

**PlayerController** is the controller which takes input from the player and forwards it to / calls the appropriate Motors. It should be designed in such a way, that if the script were placed on a random GameObject, that GameObject would have all that it needs to be controlled by the player (this means adding the appropriate [RequireComponent] attributes at the top, among other things). 


No logic of any kind other than that adhering to processing player input should be found here.