## Step 1: Plan the Application

Before developing an application, identify who will use it, what features it needs, and what information it will store.

Priorify Hub is designed to help students and working adults organize their responsibilities. Users can add tasks, set due dates, assign priority levels, and mark tasks as complete.

Planning these features helps determine what the application needs before coding begins.

## Step 2: Create Wireframes

A wireframe is a basic visual layout of an application. It shows where buttons, text fields, and other features will appear on the screen.

Wireframes help developers plan the application's layout before writing code. They also help identify what information needs to be stored in the database.

The following wireframes show the planned screens for Priorify Hub.

### Calendar Screen

The calendar screen allows users to view their tasks by due date.

<img width="300" alt="Priorify Hub Calendar Screen" src="https://github.com/user-attachments/assets/a26770c3-62ce-475d-83a1-81d906865f35" />

### Main Task Management Screen

The main screen allows users to add tasks, view priority levels, and mark tasks as complete.

<img width="300" alt="Priorify Hub Main Screen" src="https://github.com/user-attachments/assets/02d06ce4-a7ed-4a06-805c-7bdd837dae3a" />

## Step 3: Choose a Database

Applications need a way to store and retrieve information so users can access their data when needed.

Choosing a database involves considering factors such as storage, performance, security, and offline access.

SQLite is a database that allows Android applications to store information directly on a device without needing a separate database server.

SQLite is a good option for Priorify Hub because users can manage their tasks without needing an internet connection.

## Step 4: Understand Database Structure

SQLite organizes information into tables with rows and columns.

Here are some basic database terms:

- **Database:** A collection of organized information.
- **Table:** Where related information is stored.
- **Row:** One record in a table.
- **Column:** A category of information.
- **Primary Key:** A unique identifier for each record.

### Example: Priorify Hub Tasks Table

| ID | Task | Due Date | Priority | Completed |
|---|---|---|---|---|
| 1 | Finish assignment | 11/25/26 | High | No |
| 2 | Buy groceries | 11/26/26 | Low | No |
| 3 | Study for exam | 11/28/26 | Medium | Yes |

This example shows how task information could be organized in an SQLite database.

## Step 5: Create a Database Table

SQLite uses SQL (Structured Query Language) to manage information.

The following command creates a table named `tasks`:

```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    title TEXT,
    due_date TEXT,
    priority TEXT,
    completed INTEGER
);
```

The table includes columns for the task ID, title, due date, priority, and completion status.

## Step 6: Add and Retrieve Information

Once a table is created, information can be added and retrieved.

### Add a task

The `INSERT INTO` command adds a new record.

```sql
INSERT INTO tasks
(title, due_date, priority, completed)
VALUES
('Finish assignment', '2026-11-25', 'High', 0);
```

### View saved tasks

The `SELECT` command retrieves information from the table.

```sql
SELECT * FROM tasks;
```

This command displays all records stored in the tasks table.

## Step 7: Update and Delete Information

Information in a database can also be changed or removed.

### Update a task

The `UPDATE` command changes an existing record.

```sql
UPDATE tasks
SET completed = 1
WHERE id = 1;
```

This changes the completion status of the task with an ID of 1.

### Delete a task

The `DELETE` command removes a record.

```sql
DELETE FROM tasks
WHERE id = 1;
```

This removes the task with an ID of 1.

## Step 8: Test the Database

Testing helps determine whether information is being stored and retrieved correctly.

Basic tests include:

- Add a new task and verify that it appears.
- Close and reopen the application to check whether the task remains saved.
- Change a task's priority and verify the update.
- Mark a task as complete.
- Delete a task and verify that it no longer appears.

These tests help identify problems with database operations.

## Step 9: Consider Security and Digital Forensics

Databases can contain information that helps investigators understand activity within an application. Stored records and timestamps can provide useful evidence during digital investigations.

Developers should also protect the information stored in their applications. Android provides private storage for application databases, but additional security measures may be needed to protect sensitive information.

For Priorify Hub, protecting users' personal and work-related tasks is an important part of database design.

## References

Android Developers. (n.d.). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.). *Guide to app architecture*. https://developer.android.com/topic/architecture

Dhaduk, H. (2022, May 19). *How to choose the right mobile app database for your application*. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/

Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation, 10*(Suppl.), S12–S20. https://doi.org/10.1016/j.diin.2013.06.002
