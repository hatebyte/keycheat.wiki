**Description:**  
The actor creates a presentation made up of small descriptions and timers on the phone to be run on their watch.

**Actors:**  
Primary:  
_The Mobile Phone_  
Secondary:  
_The Mobile Phone_  

**Basic Flow:**  
The 'Mobile Phone Actor' request to make a new presentation by pressing the new button. The app navigates to the title screen and prompts the user to fill in the 'title' of the presentation. The actor presses the next button and proceeds to the step screen. The user adds an step by filling out the textfield(limited to 20 characters) for a clue and entering an alert time, when both are finished the 'add another' & 'finished' button is enabled. The actor can do this as many times as required then press the 'finished' button.  When the user is done the 'finished' button is pressed, saving the presentation to 'Mobile Phone Actor' database and the 'Watch Actor' database. 

**Alternate Flows:**  
1. The Actor leaves creating the Presentation before Completing because of unannounced interruption, the presentation should be saved in the database as a draft.  

**Exception Flows:**  