# Healthcare Database Project | MySQL & SQL Analysis

##  Project Overview

This project focuses on designing, managing, and analyzing a healthcare database using **MySQL** and **MySQL Workbench**.

The database organizes healthcare provider information, including doctors' names, gender, medical specialties, accepted insurance plans, availability for new patients, professional licenses, and contact information. It also includes hospital information.

Through this project, I practiced relational database design, SQL querying, data filtering, aggregation, and data visualization to explore healthcare data and generate meaningful insights.

##  Project Objectives

- Design and organize a relational healthcare database.
- Create and manage tables using MySQL.
- Explore relationships between doctors and hospitals.
- Write SQL queries to retrieve and analyze healthcare information.
- Identify doctors accepting new patients.
- Analyze doctors by medical specialty.
- Group and summarize hospital information by city.
- Visualize findings using charts.

##  Database Structure

The project includes the following main tables:

### 1. Doctors Table

Stores healthcare provider information, including:

| Column | Description |
|---|---|
| doctor_id | Unique identifier for each doctor |
| name | Doctor's name |
| gender | Doctor's gender |
| insurance | Accepted insurance plans |
| new_patients | New patient availability |
| specialty_one | Primary medical specialty |
| specialty_two | Secondary medical specialty |
| specialty_three | Additional medical specialty |
| license | Professional license information |
| phone | Contact phone number |

### 2. Hospitals Table

Stores hospital-related information, including hospital names, locations, and associated details.

### Entity Relationship Diagram (ERD)

The database structure was designed and reviewed using MySQL Workbench to visualize the tables and their relationships.

## 🛠️ Technologies Used

- **MySQL** – Relational database management.
- **MySQL Workbench** – Database design, SQL development, and administration.
- **SQL** – Data querying, filtering, and aggregation.
- **Git & GitHub** – Version control and project documentation.
- **MAMP** – Local development environment.

##  Project Screenshots

The following screenshots demonstrate the database design, SQL queries, query results, and data visualization completed during this project.

### 1. Database Development and SQL Analysis

![Database Development](screenshots/picture1.png)

### 2. Entity Relationship Diagram (ERD)

![Healthcare Database ERD](screenshots/picture2.png)

Visual representation of the healthcare database, including the doctors and hospitals tables and their structures.

### 3. Doctors Accepting New Patients

![New Patients SQL Query](screenshots/picture3.png)

SQL query used to count doctors who are currently accepting new patients.

### 4. Doctors by Medical Specialty

![Doctors by Specialty](screenshots/picture4.png)

SQL query used to identify doctors specializing in Diabetes by checking multiple specialty columns.

### 5. SQL Query Results

![SQL Query Results](screenshots/picture5.png)

Database query execution and results using MySQL Workbench.

### 6. Hospital Analysis by City

![Hospital Analysis](screenshots/picture6.png)

SQL aggregation used to group hospital records by city and sort the results by record count.

### 7. Additional SQL Analysis

![Additional SQL Analysis](screenshots/picture7.png)

Additional database queries and execution results demonstrating SQL development and data exploration.

### 8. Data Visualization: Doctors Accepting New Patients

![Doctors Accepting New Patients Chart](screenshots/picture8.png)

Pie chart visualizing the availability of doctors accepting new patients:

- **76%** of doctors are accepting new patients.
- **24%** of doctors are not accepting new patients.

##  SQL Skills Demonstrated

### 1. Filtering Doctors Accepting New Patients

```sql
SELECT COUNT(*) AS accepting_new_patients
FROM doctors
WHERE new_patients = 'Yes';
```

### 2. Finding Doctors by Specialty

```sql
SELECT *
FROM doctors
WHERE specialty_one = 'Diabetes'
   OR specialty_two = 'Diabetes'
   OR specialty_three = 'Diabetes';
```

### 3. Analyzing Hospital Records by City

```sql
SELECT city, COUNT(*)
FROM hospitals
GROUP BY city
ORDER BY COUNT(*) DESC;
```

These queries demonstrate the use of:

- SELECT statements
- WHERE conditions
- COUNT() aggregate function
- GROUP BY
- ORDER BY
- Multiple filtering conditions using OR

##  How to Import the Database

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench and connect to your MySQL server.
3. Select **File → Open SQL Script** to open the project SQL file.
4. Review and execute the SQL script.
5. Alternatively, use **Server → Data Import** if importing a database dump.
6. Refresh the SCHEMAS panel to view the database tables.
7. Execute the SQL queries to explore the data.

##  Key Project Findings

The project demonstrates how SQL can be used to explore healthcare provider information and generate useful insights.

Some of the analyses include:

- Identifying doctors accepting new patients.
- Exploring doctors' medical specialties.
- Examining hospital records by city.
- Summarizing healthcare information using aggregate functions.
- Presenting new patient availability through a pie chart.

##  Privacy and Data Protection

This project is intended for educational and portfolio purposes. Only publicly available, appropriately licensed, or anonymized data should be included.

No confidential patient information, sensitive personal information, or database credentials should be published.

##  Author

**Susan Noorzai**


