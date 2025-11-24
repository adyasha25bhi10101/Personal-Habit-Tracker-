
The purpose of this project is to create a simple, console-based application to help users *track and monitor their personal habits*. The core problem addressed is the need for a basic digital tool that allows users to define habits, record their completion, and view their overall progress without the complexity of a full-fledged database or graphical interface.

 Scope of the Project
The scope of this initial project is limited to a *minimum viable product (MVP)* focusing on core habit tracking functionality.

* *Data Storage:* Data is stored *in-memory* within a Python list of dictionaries (habits). Data *will be lost* when the program ends.
* *User Interface:* The interface is strictly *command-line/console-based*, utilizing simple text input and output.
* *Functionality:* It includes adding new habits, marking an existing habit as done (incrementing a counter), and listing all recorded habits with their completion counts.
* *Constraints:* There is no functionality for data persistence (saving to a file), modifying/deleting habits, or providing advanced reporting (e.g., streaks, frequency checking against the stated goal).
🧑‍💻 Target Users
This tool is primarily designed for:

* *Beginner Programmers/Students:* Those learning fundamental Python concepts (functions, lists, dictionaries, basic I/O, loops) who want a simple, practical project to practice.
* *Individuals Needing Minimalist Tracking:* Users who prefer a quick, no-frills method for counting how many times they've performed a habit (e.g., "Read 5 times," "Exercised 10 times") without needing complex scheduling or reminders.
✨ High-Level Features
The application provides the following core features:

1.  *Habit Creation:* Users can input a habit's *name* and its intended *frequency* (e.g., "daily" or "weekly").
2.  *Tracking/Marking:* Users can select an existing habit and *increment a "done" counter*, marking that the habit has been completed for that period.
3.  *Viewing Progress:* Users can *list all recorded habits*, showing the habit name, its frequency, and the total count of times it has been marked as done.
4.  *Menu-Driven Interface:* The application runs in a continuous loop, providing a simple *menu* for navigating between the main functions.
