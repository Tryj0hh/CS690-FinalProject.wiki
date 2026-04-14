EventTracker is a console-based application used to manage events, volunteers, tasks, and tools. It allows users to organize volunteer assignments through a simple menu-driven interface.

# Features

## Events

* Add Event: Create a new event with a maximum volunteer capacity
* Delete Event: Remove an existing event

## Volunteers

* Add Volunteer:
Enter volunteer name
Select an event
Select a task
Select a tool
* Delete Volunteer: Remove a volunteer from the system

**Requirements for adding a volunteer**

* At least one event must exist
* At least one task must exist
* At least one tool must exist
* Event must not be at max capacity

## Tasks

* Add Task: Create a new task
* Delete Task: Remove an existing task

## Tools

* Add Tool: Create a new tool
* Delete Tool: Remove an existing tool

## Reports

* Generate Complete Report: Displays all volunteers with their assigned event, task, and tool
* Show Total Sign Ups: Displays total number of volunteers for a selected event

# Data Storage
All data is automatically saved and loaded using local text files:
* events.txt
* volunteers.txt
* tasks.txt
* tools.txt

# Notes

* No manual saving is required
* Data persists between runs
* Reports reflect current stored data

# Limitations

* No duplicate validation
* No search or filtering functionality