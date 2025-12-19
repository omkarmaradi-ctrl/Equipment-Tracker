# Equipment Tracker 

## Overview
The **Equipment Tracker** is a simple full-stack web application that allows users to manage equipment records.  
Users can **add, view, edit, delete, search, filter, and sort equipment** through a clean single-page interface.

This project demonstrates understanding of **frontend development, backend APIs, and database integration**.

## Features
View equipment in a table format
Add new equipment
Edit existing equipment
Delete equipment
Search equipment by name, type, or status
Filter equipment by status
Sort equipment by table columns
Persistent data storage using SQLite

## Tech Stack

### Frontend
React (Create React App)
Axios
HTML, CSS

### Backend
Node.js
Express.js

### Database
SQLite (file-based relational database)

## Backend API Endpoints

| Method | Endpoint | Description |
|------|---------|-------------|
| GET | /api/equipment | Fetch all equipment |
| POST | /api/equipment | Add new equipment |
| PUT | /api/equipment/:id | Update equipment |
| DELETE | /api/equipment/:id | Delete equipment |

## How to Run the Project Locally

### Start the Backend
cd backend
npm install
node server.js

## Backend Runs
http://localhost:5000

## Start the Frontend
cd frontend
npm install
npm start

## Frontend Runs
http://localhost:3000

## Database Details
SQLite is used for simplicity and ease of setup
Database file: equipment.db
The equipment table is created automatically when the backend starts

## Assumptions
No authentication or authorization required
Single-user application
Basic frontend validation
Simple UI without external UI libraries

## Future Improvements
Replace SQLite with MySQL or PostgreSQL
Add pagination for large datasets
Add backend-level validation and error handling
Improve UI using Material UI or Bootstrap
Make the application fully mobile-responsive
Deploy application to cloud

## Submission Notes
This project was developed as part of an intern take-home assignment to demonstrate:
Full-stack development skills
RESTful API design
CRUD operations
Frontend-backend communication
Database integration

## Thank You
Thank you for reviewing my assignment.
I look forward to your feedback.