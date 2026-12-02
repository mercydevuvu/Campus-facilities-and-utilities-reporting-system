## SYSTEM ARCHITECTURE DOCUMENT

Project Title: Campus Electricity Monitoring and Reporting System

1. INTRODUCTION

The Campus Electricity Monitoring and Reporting System is a proposed web-based application designed to help students monitor electricity availability and report power outages across different campus locations.

Electricity is important for students because it supports studying, internet access, research and other academic activities. However, irregular electricity supply can affect students' daily activities.

Currently, students depend on roommates, classmates, hostel representatives and WhatsApp groups for electricity updates. This information may sometimes be inaccurate or outdated.

The proposed system will provide a central platform where students can report electricity problems, check electricity updates and receive important announcements.

Administrators will also be able to manage reports and update electricity information.

2. SYSTEM ARCHITECTURE

The system will adopt a Three-Tier Architecture, which divides the application into three major layers:

1. Presentation Layer (Frontend).
2. Application Layer (Backend).
3. Data Layer (Database).

2.1 PRESENTATION LAYER (FRONTEND)

The presentation layer is the part of the system users interact with directly. It displays information and collects user input.

Its major features include:

- User registration and login.
- Student dashboard.
- Electricity status display.
- Electricity outage reporting form.
- Report history.
- Notifications and announcements.
- Administrator dashboard.

Technologies Used:

- HTML5 – Structures the web pages.
- CSS3 – Controls the appearance and layout.
- JavaScript – Adds interactivity and handles user actions.

2.2 APPLICATION LAYER (BACKEND)

The application layer processes requests from the frontend and controls the operations of the system.

Its responsibilities include:

- Processing user registration and login.
- Authenticating users.
- Receiving and validating electricity reports.
- Managing electricity updates.
- Retrieving information from the database.
- Managing administrator activities.
- Sending notifications and responses.

Technologies Used:

- Node.js – Runs the backend application.
- Express.js – Manages server requests and API routes.
- JavaScript – Handles backend operations.

2.3 DATA LAYER (DATABASE)

The data layer stores, organises and retrieves information required by the system.

It will store:

- Student and administrator accounts.
- Campus locations.
- Electricity outage reports.
- Electricity status updates.
- Notifications and announcements.
- Report dates and statuses.

Technology Used:

MySQL will be used because it provides structured data storage, supports relationships between tables and makes information easy to manage.

3. ARCHITECTURAL FLOW OF THE SYSTEM

The system will operate through communication between the three layers.

The process will follow these steps:

1. User Interaction: A student opens the website and accesses the system.
2. Sending Request: The frontend sends the user's request to the backend through an API.
3. Backend Processing: The backend receives and validates the information.
4. Database Communication: The backend saves or retrieves information from MySQL.
5. Database Response: The database returns the requested information.
6. Displaying Results: The backend sends the response to the frontend for display.

For example, when a student reports a power outage, the backend processes the complaint and stores it in the database. An administrator can then review and update its status.

4. COMPONENTS OF THE BACKEND

The backend controls information processing and communication between the frontend and database.

Its major components include:

4.1 SERVER

The server receives requests and sends responses to users. Node.js will run the server, while Express.js will manage incoming requests.

4.2 AUTHENTICATION AND AUTHORIZATION

This component verifies user identities and controls access to system features.

Students can submit reports and view updates, while administrators can manage complaints and publish electricity information.

Passwords will be hashed using bcrypt, while JSON Web Tokens (JWT) will help manage authenticated sessions.

4.3 USER MANAGEMENT

This component manages user accounts and information.

Its responsibilities include:

- Creating user accounts.
- Updating user information.
- Managing administrator accounts.
- Controlling user roles.

4.4 ELECTRICITY REPORTING

This component allows students to report electricity problems.

Students will provide their location, problem description and incident details.

The backend will validate and save each report.

Report statuses will include:

- Pending.
- Under Review.
- Resolved.

4.5 ELECTRICITY STATUS MANAGEMENT

This component allows authorised administrators to update electricity information across campus locations.

It provides location-based updates, outage information, dates and administrator comments.

The initial system will depend on reports from students and authorised personnel rather than automatic sensors.

4.6 NOTIFICATION COMPONENT

This component provides important information to users.

Notifications may include:

- New electricity updates.
- Changes in report status.
- Important announcements.
- Reported power outages.

Initially, notifications will appear on the website. Email and push notifications may be added later.

4.7 DATABASE MANAGEMENT

This component handles communication between the backend and MySQL database.

The database will contain:

- Users Table: Stores account information.
- Locations Table: Stores campus locations.
- Reports Table: Stores electricity complaints.
- Electricity Updates Table: Stores electricity information.
- Notifications Table: Stores announcements and notifications.

4.8 API COMPONENT

The API allows communication between the frontend and backend.

Examples of API endpoints include:

- POST /api/auth/register – Registers users.
- POST /api/auth/login – Logs users in.
- GET /api/reports – Retrieves reports.
- POST /api/reports – Submits electricity reports.
- GET /api/locations – Retrieves campus locations.
- GET /api/electricity-updates – Retrieves electricity updates.
- PATCH /api/reports/:id/status – Updates report status.

4.9 VALIDATION AND ERROR HANDLING

This component checks submitted information and prevents invalid data from entering the database.

It ensures that:

- Empty reports cannot be submitted.
- Login information is properly checked.
- Only authorised administrators can update electricity information.
- Appropriate error messages are displayed.

5. TECHNOLOGY SELECTION AND REASONS FOR CHOICE

The following technologies will be used to develop the system.

5.1 HTML5

HTML5 will structure the website and provide forms, buttons, headings and navigation menus.

Reasons for choosing HTML5:

- Easy to learn and use.
- Supported by modern browsers.
- Provides the structure of web pages.
- Works effectively with CSS and JavaScript.

5.2 CSS3

CSS3 will control the appearance and layout of the website.

Reasons for choosing CSS3:

- Improves website appearance.
- Supports responsive design.
- Provides different colours and layouts.
- Makes the interface user-friendly.

5.3 JAVASCRIPT

JavaScript will handle user interactions and backend operations.

Reasons for choosing JavaScript:

- Supports frontend and backend development.
- Makes websites interactive.
- Supports API communication.
- Has many useful libraries.

5.4 NODE.JS

Node.js will provide the environment for running JavaScript on the server.

Reasons for choosing Node.js:

- Supports backend development.
- Handles multiple requests.
- Supports asynchronous operations.
- Provides useful development packages.

5.5 EXPRESS.JS

Express.js will manage backend routes, HTTP requests and API development.

Reasons for choosing Express.js:

- Lightweight and easy to use.
- Simplifies backend development.
- Makes API creation easier.
- Supports authentication and validation middleware.

5.6 MYSQL

MySQL will store and manage system information.

Reasons for choosing MySQL:

- Provides structured data storage.
- Supports relationships between tables.
- Makes information retrieval easier.
- Suitable for managing user accounts and reports.

5.7 JSON WEB TOKEN (JWT)

JWT will help manage authenticated user sessions and protect restricted system features.

Reasons for choosing JWT:

- Supports user authentication.
- Protects restricted routes.
- Verifies authenticated requests.
- Works well with REST APIs.

5.8 GIT AND GITHUB

Git and GitHub will be used for version control and project collaboration.

Reasons for choosing Git and GitHub:

- Track changes made to the project.
- Support teamwork.
- Store project source code.
- Make code review and maintenance easier.

6. DEVELOPMENT STEPS

The development process will follow these major steps:

STEP 1: REQUIREMENT ANALYSIS

Identify the problems, users and functions required, including registration, login, reporting and electricity updates.

STEP 2: SYSTEM DESIGN

Design the architecture, user interface, database structure and communication between system layers.

STEP 3: DATABASE DESIGN

Create the required database tables and relationships between users, locations, reports and electricity updates.

STEP 4: FRONTEND DEVELOPMENT

Develop the website interface using HTML, CSS and JavaScript.

STEP 5: BACKEND DEVELOPMENT

Build the server, APIs, authentication and reporting functions using Node.js and Express.js.

STEP 6: DATABASE INTEGRATION

Connect the backend to MySQL to ensure information can be stored and retrieved correctly.

STEP 7: SYSTEM TESTING

Test registration, login, report submission, database connections, administrator access and error handling.

STEP 8: SYSTEM DEPLOYMENT

Host the frontend, backend and database so users can access the system through a web browser.

STEP 9: MAINTENANCE AND IMPROVEMENT

Monitor performance, correct errors and introduce improvements such as automatic electricity monitoring, mobile application support and real-time notifications.

7. SYSTEM SECURITY

Security is important because the system will manage user accounts and electricity reports.

The following measures will be implemented:

1. Passwords will be securely hashed before storage.
2. JWT will be used to verify authenticated users.
3. Role-based access control will restrict administrative activities.
4. User input will be validated to prevent invalid data.
5. Database access will be properly controlled.
6. Secure communication will be supported through HTTPS.
7. Regular testing and maintenance will help identify security problems.

These measures will help protect user information and improve system reliability.

8. CONCLUSION

The Campus Electricity Monitoring and Reporting System will provide a central platform for reporting electricity problems and monitoring electricity updates across campus.

Using Three-Tier Architecture will make the system organised, easier to maintain and suitable for future improvements.

The combination of HTML, CSS, JavaScript, Node.js, Express.js and MySQL will provide the necessary technologies for developing the application.

The system is expected to improve communication between students and campus administrators while making electricity information more accessible and organised.
