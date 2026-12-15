# Learning-Journal-
My Programming Journey 


## 10/11/2026 ## 
I have made a dialogue system and tried to use the videos Paul gave us in class but there wasn't any headphones so I end up watching it without sound I struggled to type out the code out properly and remember what code works with what but I asked Paul for help and I was able to see what was wrong with my code for the dialogue box  and it was that the SerializeField was at the start instead of the public class which caused it not to function properly. I was able to get the dialogue box working by setting   if (other.CompareTag("Player"))
    dialogueBox.gameObject.SetActive(true); which activated the command to interact with another object in Unity. 

## 8/12/2026 ##

I have successfully followed the movement system video that Paul has made in class and understood how speed and acceleration works in unity and how different terms they are in visual code studio and  I have had some run in with errors in visual code due to spelling the were I missed spelling vector2 for victor2 which caused the difference * acceleration * to not work properly in visual code studio so I asked my classmate about the problem and they were able to detect it easily. 

## 15/12/2026 ##

Today I started to follow the follow camera tutorial that Paul has given us In class for one of my components but I have had trouble implementing the code so I ask one of the students to help me with writing the code they told me that they had another way of implementing it because they didn't think that the video was future proof enough so they made a wrote a function they thought was better the code they wrote was we added input actions assigned that in awake created a function called on move changed Vector2 to the read value of move and then in FixedUpdate created a local valuable called moveSpeed Times moveSpeed by direction then Rigidbody.=forceright Times move speed Times Time.deltatime. I've tried to load up the unity project but it somewhat broke so they had to run moveforce twice to fixed it which was really weird i also set the  Linear damping to 5 so that it stops the Object from sliding off the map and turned the speed down to 75 so it's not so fast when the script starts. 

Another thing I've successfully done was make make moving platform with a detectable object but not the player one issue was that the FixedUpdate wouldn't work but it was resolved by getting rid of a slash symbol in the code I've had issues such as the code not finding any references to go of from to make the code work and that the moving platforms wont stop on the to cubes that are at the start and end of the map the issue to fix it was that I needed to set the tags and turn the box collider's is Trigger on for both sides which now causes the platform to stop at one place and go back and forward on the map. I had a classmate help me fix these issues and they were able to easily figure out the issue. 
