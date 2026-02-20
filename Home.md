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
### * UC1: Record upcoming care tasks.
> * FR1a: Add upcoming care task. (High)
> * FR1b: Add care task category. (High)
> * FR1c: Store upcoming care tasks in persistent storage. (High)
### * UC2: Record completed care tasks.
> * FR2a: Mark care task as completed. (High)
> * FR2b: Add completed care task. (High)
> * FR2c: Store completed care tasks in persistent storage. (High)
### * UC3: View upcoming care tasks. 
> * FR3a: Display upcoming care tasks. (High)
> * FR3b: Display upcoming care tasks only for selected user. (Low)
### * UC4: View history of completed care tasks. 
> * FR4a: Display completed care tasks. (High)
> * FR4b: Sort completed care tasks by category. (Low)
### * UC5: Record user who is responsible for upcoming care task or who completed care task. 
> * FR5a: Create user profile (Medium)
> * FR5b: Remove user profile (Medium)
> * FR5c: Save user name with completed tasks (Medium)
> * FR5d: Save user name with upcoming tasks (Medium)

## Non-Functional Requirement:
* Usability: A trained user should be able to log an upcoming task in under 3 minutes 90% of the time. 

## Constraints:
* The UI will be console-based.
* Use latest version of dotnet (10 currently)
