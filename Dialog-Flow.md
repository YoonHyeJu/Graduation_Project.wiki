# Dialogflow
> Dialogflow is a natural language understanding platform that enables easy design and integration of interactive user interfaces into mobile apps, web applications, devices, bots, and interactive voice response systems. Dialogflow can provide users with new and exciting ways to interact with their products.

## How to use
#### 1. Go to Official website
After accessing the official website, click the console in the upper right corner.

[Official website](https://dialogflow.com/)

#### 2. LogIn and Account Setting
The service is available after logging in, and we recommend logging in with your Google account.

<img src = 'https://user-images.githubusercontent.com/44489165/121795844-63931b80-cc4f-11eb-9f6a-80cd9b051641.jpeg' width = '700' height='300'>

If you are new to the dialog flow, you should set up your account as follows.

<img src = 'https://user-images.githubusercontent.com/44489165/121795882-c08ed180-cc4f-11eb-85e3-f5a1906a24e5.jpeg' width = '700' height='300'>

#### 3. Create Agent
You can create an agent by pressing the button. Agents can be seen as the concept of 'one artificial intelligence project'.

<img src = 'https://user-images.githubusercontent.com/44489165/121795932-08adf400-cc50-11eb-84c3-bfb78ba3d7e3.jpeg' width = '400' height='300'>

And then sets the project name, default language, and default time.

<img src = 'https://user-images.githubusercontent.com/44489165/121795965-4e6abc80-cc50-11eb-8508-b38b0f36a599.jpeg' width = '700' height='300'>

- DEFAULT LANGUAGE: Default language to use with chatbot
- DEFAULT TIME ZONE: Default time zone for chatbots

Pressing the 'CREATE' button on the top right completes the project creation and goes to the main screen of the project.

#### 4. Create Intent
Click the 'CREATE INTENT' button.

<img src = 'https://user-images.githubusercontent.com/44489165/121796440-f46bf600-cc53-11eb-90e5-568516601a1c.png' width = '700' height='300'>

Write down the name of the intent and add a training phrase.

<img src = 'https://user-images.githubusercontent.com/44489165/121796527-8aa01c00-cc54-11eb-9084-e42d040776a5.png' width = '700' height='300'>

Training phrases are practically examples of sentences to be entered by users. The more data we put in, the more the dialogue learns the sentences, allowing us to better understand the user's intentions even if the input is not accurate.

It should also include example data for responses to users' inputs.

<img src = 'https://user-images.githubusercontent.com/44489165/121796576-0a2deb00-cc55-11eb-9047-cdd2168118af.jpeg' width = '700' height='300'>

Press the Save button in the upper right corner after all inputs are completed.
And then, This creates a simple question-and-answer chatbot.

#### 5. Create Follow-up Intent

We add follow-up intents to perform continuous query responses in context.

Click the 'Add follow-up intent' link.

<img src = 'https://user-images.githubusercontent.com/44489165/121796731-431a8f80-cc56-11eb-8410-92abdffd2332.png' width = '700' height='300'>

The follow-up intent is created in custom mode.

<img src = 'https://user-images.githubusercontent.com/44489165/121796813-cc31c680-cc56-11eb-93e3-c7fb980e515c.jpeg' width = '700' height='300'>

Subsequently, create the training phrase and response, as in previous 'create intent' stage.

#### 6. Create Entity

Drag the key words in the training phrases.

Then the following UI is created. A new entity can be created by pressing the button at the bottom.
Of course, it is okay to use the entity defined by default in the system.

<img src = 'https://user-images.githubusercontent.com/44489165/121796953-ffc12080-cc57-11eb-8199-e5ad67c99849.png' width = '300' height='400'>

----------------

## How it works with Android Studio

Distribute the following two files to Firebase Firefunctions.

These help Dialog Flow communicate with Android Studio.

<img src = 'https://user-images.githubusercontent.com/44489165/121801525-b92cef80-cc72-11eb-8b9f-3402834377c0.JPG' width = '300' height='70'>

Then the user sends a query from the Android studio and it goes into Cloud Function.

Cloud Function will communicate with Dialogue Flow again.

Dialogue flow responds to Cloud Function, and Cloud Function responds to Android Studio again.

This method is repeated, and communication between the dialogue flow and the Android studio is achieved.

<img src = 'https://user-images.githubusercontent.com/44489165/121801898-b29f7780-cc74-11eb-97d6-6a236afedfd2.png' width = '700' height='200'>



