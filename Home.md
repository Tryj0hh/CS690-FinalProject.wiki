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
Noah requires a centralized event management system to reduce errors associated with pen-and-paper tracking, improve resource and task allocation, streamline volunteer registration and event report generation, and ensure operational efficiency.

# Use Cases
* UC1: Create and manage events
* * FR1: The system shall allow managers to create, update, delete events - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/1)
* * FR2: The system shall allow managers to set a maximum number of volunteers for an event - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/11)
* * NFR1: The system should be able to handle 10 events at a time without performance degradation - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/7)

* UC2: Register and manage volunteers
* * FR1: The system shall allow managers to add, update, delete volunteers - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/2)
* * FR2: The system shall not allow more sign ups when all volunteer slots have been filled - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/12)
* * NFR1: The system shall support updating volunteer information from mobile devices, tablets, and desktop browsers - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/8)

* UC3: Assign roles and tasks
* * FR1: The system shall allow managers to assign tasks to volunteers - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/3)
* * FR2: The system shall show managers which tasks are unallocated - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/4)
* * FR3: The system shall allow managers to add, update, delete tasks - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/15)
* * NFR1: The system should update task allocation within 3 seconds of submission - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/9)

* UC4: Manage resources and tools
* * FR1: The system shall allow managers to maintain a tool list - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/5)
* * FR2: The system shall allow tool allocation during task creation - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/14)

* UC5: Create reports and summaries
* * FR1: The system shall create a report showing volunteer names, Events they will attend, their specific tasks, and tools they will need - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/6)
* * FR2: The system shall allow managers to view total sign ups for a specific event - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/13)
* * NFR1: The system reporting interface must follow consistent layout for non-technical users - [Issue](https://github.com/Tryj0hh/CS690-FinalProject/issues/10)

# Prioritization
Prioritization of issues for this program is based on the significance of these specific issue to the use of the program. High priority issues are seen as significant requirements for the system to function. Without these functions, the program would not run in any useful capacity. Medium priority issues are functions that will make the program easier to use and will increase the quality of the program over bare-minimum function. Low priority issues are seen as important to the overall program, but not required during the initial iterations of the program.

# Constraints
* The UI will be console-based.
* Must use dotnet latest version (10 currently)

# Prototype
<img width="924" height="691" alt="image" src="https://github.com/user-attachments/assets/8146b06d-2747-44cc-b994-0a80802b95ad" />
