##  Project Overview

Priorify Hub is an Android task management app designed to help students and working adults organize their responsibilities by priority and due date. The goal is to provide a simple interface that makes managing daily tasks easier.

##  Applying App Design Concepts

Good app design focuses on usability, accessibility, and consistency. Babich (2018) explains that familiar design patterns make applications easier to understand because users already know how common features work.

Priorify Hub uses familiar buttons, checkboxes, and navigation icons. Tasks are organized into red, yellow, and green priority sections, with text labels to make each level easy to identify. The layout also uses dark text on light backgrounds to improve readability.

Google (n.d.-a) recommends keeping interfaces organized and responsive to reduce cognitive load. Priorify Hub uses two main screens to keep its features simple and easy to navigate.

##  Understanding Users and Conversation Design

Google (n.d.-c) explains that understanding different types of users helps developers design applications around their needs rather than personal preferences. Priorify Hub is designed for students managing assignments and working adults organizing their responsibilities.

Google's conversation design guidelines also cover several important topics and their roles in app design:

| Topic | Role in Priorify Hub |
|---|---|
| User requirements and personas | Identify the needs of students and working adults |
| System persona and language | Keep labels and instructions simple and consistent |
| Conversation flow | Plan how users move between screens |
| Conversational components | Use clear prompts, confirmations, and feedback |
| Error handling | Help users correct mistakes when entering tasks |
| Visual components and devices | Keep information readable on different screen sizes |
| Testing and improvement | Identify navigation and usability problems |

Although Priorify Hub does not use voice interaction, these concepts help guide how users interact with its interface.

##  Applying Google's Interactive Canvas Walkthrough

Google's Interactive Canvas walkthrough demonstrates how an application connects user input, interface design, and functionality. It also emphasizes testing an application throughout development (Google, n.d.-b).

Although Priorify Hub is developed using Android Studio and Java, the same general development concepts apply. I began by planning the app's features and creating wireframes before coding. The next steps involve connecting the interface to task management functions and testing whether users can add tasks, select priorities, and navigate between screens.

##  Infrastructure and Reliability

Aravamudhan (2020) explains that application infrastructure should consider security, monitoring, continuous improvement, and failure recovery. For Priorify Hub, this means planning ways to protect task information, prevent data loss, and keep the application working reliably.

##  Priorify Hub Wireframes

I created two wireframes to plan the layout and navigation of Priorify Hub.

### Main Task Management Screen

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/081198ca-501c-4ef0-9ad2-d8598323cbe5" />


The main screen allows users to enter tasks, select a priority level, and choose a due date. Tasks are organized under color-coded priority headings, and checkboxes allow users to mark tasks as completed.

### Calendar Screen

<img width="400" height="500" alt="Priorify Screen 2" src="https://github.com/user-attachments/assets/5ba45ee4-d6d6-4092-b8cf-3fd735855566" />

The calendar screen provides a separate view for reviewing tasks and their due dates. It uses the same colors and headings as the main screen to maintain consistency. A back arrow allows users to return to the task management screen.

These wireframes helped me organize the interface and decide how users would navigate the application before beginning development.

## Conclusion

Understanding app design helps developers create applications that are easy to use and meet users' needs. Applying these concepts to Priorify Hub helped me plan a simple interface while considering accessibility, navigation, and future improvements.

## References

Aravamudhan, S. (2020, April). *10 key digital infrastructure considerations*. Cognizant 20-20 Insights. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Babich, N. (2018, April 30). *The beginner's guide to Android app design*. Mockplus. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.-a). *Design guidelines (Dialogflow)*. Google for Developers. https://developers.google.com/assistant/df-asdk/interactivecanvas/design/guidelines

Google. (n.d.-b). *Build an Interactive Canvas Action for Google Assistant with Actions Builder*. Google Codelabs. https://codelabs.developers.google.com/codelabs/builder-canvas

Google. (n.d.-c). *What is conversation design?* Google for Developers. https://developers.google.com/assistant/conversation-design/what-is-conversation-design
