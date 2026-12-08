# HEREIAM

## Project Overview

HEREIAM IS a web-based application designed to help users manage their personal and professional activities from a single dashboard. It provides tools for organizing schedules, managing notes and files, generating professional CVs, and performing web searches without leaving the application.

The system supports multiple users through an authentication system, allowing each user to manage their own personal information, events, notes, and documents.

## Features

### 1. User Authentication
- Secure user registration and login.
- Supports multiple user accounts.
- Provides personalized access to each user's dashboard.
- Protects user-specific information from unauthorized access.

### 2. Profile and CV Generator
- Allows users to create and update personal profiles.
- Collects essential information, including personal details, education, work experience, and skills.
- Automatically generates a professionally formatted CV from the information provided.

### 3. Scheduler and Reminders
- Create and manage personal and professional events.
- View upcoming scheduled activities.
- Search for specific events.
- Receive reminders and alerts for upcoming events.

### 4. Note-Taking
- Create and save personal or meeting notes.
- Search through saved notes.
- Delete notes that are no longer needed.
- Keep important information organized in one place.

### 5. File Management
- Upload documents and other files.
- Update and manage uploaded files.
- Delete unwanted files.
- Download stored files directly from the dashboard.

### 6. Integrated Web Search
- Perform Google-powered web searches within the application.
- Access search results without leaving the diary dashboard.
- Make it easier to find information while managing daily activities.

## Technologies Used

Update this section to reflect the actual technologies used in your project.

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP |
| Database | MySQL |
| Development Environment | XAMPP |
| Web Search | Google-powered search integration |

## Installation and Setup

Follow these steps to run the project locally.

### Prerequisites
- XAMPP or another PHP development environment.
- A web browser.
- MySQL database server.
- Git (optional, for cloning the repository).

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Move the Project

Place the project folder inside your XAMPP `htdocs` directory.

```text
C:\xampp\htdocs\electronic-diary
```

### Step 3: Start XAMPP

Open the XAMPP Control Panel and start:
- Apache
- MySQL

### Step 4: Create the Database

1. Open `http://localhost/phpmyadmin`.
2. Create a new database using the database name configured in your project.
3. Import the project's SQL database file, if provided.

### Step 5: Configure the Database

Update the database connection settings in the project's configuration file with your local MySQL credentials.

### Step 6: Run the Application

Open your browser and visit:

```text
http://localhost/electronic-diary/
```

Register an account or log in to access the dashboard.

## Project Objectives

The main objectives of this project are to:

- Provide a centralized platform for personal and professional organization.
- Simplify the management of daily schedules and reminders.
- Make personal information and CV generation easier.
- Provide a convenient space for storing notes and files.
- Improve productivity through integrated web search functionality.

## Future Improvements

Potential enhancements include:
- Email and SMS notifications.
- Calendar synchronization.
- CV templates and PDF export.
- File preview functionality.
- Improved dashboard analytics.
- Mobile-responsive enhancements.


## License

This project is intended for educational and personal development purposes. Add an appropriate open-source license if you intend to distribute it publicly.
