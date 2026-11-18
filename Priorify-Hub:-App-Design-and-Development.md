## 1. Project Overview

Priorify Hub is an Android task management app designed to help students and working adults organize their responsibilities by priority and due date. The goal is to provide a simple interface that makes managing daily tasks easier.

This Wiki explains the main steps involved in planning an application's design and how these concepts are applied to Priorify Hub.

## 2. Step 1: Apply App Design Principles

Before developing an app, it is important to consider usability, accessibility, and consistency. Babich (2018) explains that familiar design patterns make applications easier to understand because users already know how common features work.

When planning an interface, developers should consider the following:

- **Navigation:** Use familiar buttons and icons so users can easily move through the app.
- **Visual design:** Choose colors and fonts that make information easy to read.
- **Accessibility:** Use appropriate contrast and text labels so users do not have to rely on color alone.
- **Organization:** Keep screens simple to reduce cognitive load (Google, n.d.-a).

### Applying These Concepts to Priorify Hub

Priorify Hub uses familiar buttons, checkboxes, and navigation icons. Tasks are organized into red, yellow, and green priority sections, with text labels to identify each level. Dark text on light backgrounds also helps improve readability.

The app's design includes two main screens to keep its features organized and easy to navigate.

## 3. Step 2: Understand Users and Plan Interactions

Before designing the interface, developers should identify who will use the app and what they need from it. Google (n.d.-c) explains that understanding different types of users helps developers avoid designing an application based only on their own preferences.

Google's conversation design guidelines cover topics such as user personas, conversation flow, language, prompts, visual components, error handling, and testing. These concepts help developers plan how users will interact with an application and how it should respond to their actions.

For Priorify Hub, this involves:

- **Identifying users:** Students managing assignments and working adults organizing responsibilities.
- **Planning navigation:** Making it easy to move between the task management and calendar screens.
- **Using clear instructions:** Keeping labels and buttons simple and consistent.
- **Handling errors:** Planning how the app responds when a user tries to add a task without entering a name.
- **Testing interactions:** Checking that buttons, task entry, and navigation work as intended.

Although Priorify Hub does not use voice interaction, these principles can still help make its interface easier to understand.

## 4. Step 3: Follow a Development and Testing Process

Google's Interactive Canvas walkthrough demonstrates how user input, interface design, and application functionality work together. It also shows the importance of testing during development (Google, n.d.-b).

The same general process can be applied when developing an Android application:

1. **Plan the application:** Identify its purpose, users, and main features.
2. **Create a wireframe:** Sketch the layout and decide where buttons, fields, and navigation elements will go.
3. **Build the interface:** Use development tools to create the planned screens.
4. **Connect functionality:** Make sure the interface responds correctly to user actions.
5. **Test and improve:** Check for errors and make changes when needed.

### Applying This Process to Priorify Hub

The development process for Priorify Hub began with identifying the app's main features and creating wireframes before coding. The application is being developed in Android Studio using Java.

The development process includes connecting the task fields, priority selections, checkboxes, and calendar features to their intended functions.

Google's walkthrough focuses on Interactive Canvas rather than standard Android development, but it provides a useful example of planning, building, and testing an interactive application.

## 5. Step 4: Consider Infrastructure and Reliability

App development also involves planning how the application will store information and continue working reliably. Aravamudhan (2020) explains that infrastructure should consider security, monitoring, continuous improvement, and failure recovery.

When planning an app, developers should consider how to protect user information, prevent data loss, and identify problems that could affect performance.

For Priorify Hub, these considerations are important because users need reliable access to their tasks and due dates. As development continues, protecting stored information and preventing data loss will be important parts of the app's design.

## 6. Step 5: Create and Review Wireframes

Wireframes provide a visual outline of an application's layout before development begins. They help developers organize features and identify possible navigation problems.

Two wireframes were created to plan the layout and navigation of Priorify Hub.

### Main Task Management Screen

<img width="200" height="300" alt="image" src="https://github.com/user-attachments/assets/02d06ce4-a7ed-4a06-805c-7bdd837dae3a" />

The main screen allows users to enter tasks, select a priority level, and choose a due date. Tasks are organized under color-coded priority headings, and checkboxes allow users to mark tasks as completed.

This design keeps the main task management features together so users can access them without moving through multiple screens.

### Calendar Screen

<img width="200" height="300" alt="Priorify Screen 2" src="https://github.com/user-attachments/assets/a26770c3-62ce-475d-83a1-81d906865f35" />

The calendar screen provides a separate view for reviewing tasks and their due dates. It uses the same colors and headings as the main screen to maintain consistency.

A back arrow allows users to return to the task management screen.

Reviewing these wireframes helps identify where important features should be placed and how users will navigate between screens.

## Conclusion

Understanding app design helps developers create applications that are easy to use and meet users' needs. Following a design process that includes planning, wireframing, development, and testing helps identify problems early and improve the user experience.

For Priorify Hub, these steps provide a foundation for a simple interface while considering accessibility, navigation, and reliability.

## References

Aravamudhan, S. (2020, April). *10 key digital infrastructure considerations*. Cognizant 20-20 Insights. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Babich, N. (2018, April 30). *The beginner's guide to Android app design*. Mockplus. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.-a). *Design guidelines (Dialogflow)*. Google for Developers. https://developers.google.com/assistant/df-asdk/interactivecanvas/design/guidelines

Google. (n.d.-b). *Build an Interactive Canvas Action for Google Assistant with Actions Builder*. Google Codelabs. https://codelabs.developers.google.com/codelabs/builder-canvas

Google. (n.d.-c). *What is conversation design?* Google for Developers. https://developers.google.com/assistant/conversation-design/what-is-conversation-design
