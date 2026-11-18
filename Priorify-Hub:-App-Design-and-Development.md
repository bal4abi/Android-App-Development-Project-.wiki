## Project Overview

Priorify Hub is an Android task management app designed to help students and working adults organize their responsibilities by priority and due date. The goal is to provide a simple interface that makes managing daily tasks easier.

This Wiki explains the steps involved in planning an application's design and how these concepts are applied to Priorify Hub.

## Step 1: Apply App Design Principles

Before developing an app, it is important to consider how easily users can understand and interact with its features. Babich (2018) explains that familiar design patterns make applications easier to understand because users already know how common features work.

When planning an interface, developers should consider the following:

- **Navigation:** Use familiar buttons and icons so users can easily move through the app.
- **Visual design:** Choose colors and fonts that make information easy to read.
- **Accessibility:** Use appropriate contrast and text labels so users do not have to rely on color alone.
- **Organization:** Keep screens simple to reduce cognitive load (Google, n.d.-a).

### Applying These Concepts to Priorify Hub

Priorify Hub uses familiar buttons and navigation icons to make the interface easier to understand. Checkboxes allow users to mark tasks as completed.

Tasks are organized into red, yellow, and green priority sections, with text labels to identify each level. Dark text on light backgrounds also helps improve readability.

The app's design includes two main screens to keep its features organized and easy to navigate.

## Step 2: Understand Users and Plan Interactions

Before designing the interface, developers should identify who will use the app and what they need from it. Google (n.d.-c) explains that understanding different types of users helps developers avoid designing an application based only on their own preferences.

Google's conversation design guidelines explain how developers can plan interactions around the needs of users. Topics include user personas and conversation flow, along with guidance on how an application should communicate with users. The guidelines also address visual components and error handling. Testing helps developers identify areas where interactions can be improved.

For Priorify Hub, this involves:

- **Identifying users:** Students managing assignments and working adults organizing responsibilities.
- **Planning navigation:** Making it easy to move between the task management and calendar screens.
- **Using clear instructions:** Keeping labels and buttons simple and consistent.
- **Handling errors:** Planning how the app responds when a user tries to add a task without entering a name.
- **Testing interactions:** Checking that buttons work correctly and users can navigate between screens.

Although Priorify Hub does not use voice interaction, these principles can still help make its interface easier to understand.

## Step 3: Follow a Development and Testing Process

Google's Interactive Canvas walkthrough demonstrates how an application's interface connects with its functionality. It also emphasizes the importance of testing during development (Google, n.d.-b).

The same general process can be applied when developing an Android application:

1. **Plan the application:** Identify its purpose and determine which features users will need.
2. **Create a wireframe:** Sketch the layout to decide where interface elements should be placed.
3. **Build the interface:** Use development tools to create the planned screens.
4. **Connect functionality:** Make sure the interface responds correctly to user actions.
5. **Test and improve:** Check for errors and make changes when needed.

### Applying This Process to Priorify Hub

The development process for Priorify Hub began with identifying the app's main features. Wireframes were then created to plan the layout before coding. The application is being developed in Android Studio using Java.

The development process includes connecting the task fields and priority selections to their intended functions. The calendar screen and task completion features also need to work as planned.

Google's walkthrough focuses on Interactive Canvas rather than standard Android development. However, it provides a useful example of how an interactive application can be developed and tested.

## Step 4: Consider Infrastructure and Reliability

App development also involves planning how information will be stored and how the application will continue working reliably. Aravamudhan (2020) explains that infrastructure should address security and continuous improvement. Monitoring and failure recovery are also important considerations.

Developers should plan how to protect user information and prevent data loss. They should also consider how problems will be identified and corrected when they occur.

For Priorify Hub, these considerations are important because users need reliable access to their tasks and due dates. As development continues, protecting stored information will be an important part of the app's design.

## Step 5: Create and Review Wireframes

Wireframes provide a visual outline of an application's layout before development begins. They help developers organize features and identify possible navigation problems.

Two wireframes were created to plan the layout and navigation of Priorify Hub.

### Main Task Management Screen

<img width="300" height="300" alt="Priorify Hub Main Screen" src="https://github.com/user-attachments/assets/02d06ce4-a7ed-4a06-805c-7bdd837dae3a" />

The main screen allows users to enter tasks and select a priority level. A calendar icon provides access to due date selection.

Tasks are organized under color-coded priority headings. Checkboxes allow users to mark tasks as completed.

This design keeps the main task management features together so users can access them without moving through multiple screens.

### Calendar Screen

<img width="300" height="300" alt="Priorify Hub Calendar Screen" src="https://github.com/user-attachments/assets/a26770c3-62ce-475d-83a1-81d906865f35" />

The calendar screen provides a separate view for reviewing tasks and their due dates. It uses the same priority colors as the main screen to maintain consistency.

A back arrow allows users to return to the task management screen.

Reviewing these wireframes helps identify where important features should be placed and how users will navigate between screens.

## Conclusion

Understanding app design helps developers create applications that are easier to use and better suited to their users' needs. Following a structured design process can help identify problems before development is complete.

For Priorify Hub, these steps provide a foundation for an organized interface that considers accessibility and reliable performance.

## References

Aravamudhan, S. (2020, April). *10 key digital infrastructure considerations*. Cognizant 20-20 Insights. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Babich, N. (2018, April 30). *The beginner's guide to Android app design*. Mockplus. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.-a). *Design guidelines (Dialogflow)*. Google for Developers. https://developers.google.com/assistant/df-asdk/interactivecanvas/design/guidelines

Google. (n.d.-b). *Build an Interactive Canvas Action for Google Assistant with Actions Builder*. Google Codelabs. https://codelabs.developers.google.com/codelabs/builder-canvas

Google. (n.d.-c). *What is conversation design?* Google for Developers. https://developers.google.com/assistant/conversation-design/what-is-conversation-design
