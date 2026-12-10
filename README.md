# CS 360 — Mobile Architecture and Programming
## Inventory Management Application

**Developer:** Gustavo Torres  
**Course:** CS 360 — Mobile Architecture and Programming  
**Project:** Inventory Management App (Option 1)

### Project Overview

For this project, I developed an Android inventory management application using Java, XML, and SQLite in Android Studio. The goal was to create an application that allows users to manage their inventory without making the process unnecessarily complicated.

The application includes account registration, login authentication, inventory tracking, and the ability to add, update, and delete items. I also implemented an SMS notification feature intended to alert users when an item's quantity reaches zero.

The main idea was to give individuals and small businesses a straightforward way to keep track of their inventory while maintaining a simple and organized interface.

### User Needs and UI Design

When designing the application, I focused on making it easy for users to navigate and manage their inventory.

The application includes five main screens: Login and Registration, Inventory Dashboard, Add Item, Item Details, and SMS Settings.

I wanted users to access the information they needed without navigating through unnecessary menus. I kept the interface simple, used consistent colors and button placement, and organized the inventory information so users could easily identify items and their quantities.

I believe the design was successful because it allowed users to perform their main inventory tasks without unnecessary complexity. It also provided clear navigation between screens.

### Development Approach

I approached the development process one step at a time rather than trying to implement everything at once.

I started by developing the user interface in Project Two and then connected everything to the application's functionality in Project Three. This included implementing SQLite database tables, account authentication, and inventory management operations.

Breaking the development into smaller tasks made it easier to identify problems and troubleshoot them without affecting other parts of the application.

This is an approach I plan to continue using because it makes larger projects more manageable.

### Testing and Troubleshooting

Testing was an important part of this project. I used the Android Emulator to verify that the different features worked as expected.

I tested account registration and login, adding inventory items, updating quantities, and deleting records. I also restarted the application to verify that SQLite preserved the inventory information.

One of the biggest challenges involved testing SMS notifications. Although I successfully implemented permission handling and confirmed that the application triggered SMS requests when inventory reached zero, I was unable to verify successful message delivery between the emulators.

That experience taught me an important lesson: just because an application runs without errors doesn't mean every feature works exactly as intended. Testing helps identify problems that might otherwise go unnoticed.

### Challenges and Improvements

One challenge was moving from a static user interface to an application that manages actual information through a persistent database.

During Project Two, the inventory screens primarily demonstrated how the application would look and function. In Project Three, I had to make those screens interact with SQLite and correctly update the information displayed to users.

I addressed this by developing and testing individual features before moving on to the next one. This allowed me to confirm that each database operation worked before testing the application as a whole.

The process showed me the importance of flexibility, troubleshooting, and adjusting my approach when something doesn't work the first time.

### My Strongest Area

I believe my strongest accomplishment was implementing the SQLite database and connecting it to the inventory management interface.

Getting the application to save, retrieve, update, and delete inventory records was particularly satisfying. Seeing the information remain available after restarting the application demonstrated that the database was functioning as intended.

This project helped me better understand how the user interface, application logic, and database work together to create a functional mobile application.

### Final Reflection

Overall, CS 360 changed how I approach mobile application development. Before this course, I focused primarily on writing code and getting applications to run.

Now I understand that identifying user needs, designing an intuitive interface, testing functionality, and preparing an application for release are all important parts of development.

I plan to continue improving my mobile development skills and eventually apply what I've learned to applications designed for small businesses, particularly inventory management solutions.

This project gave me a foundation that I can continue building on as I work toward my career in software development.
