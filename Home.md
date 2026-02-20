## Assigned Scenario: A Day in the Life of Ben
Morning
Ben’s alarm goes off, and Fluffy, his energetic golden retriever, is already by the bed, wagging her tail. Ben groggily remembers she’s due for her flea medication this week. Or was it last week? He mentally notes to check the date later but gets distracted making breakfast.
As Fluffy happily devours her food, Ben realize she’s running low on dog treats. “Add that to the shopping list,” he mumbles to himself, already feeling behind.

Late Morning
Ben stops by the vet on his way to work to pick up Fluffy’s heart worm medication. The receptionist asks, “When’s her last vaccination update?” Ben freezes. He remembers getting it done last year but can’t recall the exact month.
He nods vaguely and decides to check his vet records when he gets home.

Lunch
At lunch, Ben chats with a coworker who also has a dog. They mention how they keep track of their pet’s needs using an app. “It reminds me about vet visits and even tracks my dog’s walks,” they say. Ben smiles politely but thinks, “I don’t need anything fancy; I just want to keep track of the basics.”

Afternoon
Ben gets a text from his partner: “Did you give Fluffy her flea meds yet?” Ben stares at his phone, trying to remember. Did he do it last week? He can’t be sure. “I’ll check the box when I get home,” he replies, feeling slightly guilty.

Evening
Back home, Ben finds a small pile of Fluffy’s vet receipts and medication boxes. He quickly realizes there’s no rhyme or reason to his record-keeping. “When did I last order her food? When’s her next checkup?”he mutters, flipping through papers.
Fluffy barks for attention, and Ben sighs. He sets the papers aside, promising to figure out a better system—later.

## Business Requirement: Create a software to track upcoming and completed pet care tasks. 

## Use Cases: 
###  UC1: Record upcoming care tasks.
> * FR1a: Add care task category (to pick from). (Medium) - user will be picking task from a list of categories, if there is a new type of task it would be nice to be able to add it, but all initial needed tasks will be present).
> * FR1b: Add upcoming care task (with date). (High - purpose of the app is to be able to add what task are coming up in the future.)
> * FR1c: Store upcoming care tasks in persistent storage. (High - need to store data so that user can view what their edits have been.)
###  UC2: Record completed care tasks.
> * FR2a: Mark care task as completed. (High - Need to be able to take task from upcoming list to completed list so that user can remember task was completed.)
> * FR2b: Add completed care task (if not in upcoming care task list). (High -  there might be some tasks that are already completed and not on the upcoming that the user will want to input (a backlog of the events)).
> * FR2c: Store completed care tasks in persistent storage. (High - if the data isn't stored then one can't look up what they have entered. )
###  UC3: View upcoming care tasks. 
> * FR3a: Display upcoming care tasks. (High - Vital to fulfill the business requirement, one has to see what they have entered.)
> * FR3b: Display upcoming care tasks only for selected user. (Low - As there are multiple owners for one dog dividing responsibilities would be good for communication, but the app still works for tis purpose without it.)
###  UC4: View history of completed care tasks. 
> * FR4a: Display completed care tasks. (High - main part of the business requirement to see what care tasks have been completed.)
> * FR4b: Sort completed care tasks by category. (Low - Nice to have as the list of completed tasks grows, but not important for the initial version where tracking is just starting.)
###  UC5: Record user who is responsible for upcoming care task or who completed care task. 
> * FR5a: Create user profile (Medium - a nice to have for being able to see who added what tasks, but not necessary for being able to track tasks.)
> * FR5b: Save user name with completed tasks (Low - nice to have, but not necessary for the main business requirement or any other functional requirements. )
> * FR5c: Save user name with upcoming tasks (Medium - it would make it more user friendly, but the main purpose of the app (tracking tasks) works without it, it is necessary for FR3b.)

## Non-Functional Requirement:
* Usability: A trained user should be able to log an upcoming task in under 3 minutes 90% of the time. 

## Prioritization
* **UC1: Record upcoming care tasks.** (_High_ : - user need to be able to input what tasks are coming up). 
> * **FR1a: Add care task category (to pick from).** (_Medium_ : user will be picking task from a list of categories, if there is a new type of task it would be nice to be able to add it, but all initial needed tasks will be present).
> * **FR1b: Add upcoming care task (with date).** (_High_ : purpose of the app is to be able to add what task are coming up in the future.)
> * **FR1c: Store upcoming care tasks in persistent storage.** (_High_ : need to store data so that user can view what their edits have been.)
 * **UC2: Record completed care tasks.** (_High_ : User needs to be able to record what tasks they have completed so that they can check)
> * **FR2a: Mark care task as completed.** (_High_ : Need to be able to take task from upcoming list to completed list so that user can remember task was completed.)
> * **FR2b: Add completed care task (if not in upcoming care task list).** (_High_ : there might be some tasks that are already completed and not on the upcoming that the user will want to input (a backlog of the events)).
> * **FR2c: Store completed care tasks in persistent storage.** (_High_ : if the data isn't stored then one can't look up what they have entered. )
 * **UC3: View upcoming care tasks.** (_High_ : User requires ability to view what tasks they have previously entered to be completed.) 
> * **FR3a: Display upcoming care tasks.** (_High_ : Vital to fulfill the business requirement, one has to see what they have entered.)
> * **FR3b: Display upcoming care tasks only for selected user.** (_Low_ : As there are multiple owners for one dog dividing responsibilities would be good for communication, but the app still works for tis purpose without it.)
 * **UC4: View history of completed care tasks.** (_High_ : it is important that user be able to see the tasks completed and their time/ date)
> * **FR4a: Display completed care tasks.** (_High_ : main part of the business requirement to see what care tasks have been completed.)
> * **FR4b: Sort completed care tasks by category.** (_Low_ : Nice to have as the list of completed tasks grows, but not important for the initial version where tracking is just starting.)
 * **UC5: Record user who is responsible for upcoming care task or who completed care task.** (_Medium_ : Multiple owners for the dog, nice to keep track of who is responsible for certain care tasks.)
> * **FR5a: Create user profile** (_Medium_ : a nice to have for being able to see who added what tasks, but not necessary for being able to track tasks.)
> * **FR5b: Save user name with completed tasks** (_Low_ : nice to have, but not necessary for the main business requirement or any other functional requirements. )
> * **FR5c: Save user name with upcoming tasks** (_Medium_ : it would make it more user friendly, but the main purpose of the app (tracking tasks) works without it, it is necessary for FR3b.)
 * **Other** 
> * **Non-Functional Requirement** : A trained user should be able to log an upcoming task in under 3 minutes 90% of the time. (_Low_ : This non-functional user requirement is important because if it takes too long to enter in data, it is less likely to be actually used by the user. 

## Constraints:
* The UI will be console-based.
* Use latest version of dotnet (10 currently)
