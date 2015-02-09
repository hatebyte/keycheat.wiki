**Description:**  
The actor creates a presentation made up of small descriptions and timers on the phone to be run on their watch.

**Actors:**  
Primary:  
_The application owner_  

**Basic Flow:**  
The Actor request to make a new presentation by pressing the new button. The app navigates to the new presentation screen and prompts the user to fill in the 'title' of the presentation. The Actor adds an alert by pressing the the 'new alert button' prompting the app to navigate to the new alert step screen. The 'new alert' screen displays a textfield(limited to 20 characters) for a clue and a timer textfield to enter an alert time. The Actor can do this as many times as requested. When the Actor is done the 'Complete' button is pressed, saving the presentation to database.   

**Alternate Flows:**  
1. The Actor cancels creating the Presentation before Completing but does not want to save it as a draft.
2. The Actor leaves creating the Presentation before Completing because of unannounced interruption, the presentation should be saved in the database as a draft.  

**Exception Flows:**  