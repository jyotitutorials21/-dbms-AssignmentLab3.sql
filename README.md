# -dbms-AssignmentLab3.sql
DBMS lab project implementing a college database using Oracle SQL*Plus with ER diagram, schema creation and data insertion.
# College Database using Oracle SQL*Plus

@ Objective
To understand real-world data collection and data insertion in a relational
database using SQL.

## College
B.P. Mandal College of Engineering, Madhepura, Bihar

## Tools Used
- Oracle SQL*Plus
- draw.io (ER Diagram)
- GitHub

## Database Schema
The database consists of the following tables:
- Department
- Faculty
- Student
- Course
- Enrollment

## Data Sources
- Official College Website: https://www.bpmce.ac.in
- Department web pages
- B.Tech syllabus and timetable
- Class roll list (student data)
- Grades are assumed as permitted

## Files Description
- ER_Diagram/ : ER diagram image
- SQL_Files/create_tables.sql : Table creation queries
- SQL_Files/insert_data.sql : Data insertion queries
- Screenshots/ : Output of SELECT queries

## How to Run
1. Open Oracle SQL*Plus
2. Run create_tables.sql
3. Run insert_data.sql
4. Verify using SELECT * FROM table_name;

## Note
Dummy contact numbers are used to protect privacy.
All foreign key and primary key constraints are satisfied.
