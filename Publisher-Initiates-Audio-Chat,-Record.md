**Description:**  
The publisher manager initiates a chat session with a mobile device user, then begins to record audio and video.

**Actors:**  
Primary:  
_Mobile User_  
Secondary:  
_Publisher Manager_  

**Basic Flow:**  
When a chat session begins, a 2 way audio chat is created between the publisher's computer and the mobile device. Accompanying this chat, the mobile device streams video the publisher's computer. This form of chat is finished when the publisher clicks the record button. Then mobile user's device to stops receiving audio from the publisher but continues to stream audio and video to the publisher's computer. At same time the device begins  recording high resolution audio and video. Publisher clicks the stop button, prompting the mobile user's device cease streaming, and close the recorded file. 

**Alternate Flows:**  
1. The mobile user exits the chat  
2. The publisher exits the chat  
3. The mobile user exits the recording  
4. The publisher prompts reentry into chat from recording  

**Exception Flows:**  
1. The audio chat is closed because of network connection from Audio Connection  
2. The audio chat is closed because of network connection from Video Connection  
3. The recording is closed because of network connection from Video Connection  