# Scenario
A Day in the Life of Noah

### Morning

Noah starts his day reviewing an email from a local charity. They’re organizing a weekend park cleanup and need volunteers. “How many people do we already have signed up?” he wonders, flipping through a stack of paper sign-up sheets.


### Late Morning

At a coffee shop, Noah meets with the charity coordinator, who asks about the tools they’ll need for the cleanup. Noah scribbles down the list on a napkin but later realizes he’s already misplaced similar notes from their last meeting. “I need a better way to track these details,” he sighs.


### Lunch

During lunch, Noah chats with a friend who mentions they’re available to volunteer on Saturday. “Sign me up,” they say. Noah nods but struggles to remember if he’s already assigned people to tasks like distributing supplies or managing the trash bins.


### Afternoon

Later, Noah gets a call from another volunteer asking about their assigned role. He flips through his notes but doesn’t have an answer. “If I had a system to assign and track roles, this wouldn’t be so chaotic,” he thinks.


### Evening

At the end of the day, Noah reflects on how important these community events are to him. “If I could manage volunteers, track tasks, and keep everything organized in one place, we could make a bigger impact,” he resolves.

# Business Requirement
Create a software that assists with managing volunteers, tracking tasks, and keeping everything organized in a single place to reduce clutter and errors for event staff and coordinators.

# Use Cases
* UC1: Event management
* * FR1: Create, update, delete event - https://github.com/Tryj0hh/CS690-FinalProject/issues/1
* * FR2: Add volunteers to specific events - https://github.com/Tryj0hh/CS690-FinalProject/issues/11
* * NFR1: Should be able to handle 10 events at a time without performance degradation - https://github.com/Tryj0hh/CS690-FinalProject/issues/7

* UC2: Volunteer registration
* * FR1: Add, update, delete volunteer - https://github.com/Tryj0hh/CS690-FinalProject/issues/2
* * FR2: Allow volunteers to register themselves - https://github.com/Tryj0hh/CS690-FinalProject/issues/12
* * NFR1: The program should allow managers to update volunteer records within 3 clicks of the main dashboard - https://github.com/Tryj0hh/CS690-FinalProject/issues/8
* * NFR2: You should be able to update volunteer information on the go (phone, tablet, remote, etc.) - https://github.com/Tryj0hh/CS690-FinalProject/issues/8

* UC3: Task assignment
* * FR1: Assign tasks to volunteers - https://github.com/Tryj0hh/CS690-FinalProject/issues/3
* * FR2: Assign specific tools for specific tasks - https://github.com/Tryj0hh/CS690-FinalProject/issues/4
* * NFR1: Tasks should be updated immediately - https://github.com/Tryj0hh/CS690-FinalProject/issues/9

* UC4: Tool management
* * FR1: Maintain tool list - https://github.com/Tryj0hh/CS690-FinalProject/issues/5
* * FR2: View which tools are associated with which tasks and events - https://github.com/Tryj0hh/CS690-FinalProject/issues/14

* UC5: Reporting
* * FR1: View volunteers, Events they will attend, their specific tasks, and tools they will need - https://github.com/Tryj0hh/CS690-FinalProject/issues/6
* * FR2: Allows volunteers to see their assigned task after logging in - https://github.com/Tryj0hh/CS690-FinalProject/issues/13
* * NFR1: Interface must follow consistent layout for non-technical users - https://github.com/Tryj0hh/CS690-FinalProject/issues/10

# Prioritization
Prioritization of issues for this program are based on which features will get the program running at a minimal level. This includes being able to create an event and add a volunteer to said event. Following these initial features, the next priority level focuses on features that will add more usability to the program. This includes managing tasks and making the interface easier to use. The lowest priority features are centered around non-mangers using the program, primarily volunteers registering themselves and allowing volunteers to view the specific tasks they are assigned.

# Constraints
* The UI will be console-based.
* Must use dotnet latest version (10 currently)

# Prototype
<img width="1261" height="738" alt="image" src="https://github.com/user-attachments/assets/5adee0ce-8706-415a-b927-8183cfedccbe" />
