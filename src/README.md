# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- JWT login for students and admins
- Role-based access control for activity actions
- Sign up for activities

## Getting Started

1. Install the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Run the application:

   ```
   python app.py
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                            | Description                                                         |
| ------ | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| POST   | `/auth/login`                                                       | Get JWT token with username/password                                |
| GET    | `/auth/me`                                                          | Validate token and return current user                              |
| GET    | `/activities`                                                       | Get all activities with their details and current participant count |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`   | Sign up a student for an activity (student/admin token required)    |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister student from activity (admin token required)             |

## Demo Credentials

- Student: `student@mergington.edu` / `StudentPass123!`
- Admin: `admin` / `AdminPass123!`

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
