**Description:**  
The actor creates a presentation made up of small descriptions and timers on the phone to be run on their Mobile Phone.

**Actors:**  
Primary:  
_The Mobile Phone_  

**Basic Flow:**  
The start screen lists all the presentations in order of most recently performed/created. The 'Mobile Phone' scrolls and taps the presentation they want to practice. The 'Mobile Phone' is navigated to the play screen and a 3 second countdown is presented with the title of the presentation and an edit button. When the countdown is complete, the countdown ui(title, edit button) is removed revealing the step clue and a graph indicating the amount of time before the clue is over. When the time is out the 'Mobile Phone' vibrates then navigates to the next clue screen. This cycles until the last step completed and a long vibration occurs, and the screen navigates to a end screen. 


**Alternate Flows:**  
1. If the countdown edit button is pressed, the 'Mobile Phone' can navigates to the [edit presentation screen](https://github.com/hatebyte/keycheat/wiki/Editing-A-Presentation-Via-Mobile-Device)   
2. At any clue the 'Mobile Phone' can pause/unpause the presentation with a single tap. When paused the edit button shows. When the edit button is pressed the 'Mobile Phone' can navigates to an edit clue page.    
3. The 'Mobile Phone' ends the presentation by triple tapping.  
4. At any clue the 'Mobile Phone' can swipe forward or backward to clue.  

**Exception Flows:**  
1. An outside force takes over the screen, then the presentation should pause.