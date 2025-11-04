Definition / Introduction
*The College Event Management System is a web-based application built using Python Flask. It provides two portals — one for Students and one for Faculty.
*Students can log in, view events, and register, while faculty can monitor registered students and add new events.
*It automates event registration, tracking, and event creation in a simple and user-friendly manner.
✅ Overview
This is a Flask-based web application for managing college events. It includes Student and Faculty portals with event registration, student tracking, and event creation features.
✨ Features Included
👩‍🎓 Student Module
Feature	Description
Student Login	Students must enter a registration number starting with 24A or 25A
View Events	Students can view all upcoming events with venue, date, and availability
Register for Event	Students can register for one event only if seats are still available
Validation	Prevents duplicate registration and checks event capacity limit
👨‍🏫 Faculty Module
Feature	Description
Faculty Login	Only faculty IDs starting with PHB are allowed
View Registered Students	Faculty can view a table of all registered students across events
Add New Event	Faculty can create new events with details like title, date, venue, and limit
