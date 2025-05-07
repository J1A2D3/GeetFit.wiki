# Purpose
 
The purpose of this document is to provide a detailed overview of the system architecture of the fitness and calorie counting app. It outlines both frontend and backend components, explaining how they interact and are structured. This includes an architecture diagram, frontend overview, and backend details.

# Architecture Diagram

![image](https://github.com/user-attachments/assets/0775abc6-4fa6-4881-b88a-003a2053286b)

# Frontend Architecture

The frontend is built entirely in FlutterFlow, a no-code/low-code development tool based on Flutter. It handles the full user interface, including screens for signing in, logging food, viewing calorie counts, and checking fitness progress. The visual builder in FlutterFlow allows for responsive design and smooth navigation across the app. It connects directly to Firebase for authentication and data updates, making the frontend dynamic and interactive.

# Backend Architecture

The backend is powered by Firebase, which provides real-time database storage using Firestore and secure login using Firebase Authentication. When users input food items, Firebase interacts with the CalorieNinja API to retrieve calorie and nutrition details. The app also uses Google Gemini to provide smart AI features like meal suggestions, motivational messages, or answering fitness questions. This setup keeps the backend lightweight, scalable, and efficient, relying entirely on cloud-based services.
