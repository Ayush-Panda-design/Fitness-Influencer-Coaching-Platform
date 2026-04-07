🏋️‍♂️ Online Fitness Coaching Platform – ER Diagram
Overview

This project contains the Entity-Relationship (ER) diagram for an online fitness coaching platform, designed for multiple trainers and clients. The system models:

Trainer and client profiles
Fitness programs and structured content
Subscriptions and payments
Live sessions and consultations
Weekly check-ins and progress tracking
Trainer feedback and private notes
Messaging between users

The design separates core entities, tracking data, and communication systems to ensure clarity, scalability, and real-world usability.

Features Modeled in the ER Diagram
1. Users
User table captures all common user attributes
TrainerProfile and ClientProfile store specific details
Separation allows multiple roles and scalable features
2. Programs
Trainers create programs with structured content
ProgramContent captures day-wise workouts, diet plans, or videos
3. Subscriptions & Payments
Clients subscribe to programs
Subscription tracks start/end dates and status
Payment links to subscriptions, stores transactions and payment status
4. Sessions
Session stores live or consultation events
Tracks trainer, client, subscription, schedule, duration, and meeting links
5. Check-ins & Progress
CheckIn stores weekly submissions
ProgressLog stores detailed metrics (weight, body measurements, photos)
Ensures tracking without cluttering user tables
6. Trainer Feedback & Notes
TrainerFeedback stores ratings and comments for check-ins
TrainerNote allows trainers to keep private notes about clients
7. Messaging
Message table enables direct communication between users
