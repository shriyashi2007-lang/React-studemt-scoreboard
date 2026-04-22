# Student Scoreboard Application

This project is a React-based web application designed to manage and display student scores. It was built using a component-based architecture to ensure clean, maintainable, and reusable code.

## Project Overview

The application provides a central dashboard where users can track student performance. It allows for real-time updates to scores and provides immediate feedback on whether a student has passed or failed based on their results.

## Key Features

- Student Overview: A tabular display of all student names and their current scores.
- Dynamic Updates: The ability to modify individual student scores directly within the table.
- New Student Entry: A form to add new students to the record list by providing a name and an initial score.
- Status Tracking: Automatic calculation of pass or fail status based on a passing threshold of 40.
- Visual Feedback: Clear styling that highlights passing and failing students differently for quick assessment.

## Technical Details

The application is built with the following technologies:

- Frontend: React with functional components and hooks for state management.
- Build Tool: Vite for a fast development environment.
- Styling: Pure CSS focusing on a modern, dark-themed interface with glassmorphism effects.

## Component Structure

The application is broken down into several logical components:

- Header: Displays the main title and purpose of the application.
- AddStudentForm: Handles user input for adding new student records.
- StudentTable: Orchestrates the display of the student data in a structured format.
- StudentRow: A reusable component for individual student data and their specific score update logic.

## Getting Started

To run this project locally, follow these steps:

1. Ensure you have Node.js installed on your machine.
2. Navigate to the project directory in your terminal.
3. Install the dependencies using the following command:
   npm install
4. Start the development server with:
   npm run dev
5. Open your browser to the local URL provided by Vite (usually http://localhost:5173).
