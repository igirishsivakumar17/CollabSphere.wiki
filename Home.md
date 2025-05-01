# CollabSphere Documentation

## Overview

CollabSphere is a prototype developed for ByteBash 2025. It is an open-source platform designed to foster collaboration among developers, designers, and creators. The goal is to enable teamwork and innovation through an integrated and user-friendly environment.

This documentation provides a comprehensive overview of the project, its structure, and functionalities.

---

## Features

1. **Project Management**
   - Users can create, update, and manage projects.
   - Collaborators, maintainers, and requirements can be added to projects.

2. **Discussion Boards**
   - Real-time discussion threads for each project.
   - Users can post comments, upvote discussions, and toggle upvotes for comments.

3. **User Authentication**
   - Users can register and log in securely.
   - Session-based authentication is implemented.

4. **Customizable UI**
   - Built with React and Vite for a fast and responsive user interface.
   - Includes a clean and modern design.

5. **Integration with Firebase**
   - Firestore is used for database management.
   - Firebase Authentication is used for user authentication.

---

## Folder Structure

The repository is divided into the following main directories:

### Root Level
- **README.md**: Provides a high-level overview of the project.
- **LICENSE**: Contains licensing information for the project.

### Client Directory
The `client` folder contains the React frontend of the application.

#### Structure:
- **index.html**: Entry point for the React application.
- **src/components/**: Contains reusable UI components.
  - Example components: Navbar, Register, ProjectForm.
- **src/pages/**: Contains pages of the application.
  - `Home`: Displays the welcome page with details about CollabSphere.
  - `Project`: Handles project-specific details, discussions, and interactions.
- **README.md**: Explains the setup for the React + Vite environment.

#### Key Functionalities:
- **Home Page**:
  - Welcomes users and provides an overview of the platform.
  - Includes authentication options (Login/Register).
- **Project Page**:
  - Displays project details, discussion boards, and comments.
  - Allows users to upvote discussions and add comments.

---

### Server Directory
The `server` folder contains the backend code of the application.

#### Structure:
- **config/firebase.js**: Configures Firebase for database and authentication.
- **controllers/**: Contains logic for handling requests.
  - `discussionController.js`: Manages discussions, comments, and upvotes.
  - `projectController.js`: Handles project creation, updates, and retrieval.
  - `userController.js`: Manages user details and profile updates.
- **routes/**: Defines API routes.
  - `authRoutes.js`: Manages authentication routes (register/login).

#### Key Functionalities:
- **Discussion Management**:
  - Create new discussions for projects.
  - Add comments to discussions.
  - Toggle upvotes for discussions and comments.
- **Project Management**:
  - Create and update projects with details like description, deadlines, and collaborators.
- **User Management**:
  - Update user profiles, including skills, links, and resumes.

---

## Setup Guide

### Prerequisites
Ensure you have the following installed:
- Node.js
- npm (Node Package Manager)
- Firebase CLI (if managing Firebase configurations)

### Steps to Run the Application

1. **Clone the Repository**
   ```bash
   git clone https://github.com/igirishsivakumar17/CollabSphere.git
   cd CollabSphere
2. Install Dependences
   For the client: