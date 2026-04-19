# EventTracker — User Documentation

EventTracker is a console-based application for organizing events, volunteers, tasks, and tools through a simple menu-driven interface. All data is saved automatically — no manual save step required.

---

## Table of contents

- [Features overview](#features-overview)
- [Events](#events)
- [Volunteers](#volunteers)
- [Tasks](#tasks)
- [Tools](#tools)
- [Reports](#reports)
- [Data storage](#data-storage)
- [Limitations](#limitations)

---

## Features overview

| Area | What you can do |
|------|-----------------|
| Events | Create events with a volunteer cap; delete events when no longer needed |
| Volunteers | Register volunteers and assign each one an event, task, and tool |
| Tasks | Maintain a reusable catalog of tasks available for assignment |
| Tools | Maintain a reusable catalog of tools available for assignment |
| Reports | View all volunteer assignments or check sign-up counts per event |

---

## Events

Events are the top-level containers for volunteer sign-ups. Each event has a name and a maximum volunteer capacity.

### Add an event

1. From the main menu, select **Add Event**.
2. Enter a name for the event.
3. Set the maximum number of volunteers allowed.

> **Note:** Once an event reaches its volunteer cap, no new volunteers can be added to it. You must either raise the cap or use a different event.

### Delete an event

1. From the main menu, select **Delete Event**.
2. Choose the event to remove.

> **Warning:** Deleting an event does not warn you if volunteers are already assigned to it. Review your volunteer list before removing an event.

---

## Volunteers

Each volunteer is linked to one event, one task, and one tool at the time of registration.

### Requirements before adding a volunteer

All of the following must exist in the system:

- At least one event
- At least one task
- At least one tool
- The chosen event must not be at maximum capacity

### Add a volunteer

1. From the main menu, select **Add Volunteer**.
2. Enter the volunteer's name.
3. Select an event from the available list.
4. Select a task for the volunteer.
5. Select a tool for the volunteer.

### Delete a volunteer

1. From the main menu, select **Delete Volunteer**.
2. Choose the volunteer to remove.

> **Warning:** There is no confirmation prompt before deletion. Removed volunteers cannot be recovered without re-entering their information.

---

## Tasks

Tasks describe the role or duty a volunteer will perform at an event.

### Add a task

1. From the main menu, select **Add Task**.
2. Enter a name for the task.

The task is immediately available for volunteer assignment.

### Delete a task

1. From the main menu, select **Delete Task**.
2. Choose the task to remove.

> **Note:** Existing volunteer assignments that reference a deleted task are not updated.

---

## Tools

Tools represent equipment or resources assigned to a volunteer for their task.

### Add a tool

1. From the main menu, select **Add Tool**.
2. Enter a name for the tool.

The tool is immediately available for volunteer assignment.

### Delete a tool

1. From the main menu, select **Delete Tool**.
2. Choose the tool to remove.

> **Note:** Existing volunteer assignments that reference a deleted tool are not updated.

---

## Reports

Reports always reflect the current state of your saved data.

### Complete report

Displays every volunteer alongside their assigned event, task, and tool. Select **Generate Complete Report** from the main menu.

### Total sign-ups

Displays the number of volunteers currently registered for a selected event. Select **Show Total Sign Ups**, then choose an event.

---

## Data storage

EventTracker uses plain text files to persist all data automatically. No database or configuration is required.

| File | Contents |
|------|----------|
| `events.txt` | Event names and capacities |
| `volunteers.txt` | Volunteer records with assignments |
| `tasks.txt` | Task catalog |
| `tools.txt` | Tool catalog |

Files are read on startup and written on every change. **No manual save is needed.**

Keep all files in the same directory as the application. Deleting or renaming them will cause data loss.

---

## Limitations

| Limitation | Detail |
|------------|--------|
| No duplicate validation | The same name can be entered more than once for events, volunteers, tasks, or tools |
| No search or filtering | You cannot search for specific records within the app; use the complete report instead |
| No deletion warnings | Deleting a task or tool does not flag volunteers already assigned to it |
| No undo | Deleted records must be re-entered manually |
