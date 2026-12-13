
# Priorify Hub: Formal Project Outline Report

## 1. Project Description

Priorify Hub is an Android application created to help students and employees keep track of their tasks, due dates, and priorities. The idea behind the app was to provide a more organized way to manage everyday responsibilities instead of having everything written down in the Notes app on a phone.

Users can add tasks, choose a due date, and assign each task a priority level. Tasks are separated into High, Medium, and Low priority sections. There is also a calendar screen where users can view tasks scheduled for a particular date.

My main goal was to create a task management app that is simple to use and gives users one place to keep their responsibilities organized.

### 1.1 Project Goals

- Develop an Android application using Java and XML.
- Give users a way to add tasks and set due dates.
- Organize tasks by High, Medium, and Low priority.
- Include a calendar to view tasks by date.
- Save task information directly on the device.
- Keep the layout simple and easy to navigate.

### 1.2 Target Users

- **Students:** Students often have several assignments, exams, projects, and other school responsibilities to keep track of. Priorify Hub gives them a way to organize these tasks and see which ones need attention first.
- **Employees:** Employees may have multiple work responsibilities, projects, and deadlines to manage. The app provides a place to keep these tasks organized and track upcoming due dates.

## 2. Problem Addressed

Many people use the Notes app on their phones to write down tasks, reminders, and deadlines. While this is a convenient way to keep information, notes can become cluttered over time. It can also be difficult to tell which tasks are more important or keep track of everything that needs to be completed.

Priorify Hub was created to make task organization a little easier. Instead of keeping tasks in separate notes, users can add them to one place, assign a priority, and set a due date. The calendar also gives users another way to keep track of scheduled tasks. This helps make daily responsibilities easier to manage.

## 3. Platform and Development Tools

Priorify Hub was developed for Android devices using the following tools and technologies:

- **Operating System:** Android
- **Development Environment:** Android Studio
- **Project Template:** Empty Views Activity
- **Programming Language:** Java
- **User Interface:** XML layouts
- **Wireframing Tool:** Justinmind
- **Data Storage:** SharedPreferences with JSON
- **Version Control and Documentation:** GitHub

Android Studio was used to build the application. Java and XML were used to develop the app's functionality and screen layouts. Justinmind was used to create digital wireframes during the design process.

## 4. Front-End and Back-End Support

### 4.1 Front End

The front end includes the screens and features users interact with when they open the app. It was created using XML layouts and Java activities.

The main files used for the app's screens include:

- `activity_main.xml` defines the main task screen.
- `activity_calendar.xml` defines the calendar screen.
- `MainActivity.java` handles adding tasks, selecting priorities and due dates, and displaying the task lists.
- `CalendarActivity.java` displays tasks based on the date selected by the user.

The main screen includes a task entry field, a due date button, priority options, and separate color-coded sections for High, Medium, and Low priority tasks. A calendar button opens the calendar screen.

### 4.2 Back End

For data storage, I originally considered using SQLite. However, I decided to use SharedPreferences with JSON instead. This allowed task information to be saved locally without setting up a separate database.

The `TaskStorage.java` class handles saving and retrieving the task information.

Each task stores the following information:

- ID
- Task name
- Priority
- Due date
- Completed status

The app does not depend on an external server or cloud database. All task information is stored locally on the device.

## 5. Functionality

The final version of Priorify Hub focuses on the main features needed for organizing and managing tasks.

### 5.1 Adding Tasks

Users can enter a task name, select a due date, and choose a priority level before adding the task to the list.

### 5.2 Priority Selection

Each task can be assigned one of three priority levels:

- **High:** Tasks that need more immediate attention.
- **Medium:** Tasks with a moderate level of priority.
- **Low:** Tasks that can be handled with less urgency.

Once added, tasks appear in separate color-coded sections based on their priority. This makes it easier to see how tasks are organized.

### 5.3 Marking Tasks Complete

Users can check off tasks once they have been completed. Completed tasks are removed from the active task list and are no longer shown on the calendar. Their information is still saved on the device, but the current version does not have a separate completed tasks screen.

### 5.4 Calendar View

The calendar screen allows users to select a date and see which tasks are scheduled for that day. Tasks are also grouped by priority so users can see what needs attention.

### 5.5 Local Data Storage

Task information is saved automatically using SharedPreferences with JSON. This allows users to close the app and return later without losing their saved tasks.

## 6. Design and Wireframes

The first wireframes for Priorify Hub were created on November 11, 2026. I started with hand-drawn sketches and also created digital wireframes using Justinmind. These designs helped plan the layout of the main task screen and calendar screen before development.

The original design included more features and a settings menu. As development continued, I decided to simplify the app and focus on its main purpose: adding tasks, organizing priorities, and keeping track of due dates.

The project design documentation includes:

- Original hand-drawn wireframes.
- Digital wireframes created in Justinmind.
- Screenshots of the completed main screen.
- Screenshots of the completed calendar screen.

The designs and screenshots show how the original idea changed as the app was developed and how the final layout compares to the earlier wireframes.

**Project Design Documentation:** [Priorify Hub GitHub Repository](https://github.com/bal4abi/Android-App-Development-Project-)

## 7. Development Timeline

- **v1.0 (October 2026):** Created the initial project outline.
- **v1.1 (November 11, 2026):** Completed the app design Wiki, hand-drawn and Justinmind wireframes, and finalized the app name, Priorify Hub.
- **v1.2 (November 22, 2026):** Changed the storage plan from SQLite to SharedPreferences with JSON to save tasks on the device.
- **v1.3 (December 1, 2026):** Reviewed the project outline and simplified the planned app features.
- **v1.4 (December 7, 2026):** Simplified the app design and developed the app using Java. This included task priorities, due dates, task completion, and local data storage.
- **v1.5 (December 13, 2026):** Made final adjustments and prepared the project for submission.

## 8. Future Improvements

There are a few features that could be added to Priorify Hub in future versions. Some of the original ideas were removed during development so I could focus on completing the main features first.

Possible improvements include:

- **Settings Menu:** Give users more control over app preferences, such as their default task priority and sorting order.
- **Completed Tasks:** Add a separate section where users can look back at tasks they have finished.
- **Reminders:** Include notifications for upcoming due dates.
- **Cloud Backup:** Give users the option to back up and restore their tasks across devices.

These are ideas for future development and are not part of the current version of the app.

## 9. Project Portfolio and Documentation

The Priorify Hub project files and supporting documentation are available through GitHub. The repository includes the project README, source code, APK, project ZIP, and QR code.

The GitHub Wiki contains additional project information, including the original wireframes, design documentation, development timeline, and final reflection.

- **GitHub Repository:** [Priorify Hub Project](https://github.com/bal4abi/Android-App-Development-Project-)
- **GitHub Wiki:** [Priorify Hub Project Wiki](https://github.com/bal4abi/Android-App-Development-Project-/wiki)

## Conclusion

Priorify Hub was developed to give students and employees a more organized way to keep track of everyday tasks and responsibilities. The final application allows users to add tasks, assign priorities, set due dates, mark tasks as complete, and view scheduled tasks on a calendar.

As the project progressed, I made changes to the original plans and focused on completing the most important features. The finished app is a simpler version of the original idea, but it provides the main functionality I set out to develop. This project also gave me practical experience with Android app development and the tools used to build and document an application.
