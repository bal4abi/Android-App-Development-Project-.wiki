## Introduction

The App Design and Development Wiki explains how Priorify Hub is planned and how its interface is designed. This guide focuses on the database planned for the application and how SQLite will be used to store task information. A database gives an application a place to keep information so it is still available after the application closes. For Priorify Hub, this means users will be able to save their tasks and return to them later without having to enter everything again.

This guide introduces the basics of database design and explains why SQLite is a suitable option for Priorify Hub. It also demonstrates how SQL commands could be used to create a table and manage the task information stored in the application.

## Step 1: Understand the Purpose of a Database

Most applications need a way to remember information entered by the user. For example, a task management application needs to keep track of tasks even after someone closes the app. Without persistent storage, users could lose information when they leave the application. A database helps prevent this by keeping information saved so it can be accessed again.

For Priorify Hub, the database will store task details such as titles, due dates, and priority levels. It will also keep track of whether a task has been completed so users can return to their task list without starting over each time they open the application.

## Step 2: Choose a Database for Android

When choosing a database, developers need to consider what the application requires and how the stored information will be accessed. SQLite is a lightweight database that Android applications can use to store information directly on a device. It does not require a separate database server or an internet connection to work.

SQLite is a good choice for Priorify Hub because the application is intended to work as a simple task manager. Users should be able to save and manage their tasks even when they are offline. SQLite also supports the database operations needed for the application, including adding new tasks and changing or removing existing ones.

## Step 3: Understand Database Structure

A relational database organizes information into tables. Each table has columns that describe the information being stored and rows that represent individual records. For example, a task table could have separate columns for the task title, due date, and priority level. Each row would represent a different task.

Here are some common database terms:

- **Database:** A collection of related information.
- **Table:** A structure that holds information about a particular subject.
- **Row:** One record within a table.
- **Column:** A field that describes a specific type of information.
- **Primary Key:** A unique value used to identify each record.

Understanding these terms makes it easier to see how information is arranged before creating a database.

## Step 4: Design the Priorify Hub Database

Before creating a table, developers need to decide what information the application will need to save. Since Priorify Hub is a task management application, its database will need to account for the details users enter when creating a task. The proposed `tasks` table will include columns for the task ID, title, due date, priority level, and completion status.

The wireframes created in the earlier App Design and Development Wiki pages also help guide the database design. The task list, add-task form, and calendar view show what information Priorify Hub will need to collect or display. Details such as the task title, due date, priority level, and completion status will become columns in the proposed database table. Since the task list and calendar are intended to display the same tasks, they can use the same `tasks` table rather than storing duplicate information.

**Example: Proposed Priorify Hub Tasks Table**

| ID | Task | Due Date | Priority | Completed |
|---|---|---|---|---|
| 1 | Finish assignment | 2026-11-25 | High | 0 |
| 2 | Buy groceries | 2026-11-26 | Low | 0 |
| 3 | Study for exam | 2026-11-28 | Medium | 1 |

In this example, the completed column uses `0` for an unfinished task and `1` for a completed task. Each task has its own ID, which will help the application identify individual records when information needs to be changed or removed.

## Step 5: Create a SQLite Table

SQLite uses SQL (Structured Query Language) to work with database tables. One of the first steps in implementing the planned database will be creating a table that defines what information will be stored. The following SQL statement demonstrates how a table named `tasks` could be created:

```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    due_date TEXT,
    priority TEXT,
    completed INTEGER
);
```

Each column has a data type that determines what kind of information it holds.

- `INTEGER` is used for whole numbers.
- `TEXT` is used for text information.
- `PRIMARY KEY` makes the ID unique for each record.
- `AUTOINCREMENT` automatically assigns a new ID when another task is added.

Once implemented, this table will provide a structure for storing the task information entered into Priorify Hub.

## Step 6: Add and Retrieve Records

After creating a table, the next step will be adding information to it. SQL has commands that allow developers to enter new records and retrieve information that has already been saved.

### Add a Task

The `INSERT INTO` command adds a new record to a table. The following example demonstrates how a new task could be added to the Priorify Hub database:

```sql
INSERT INTO tasks
(title, due_date, priority, completed)
VALUES
('Finish assignment', '2026-11-25', 'High', 0);
```

This example adds a task with a title, due date, and high priority. The completed value is set to 0 because the task has not been finished.

### Retrieve Saved Tasks

The `SELECT` command retrieves information from a database. The following statement would display all records saved in the tasks table:

```sql
SELECT * FROM tasks;
```

Developers can also use `SELECT` to find tasks that meet a specific condition. For example, the following command would display only the tasks assigned a high priority:

```sql
SELECT * FROM tasks
WHERE priority = 'High';
```

This type of query could help Priorify Hub display tasks based on their assigned priority level.

## Step 7: Update and Delete Records

Users may need to make changes to their tasks after saving them. SQL provides commands for updating existing records or removing information that is no longer needed. These operations would allow Priorify Hub to reflect changes users make to their task lists.

### Update a Task

The `UPDATE` command changes information in an existing record. For example, the following statement demonstrates how the completion status of a task with an ID of 1 could be changed:

```sql
UPDATE tasks
SET completed = 1
WHERE id = 1;
```

The value changes from 0 to 1, indicating that the task has been completed.

### Delete a Task

The `DELETE` command removes a record from a table. The following statement demonstrates how a task with an ID of 1 could be removed:

```sql
DELETE FROM tasks
WHERE id = 1;
```

The `WHERE` condition is important because it identifies which record should be changed or removed. Without it, an update or delete command could affect every record in the table.

## Step 8: Test Database Operations

After the database is implemented, testing will help determine whether it works as expected. Testing can identify problems before they affect the application's users. For Priorify Hub, the planned tests will focus on making sure tasks remain saved and that changes made by users are reflected correctly.

Some basic database tests will include:

- Add a new task and check whether it appears in the task list.
- Close and reopen the application to see if the task is still saved.
- Change a task's priority and check whether the new value is stored.
- Mark a task as complete and verify that its completion status changes.
- Delete a task and check whether it has been removed.

These tests will help confirm that the application can save changes and retrieve the correct information when needed.

## Step 9: Understand Database Security and Digital Forensics

Database security is another part of application development that should not be overlooked. Information stored on a device may contain details that users do not want others to access. Android provides private application storage, which helps prevent other applications from accessing an app's internal files. However, developers may need additional security measures depending on the type of information being stored.

Databases can also be useful during digital investigations. Digital forensics involves examining information stored on electronic devices to better understand what happened. For example, an application's database may contain records that help investigators understand how the application was used (Grover, 2013).

For Priorify Hub, task information may include personal schedules or work-related responsibilities. Even though the application is not expected to store highly sensitive information, protecting user data will still be considered when designing its database.

## References

Android Developers. (n.d.). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.). *Guide to app architecture*. https://developer.android.com/topic/architecture

Dhaduk, H. (2022, May 19). *How to choose the right mobile app database for your application*. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/

Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation, 10*(Suppl.), S12–S20. https://doi.org/10.1016/j.diin.2013.06.002
