This page explains how to download, install, and run the EventTracker application.

# Downloading the Application

Clone the repository using:

```git clone <repository-url>```

Or download the project as a ZIP file and extract it

# Prerequisites

* [.NET SDK (version 6.0 or higher) must be installed](https://dotnet.microsoft.com/en-us/download/dotnet?cid=getdotnetcorecli)
* A command line terminal (Command Prompt, PowerShell, or terminal on macOS/Linux)

# Setup

Open a terminal in the project folder

Navigate to the project folder containing the .csproj file:

```cd CS690-FinalProject/EventTracker/EventTracker```

Restore dependencies using:

```dotnet restore```

Install required package:

```dotnet add package Spectre.Console```

Run:

```dotnet run```

# File Storage
* The application stores data in the following files:
* * events.txt
* * volunteers.txt
* * tasks.txt
* * tools.txt

# File Formats
* events.txt → EventName|MaxVolunteers
* volunteers.txt → Name|Event|Tool|Task
* tasks.txt → TaskName
* tools.txt → ToolName

# Notes

* Files are created automatically if they do not exist
* Deleting these files will reset all stored data

# Compatibility
* Windows
* macOS
* Linux