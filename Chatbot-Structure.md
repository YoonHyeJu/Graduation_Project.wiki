## Term

First, let me explain two basic terms used in chatbots.
- _Intent: Speaker's Intention_
- _Entity: Components of a sentence_

For example, in the sentence 'Give me cheese pizza', the _intent_ is 'pizza order', and the _entity_ is 'cheese pizza'.

-----------
## Intent
We generate the intents according to main features. 

**Intents related to the schedule:** 
- Schedule modification and deletion
- Assignment completion and modification
- class cancellation and make-up class.

**Intents related to the team project:** 
- Schedule request

**Intents related to the mail function:** 
- Sending mail


*The pictures below are the composition of the entities used in this project.
<img src="https://user-images.githubusercontent.com/44489165/121776675-30a64480-cbc9-11eb-9336-819f537e5029.png" width="700" height="300">

<img src="https://user-images.githubusercontent.com/44489165/121776685-40be2400-cbc9-11eb-8db4-e0da75fed5a1.png" width="700" height="300">

Within each intent, more than 20 sentences were trained as follows.

<img src="https://user-images.githubusercontent.com/44489165/121776848-0b660600-cbca-11eb-864e-73acd8b67202.png" width="700" height="300">

-------------------

## Structure
We tried to express the intents by function in a tree format
- Schedule Modification and Deletion
<img src="https://user-images.githubusercontent.com/44489165/121777071-2f761700-cbcb-11eb-98a4-e09964301095.png" width="700" height="300">

- Class Cancellation and Make-up class
<img src="https://user-images.githubusercontent.com/44489165/121777186-b4f9c700-cbcb-11eb-93e8-c98553ad02f3.png" width="700" height="300">

- Assignment Completion and Modification
<img src="https://user-images.githubusercontent.com/44489165/121777390-b8da1900-cbcc-11eb-9103-b722fc8f0c78.png" width="700" height="300">

- Team project Scheduling and Mail Sending
<img src="https://user-images.githubusercontent.com/44489165/121777505-6f3dfe00-cbcd-11eb-9d6d-f90e12026955.png" width="700" height="300">

------------------

## Entity
### - System Entity
> Let me explain the main entities of the chatbot. 
First, values related to the schedule, such as date and time, used system entities provided by Dialogflow.
When a user says a date or time in a natural language form, it converts it to a certain date or time form.
<img src="https://user-images.githubusercontent.com/44489165/121777673-4c601980-cbce-11eb-8434-a179efb2bf78.png" width="700" height="300">

### - Custom Entity
> Custom entities that users can create themselves include a Schedule title, Assignment title, Subject title, etc. When a user enters a schedule, assignment, subject, etc., each input value is sent to the Firebase function in real time. Through this, we have implemented it so that model can learn the entity whenever there is a user's input, rather than learning all the values in advance.
<img src="https://user-images.githubusercontent.com/44489165/121777866-2dae5280-cbcf-11eb-9066-c2ad62716188.png" width="700" height="300">

