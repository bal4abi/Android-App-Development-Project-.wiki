## Introduction

App developers must consider different perspectives when deciding which features to include in an application. One feature they may consider is Short Message Service (SMS). SMS is a text messaging system that lets phones send short messages over a cellular network. In Android development, SMS can be implemented through the built-in messaging app using an intent or through Android's `SmsManager` class, which allows an app to send messages directly (Suterwala, 2012; Tutorialspoint, n.d.). Sending messages directly requires the `SEND_SMS` permission, making user trust an important part of this design decision.

SMS is widely used because most cellular phones can already send and receive text messages. Users do not need to install anything extra, and they can receive messages even when an app is closed. Thornsby (2018) explains that calling and texting are sometimes overlooked because of newer technology, even though they remain useful features supported by nearly every Android phone. SMS gives apps another way to communicate with users and send reminders, invitations, and notifications through a method they already know.

## The Principles of Who, What, When, Where, How, and Why in App Design

The who, what, when, where, how, and why of app design help developers understand what is needed before they begin writing code.

- **Who:** The intended user could be a student, an employee, or a customer who needs timely information. Understanding the audience helps developers decide whether SMS would be useful.

- **What:** A short text message sent through the app, such as a reminder or invitation. Developers should consider what information is important enough to send.

- **When:** A message could be sent when an event approaches, such as a due date, or when the user selects a send button. Timing matters because reminders that arrive too late may not be helpful, while too many messages can become annoying.

- **Where:** Messages are sent from the user's phone through a cellular connection and delivered to the recipient's phone. Developers should consider whether telephony hardware should be required or optional and declare the appropriate requirements in the manifest (Thornsby, 2018).

- **How:** Developers can use an intent to open the built-in messaging app or use `SmsManager` to send messages directly. Direct sending requires the `SEND_SMS` permission and a runtime permission request. If permission is denied, the app should make the feature unavailable rather than crash (Suterwala, 2012; Tutorialspoint, n.d.).

- **Why:** SMS allows users to receive important information even when they are not actively using an application. Developers should explain why permission is needed and let users turn off messages to respect their privacy.

## How SMS Works

When an app sends a text message, Android passes the phone number and message to the phone's cellular connection, and the carrier delivers the message to the recipient's phone. Long messages are divided into parts and put back together on the receiving phone (Tutorialspoint, n.d.). An app can find out whether a message was sent and sometimes whether it was delivered, although delivery reports depend on the carrier (Thornsby, 2018).

## Where Databases Fit In

SMS is only useful if the app knows what to send and when. That information comes from stored data.

**What to store.** A reminder feature depends on saved information, such as an item's title, due date, and status. Storing information on the device keeps it available after the app is closed.

**How the pieces work together.** The app stores information, checks it to decide what needs a message, and uses SMS to deliver the message. Without stored information, there would be nothing to base a reminder on.

**Storage options.** Android offers different ways to save data locally. SQLite is a lightweight database that stores information in tables directly on the device and works without an internet connection (Android Developers, n.d.-a). SharedPreferences stores smaller amounts of data as key-value pairs rather than using a database (Android Developers, n.d.-b). The right choice depends on how much information the app handles and whether it needs to search or sort that information.

**Privacy.** If phone numbers are stored, the app should keep only what the feature needs and let users remove that information.

## How to Add SMS to an Android App

**Step 1: Decide how the message will be sent.** There are two options. The first is to open the phone's built-in messaging app with the number and text already filled in, so the user reviews and presses Send. The second is to send the message directly from the app using `SmsManager`. The first keeps the user in control, while the second allows the app to send messages without requiring the user to open the messaging app (Suterwala, 2012; Tutorialspoint, n.d.).

**Step 2: Decide what the app needs to store.** Choose what information the message depends on and where it will be saved.

**Step 3: Declare what the app needs.** To send directly, the app must declare the `SEND_SMS` permission (Suterwala, 2012). However, Google Play restricts this permission to certain types of apps, such as qualifying default SMS or Assistant apps. Developers must check whether their app qualifies before choosing this approach (Google Play, n.d.). The developer should also consider whether telephony hardware is required or optional.

**Step 4: Design the screen.** The user needs a place to enter or choose a phone number, a place to see the message, and a Send button. A setting to turn messages on or off should also be included.

**Step 5: Ask the user for permission.** For direct SMS sending, the app must request the necessary permission at runtime on supported Android versions. Developers should explain clearly why it is needed (Thornsby, 2018).

**Step 6: Send the message.** When the user taps Send, the app checks that the number and message are filled in, then passes them to Android (Tutorialspoint, n.d.).

**Step 7: Handle a denied permission.** If the user denies permission, make the SMS feature unavailable instead of letting the app crash (Thornsby, 2018).

**Step 8: Confirm the result.** Tell the user whether the message was sent or failed. Developers can use callbacks to check the result (Suterwala, 2012).

**Step 9: Test on a real phone.** Android emulators can simulate text messages, but testing on a physical phone is also important to check how the feature works with an actual cellular connection (Android Developers, n.d.-c).

## A Future Consideration for Priorify Hub

SMS integration could be a future consideration for Priorify Hub, my task management app. It is not part of my current plan. Priorify Hub already stores a due date and priority level for each task, so a text reminder for high-priority tasks nearing their deadlines could help users who forget to open the app, since SMS reaches users even when an app is closed (Thornsby, 2018).

There are also reasons to hold back. SMS requires a sensitive permission, phone numbers are personal information, and Google Play places restrictions on which apps can use SMS permissions. A task management app may not qualify to send messages directly through `SmsManager` (Google Play, n.d.). In-app notifications might meet the same need with fewer restrictions, so I would need to weigh the benefits against the added complexity before deciding. The storage approach for the app, SQLite or SharedPreferences, is also still under consideration.

## References

Android Developers. (n.d.-a). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.-b). *Save key-value data*. https://developer.android.com/training/data-storage/shared-preferences

Android Developers. (n.d.-c). *Extended controls, settings, and help*. https://developer.android.com/studio/run/emulator-extended-controls

Google Play. (n.d.). *Developer program policy*. https://support.google.com/googleplay/android-developer/answer/18265346

Suterwala, A. (2012, April 4). *How to handle SMS in Android development*. SitePoint. https://www.sitepoint.com/how-to-handle-sms-in-android/

Thornsby, J. (2018, December 2). *App development: How to make calls, send SMS, and retrieve the user's contacts*. Android Authority. https://www.androidauthority.com/send-sms-messages-app-development-856280/

Tutorialspoint. (n.d.). *Android - Sending SMS*. https://www.tutorialspoint.com/android/android_sending_sms.htm