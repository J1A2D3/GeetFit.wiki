# Database Schema
our firstore database has 2 collections, users and Tasks.

## users
users stores the data held and used for users that log in.  most of the values stored in this is used in other places in the app.  The data this collection holds is:<br>
Birthday (timestamp) <br>
Calorie_Intake (number)<br>
FullName (string)<br>
NPS_Score (number)<br>
Username (string)<br>
created_time (timestamp)<br>
email (string)<br>
height (number)<br>
phone_number (string)<br>
uid (string) (auto generated)<br>
weight (number)<br>

## tasks
Our app implements a goal list and the tasks collection is that goal list.  The data in this collection is:<br>
completed (boolean)<br>
created (timestamp)<br>
details (string)<br>
title (string)<br>
user (reference)