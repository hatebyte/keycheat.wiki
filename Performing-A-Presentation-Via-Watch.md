**Description:**  
The actor creates a presentation made up of small descriptions and timers on the phone to be run on their watch.

**Actors:**  
Primary:  
_The Watch_  
Secondary:  
_The Mobile Phone_  

**Basic Flow:**  
The start screen lists all the presentations in order of most recently performed/created. The 'Watch Actor' scrolls and taps the presentation they want to practice. The actor is navigated to the play screen and a 3 second countdown is presented with the title of the presentation. When the countdown is complete, the countdown ui is removed revealing the step clue and an graph indicating the amount of time before the clue is over. When the time is out the 'Watch Actor' vibrates then navigates to the next clue screen. This cycles until the last step completed and a long vibration occurs, and the screen navigates to a end screen. 

At any clue 'The Watch Actor' can pause/unpause the presentation with a single tap. 

At any clue when paused the 'Actor' can increase/decrease the clue time. 


**Alternate Flows:**  
1. The 'Watch Actor' ends the presentation by triple tapping.

**Exception Flows:**  
1. An outside force takes over the screen, then the presentation should pause.