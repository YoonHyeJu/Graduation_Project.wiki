## Overall Process
The overall process structure of the chatbot system is shown below.

<img src="https://user-images.githubusercontent.com/44489165/121779498-ecba3c00-cbd6-11eb-9842-f89b27db6fc9.png" width="500" height="500">


We will explain the contents of the schedule correction function among various functions as an example.

**1. Intent Matching**

<img src = "https://user-images.githubusercontent.com/44489165/121779723-19bb1e80-cbd8-11eb-93d0-5b70681a1243.png" width = "350" height = "70">

The chatbot determines that it intends to modify the schedule after seeing the utterances of the above users.

**2. Entity Matching**

Gets the entity 'Date', 'What you want to modify', and 'Schedule Name' required to modify the schedule in the user's utterance sentence.

<img src = "https://user-images.githubusercontent.com/44489165/121780187-35bfbf80-cbda-11eb-95b8-46fbfaaa0dff.png" width = "350" height = "70">

**3. Identify detailed entity types**

At this point, the original date of the schedule was implemented so that it could be possible for both a specific date, such as today, or a period, such as this week.

<img src = "https://user-images.githubusercontent.com/44489165/121780789-d616e380-cbdc-11eb-809c-58cbf677c2e7.png" width = "350" height = "210">



