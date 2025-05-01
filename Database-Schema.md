# Database Schema
our firstore database has 2 collections, users and Tasks.

## users
users stores the data held and used for users that log in.  most of the values stored in this is used in other places in the app.  The data this collection holds is:
Birthday (timestamp) <br>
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