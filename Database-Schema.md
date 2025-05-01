    Purpose: Detail the structure of the Firestore database used in the app.
    Database Diagram. Visual representation of the collections and documents.
    Collections and Documents. Description of each collection and the structure of its documents.
    Fields and Data Types. Details of the fields within each document, including data types and any relationships between collections.
    JSON Schema. 305Soft standard JSON schema

# Database Schema
our firstore database has 2 collections, users and Tasks.

## users
users stores the data held and used for users that log in.  most of the values stored in this is used in other places in the app.  The data this collection holds is:
Birthday (timestamp)
Calorie_Intake (number)
FullName (string)
NPS_Score (number)
Username (string)
created_time (timestamp)
email (string)
height (number)
phone_number (string)
uid (string) (auto generated)
weight (number)

## tasks
Our app implements a goal list and the tasks collection is that goal list.  The data in this collection is:
completed (boolean)
created (timestamp)
details (string)
title (string)
user (reference) 