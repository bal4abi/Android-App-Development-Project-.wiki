## Introduction

While the App Design and Development Wiki focuses on the application's interface and development process, this guide focuses on how Priorify Hub organizes and stores task information using SQLite.

Databases allow applications to save, organize, retrieve, and manage information. Understanding how databases work helps developers choose an appropriate storage method and design applications that can manage information reliably.

This guide introduces basic database concepts, explains why SQLite is suitable for Priorify Hub, and demonstrates common SQL commands used to manage task information.

## Step 1: Understand the Purpose of a Database

Applications often need to store information so users can access it again later. Without a database or another form of persistent storage, information entered into an application may be lost when the application closes.

A database provides an organized way to store and retrieve information. For example, a task management application needs to remember task titles, due dates, priority levels, and completion status.

For Priorify Hub, a database allows users to save their tasks and access them when they reopen the application. It also makes it possible to update or remove task information when needed.

## Step 2: Choose a Database for Android

Choosing a database involves considering factors such as storage requirements, performance, security, and whether the application needs internet access.

SQLite is a lightweight database that allows Android applications to store information directly on a device. Unlike databases that require a separate server, SQLite works locally within the application.

SQLite is appropriate for Priorify Hub because the application is designed to manage personal tasks without requiring an internet connection. It also provides the basic database operations needed to add, retrieve, update, and delete task records.

## Step 3: Understand Database Structure

A relational database organizes information into tables. Each table contains rows and columns that help keep related information organized.

Here are some basic database terms:

- **Database:** A collection of organized information.
- **Table:** A structure used to store related information.
- **Row:** A single record in a table.
- **Column:** A category of information stored in a table.
- **Primary Key:** A unique identifier assigned to each record.

Understanding these terms makes it easier to design a database and work with SQL commands.

## Step 4: Design the Priorify Hub Database

Before creating a database table, developers need to identify what information the application needs to store.

Priorify Hub uses task information to help users organize their responsibilities. A basic task table can include the following columns:

| Column | Description |
|---|---|
| id | Unique identifier for each task |
| title | Name or description of the task |
| due_date | Date the task is due |
| priority | Task priority (High, Medium, or Low) |
| completed | Indicates whether the task is complete |

**Example: Priorify Hub Tasks Table**

| ID | Task | Due Date | Priority | Completed |
|---|---|---|---|---|
| 1 | Finish assignment | 2026-11-25 | High | 0 |
| 2 | Buy groceries | 2026-11-26 | Low | 0 |
| 3 | Study for exam | 2026-11-28 | Medium | 1 |

In this example, the completed column uses 0 to represent an incomplete task and 1 to represent a completed task.

This structure provides a simple way to organize the information needed by Priorify Hub.

## Step 5: Create a SQLite Table

SQLite uses SQL (Structured Query Language) to create and manage database tables.

The following SQL statement creates a table named `tasks`:

```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    due_date TEXT,
    priority TEXT,
    completed INTEGER
);
```

Each column has a data type that determines what kind of information it stores.

- `INTEGER` stores whole numbers.
- `TEXT` stores text information.
- `PRIMARY KEY` identifies each record uniquely.
- `AUTOINCREMENT` automatically generates a new ID when a record is added.

The table provides a structure for storing task information in the Priorify Hub database.

## Step 6: Add and Retrieve Records

After creating a table, information can be added and retrieved using SQL commands.

### Add a Task

The `INSERT INTO` command adds a new record to a table.

```sql
INSERT INTO tasks
(title, due_date, priority, completed)
VALUES
('Finish assignment', '2026-11-25', 'High', 0);
```

This command adds a new task with a title, due date, priority level, and incomplete status.

### Retrieve Saved Tasks

The `SELECT` command retrieves information from a database.

```sql
SELECT * FROM tasks;
```

This command displays all records stored in the tasks table.

Developers can also retrieve specific information by selecting individual columns or using conditions.

For example:

```sql
SELECT * FROM tasks
WHERE priority = 'High';
```

This command retrieves only tasks with a high priority level.

## Step 7: Update and Delete Records

Database information may need to be changed or removed as users manage their tasks.

### Update a Task

The `UPDATE` command changes information in an existing record.

```sql
UPDATE tasks
SET completed = 1
WHERE id = 1;
```

This command changes the completion status of the task with an ID of 1.

### Delete a Task

The `DELETE` command removes a record from a table.

```sql
DELETE FROM tasks
WHERE id = 1;
```

This command removes the task with an ID of 1.

The `WHERE` condition identifies which record should be changed or removed. Without it, an update or delete operation could affect every record in the table.

## Step 8: Test Database Operations

Testing helps developers determine whether a database is storing and retrieving information correctly.

For Priorify Hub, basic database tests include:

- Add a new task and verify that it appears in the task list.
- Close and reopen the application to check whether the task remains saved.
- Change a task's priority and verify that the update is stored.
- Mark a task as complete and verify that its completion status changes.
- Delete a task and verify that it no longer appears in the database.

These tests help identify problems with database operations and confirm that information is being handled as expected.

## Step 9: Understand Database Security and Digital Forensics

Databases can contain information that helps investigators understand activity within an application. Stored records and available timestamps may provide useful evidence during digital investigations.

Digital forensics involves collecting and examining digital information to understand events or investigate potential incidents. For example, examining an application's database may help investigators identify stored information and determine how an application was being used (Grover, 2013).

Developers should also consider how information is protected. Android provides private application storage that helps prevent other applications from accessing internal files. However, additional security measures may be necessary depending on the type of information being stored.

For Priorify Hub, protecting users' personal and work-related tasks is an important consideration. Although task information may not always be highly sensitive, it can still contain details about users' schedules and responsibilities.

## References

Android Developers. (n.d.). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.). *Guide to app architecture*. https://developer.android.com/topic/architecture

Dhaduk, H. (2022, May 19). *How to choose the right mobile app database for your application*. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/

Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation, 10*(Suppl.), S12–S20. https://doi.org/10.1016/j.diin.2013.06.002