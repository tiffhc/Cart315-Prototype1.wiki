Welcome to the Cart315-Prototype1 wiki!

# Design journal for my prototype 1 - 04/02/2020
### Pre-Playtesting

My first prototype is called ZombieLoad.


## Thoughts on previous playtests impacting this prototype

As this is the first prototype for this class and we haven't exactly playtested anything yet, I wanted to incorporate some features that we learned in class such as the Build script (which allows you to instantiate a prefab with a Ray cast hit) within my prototype, as I found that it was fairly interesting and decided to incorporate as a mechanic for my first prototype.

### Concept and Execution behind first prototype 

I wanted a concept that was fairly dark and creepy, which would create a lot of tension and stress for the player when playing it. Following what I explained above, I wanted to use the Build mechanic to allow players to "create/instantiate their own escape route" from an enemy. I incorporated some free zombie assets from the asset store to act as my predators. 
I also textured some tiles that I used as a marker to allow the player to be able to hit their Ray cast (which works like a laser, therefore it needs a surface to "reflect" upon).

The player starts the game in this main boxed hub with one zombie inside. I added colliders to the zombies as well as the player to allow zombies to be able to push the player off the surfaces and die. 

I suspended in space a bunch of floating tiles in mid air to allow the player to shoot them and create their escape from the zombie and from the boxed hub. However, in order to maintain the tension of the player, I placed hidden zombies within the rest of the game space. The player wins if they find the right yellow safety pads (among three existing ones). 


## Design questions
In this prototype, I'm questioning how players would react in a short amount of time in a scary environment, with only the basic mechanics of front, back, left, right, jump and "build". Do they feel fear and stress when they realize that they cannot fight back, but can only escape, and that even the escape routes they create may contain zombies as additional traps (due to the way I set it up). 

I'm inquiring how one would react in a very desperate and limited situation. 

## Questions asking the playtester

I made a google form to ask and compile the information the playtesters will give me. 
https://docs.google.com/forms/d/e/1FAIpQLSftOAti2-DaHpmKBfV1ysrrtKHQ_pyIYavceM49YRkAsdI_PQ/viewform
* Name

* Email 

* What was your strategy when playing?

* Was there anything you wanted to do but couldn't do?

* Did you find yourself being limited in any way? If so, how?

* Was there any bugs? Did they impact you and how?

* What did you feel when playing this game?

* Any other suggestions for improvement

### Post-Playtesting

I had four peers playtest my prototype and I received many important insights from their feedbacks. 

## Notes from playtesting
The responses of the playtesters were recorded here: https://docs.google.com/spreadsheets/d/1WlJPb2L_Otj83lO7IElEFNN7chGJIauJHL68eQ8JFdg/edit?usp=sharing

* A common reaction for most playtesters, I noted that most people tried jump from one platform to another despite that the distance was designed for building tiles from other platforms using the Ray Cast Hit. This may have been due to the fact that the pointer mouse would only appear when clicking esc and that it was not present on the screen (therefore, their initial reaction was to jump rather than instantiate). 

* The build mechanic wasn't as optimized, since it was sometimes hard for players to press esc and left click while trying to avoid the zombies. I got some feedback about how this mechanic wasn't super intuitive. 

* Once playtesters realized that you could build from a far distance (to which there was mixed reactions: some liked it, some found it less interesting), they would try to "cheat"/"abuse" the mechanic and built as far and as tall as possible to get to their destinations using that mechanic rather than relying on pre-existing tiles that were placed. 

* There were some buggy features such as the player getting stuck in their own building tiles as well as a lag when creating platform (because the click mechanic that created the tiles wasn't clear). 

* Having more zombies spawning as the game progress would make the game more interesting.

* Certain features would be nice to have implemented such as a dying screen (Game over), being able to shoot the zombies, 

* Playtesters found the prototype challenging and engaging (due to the fact that they had to run AND build). 


## Reflection on result of playtest

* The initial feeling and reaction I wanted out of the players was tension and stress, but most players found it the prototype challenging and funny instead. So the answer to my design question is that this prototype creates a more tactical and engaging attitude. It is more an active game than the initial feeling I expected. 

* I think that implementing a visual aim for the mouse click button would be useful for the player to be able to properly 

* Code a re-spawn function to spawn zombies around to create more panic

* Re-consider if the players should be able to have a range when instantiating tiles from other tiles. Also implement the ability to allow players to remove platforms with the right mouse click to resolve the bug of them getting stuck inside their own tiles. 

* Re-balance the level of difficulty as well as the fake safe havens (spawn a group of zombies there). 

* Re-consider the style of the game (floating zombies could be more floating monsters). 
