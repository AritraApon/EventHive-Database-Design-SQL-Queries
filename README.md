# EventHive – Database Design & SQL Queries

## Project Overview

EventHive is an Event and Ticket Booking System designed using PostgreSQL. This project focuses on designing a relational database structure to manage users, events, and bookings efficiently.

The main objective is to maintain data integrity through primary keys, foreign keys, constraints, and relationships while generating useful reports using SQL queries.

## 🔗 Important Links

- **ERD Diagram:** [View ERD](https://drawsql.app/teams/aritro-mazumdar/diagrams/event-mannagement)
- **Viva Video:** [Watch Viva Video](https://drive.google.com/drive/folders/1HbLRHb1KX-4MkIWnSwygDoIZrDTWD9pl?usp=sharing)

---

## Design Considerations

The following considerations were taken into account during database design:

- Used appropriate PostgreSQL data types for each attribute.
- Applied Primary Keys to uniquely identify records.
- Used Foreign Keys to maintain relationships between tables.
- Added NOT NULL and UNIQUE constraints where necessary.
- Used CHECK constraints to validate data.
- Applied DEFAULT values for appropriate attributes.
- Used timestamps to track record creation and updates.
- Designed the database to maintain referential integrity.

## Table Details

### 1. Users

Stores information about system users, including event organizers and attendees.

| Attribute | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary Key |
| name | VARCHAR(100) | User's name |
| email | VARCHAR(255) | Unique email address |
| password | VARCHAR(255) | Hashed password |
| role | VARCHAR(20) | attendee or organizer |
| created_at | TIMESTAMPTZ | Record creation time |
| updated_at | TIMESTAMPTZ | Last update time |

### 2. Events

Stores information about events organized by users.

| Attribute | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary Key |
| title | VARCHAR(255) | Event title |
| description | TEXT | Event description |
| category | VARCHAR(50) | Event category |
| date | TIMESTAMPTZ | Event date and time |
| location | VARCHAR(255) | Event location |
| total_seats | INTEGER | Total available seats |
| available_seats | INTEGER | Remaining seats |
| price | NUMERIC(10,2) | Ticket price |
| organizer_id | INTEGER | Foreign Key referencing users |
| created_at | TIMESTAMPTZ | Record creation time |
| updated_at | TIMESTAMPTZ | Last update time |

### 3. Bookings

Stores ticket booking information for events.

| Attribute | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary Key |
| event_id | INTEGER | Foreign Key referencing events |
| attendee_id | INTEGER | Foreign Key referencing users |
| tickets_booked | INTEGER | Number of tickets booked |
| total_price | NUMERIC(10,2) | Total booking amount |
| status | VARCHAR(20) | confirmed or cancelled |
| created_at | TIMESTAMPTZ | Record creation time |
| updated_at | TIMESTAMPTZ | Last update time |

## Table Relationships

The database contains the following relationships:

1. **Users and Events (One-to-Many):** One user can organize multiple events. Each event belongs to one organizer.

2. **Users and Bookings (One-to-Many):** One user can make multiple bookings. Each booking belongs to one attendee.

3. **Events and Bookings (One-to-Many):** One event can receive multiple bookings. Each booking belongs to one event.

4. **Users and Events (Many-to-Many):** Users can attend multiple events, and events can have multiple attendees. This Many-to-Many relationship is established through the Bookings table.

## Entity Relationship Diagram (ERD)

The database structure and relationships are illustrated in the following ERD.

**ERD Viewable Link:**
[View EventHive ERD](https://drawsql.app/teams/aritro-mazumdar/diagrams/event-mannagement)

## Query Explanations

Four PostgreSQL queries were implemented to generate useful reports.

### Query 1: Booking History
Uses INNER JOIN to retrieve booking information by combining the Users, Events, and Bookings tables. It includes both confirmed and cancelled bookings.

### Query 2: Events with No Booking History
Uses NOT EXISTS to find events that have never received any bookings, including events without cancelled booking history.

### Query 3: Available Tech Events
Uses WHERE and AND conditions to filter available technology events based on the specified date criteria. ORDER BY sorts the results by event date.

### Query 4: Ticket Sales and Revenue
Uses WHERE, GROUP BY, HAVING, COUNT, and SUM to calculate confirmed bookings, total tickets sold, and revenue for each event.

## 🖼️ Database Screenshots

### 1. ERD Diagram
![ERD Diagram](https://i.ibb.co.com/RpVFwzmg/image.png)

### 2. Users Table
![Users Table](https://i.ibb.co.com/21thsB2V/image.png)
![Users Table](https://i.ibb.co.com/JWWymCf5/image.png)

### 3. Events Table
![Events Table](https://i.ibb.co.com/chTb070q/image.png)
![Events Table](https://i.ibb.co.com/s94BzVmL/image.png)


### 4. Bookings Table
![Bookings Table](https://i.ibb.co.com/tTVhmgR1/image.png)
![Bookings Table](https://i.ibb.co.com/G4zk7f4W/image.png)


### 5. Query 1 – Booking History
![Query 1](https://i.ibb.co.com/G38mzpSC/image.png)

### 6. Query 2 – Events with No Booking History
![Query 2](https://i.ibb.co.com/6JWJ1SyV/image.pngL)

### 7. Query 3 – Available Tech Events
![Query 3](https://i.ibb.co.com/nyNMJ6V/image.png)

### 8. Query 4 – Ticket Sales and Revenue
![Query 4](https://i.ibb.co.com/jP74qyYs/image.png)


---
## Conclusion

Through this project, I gained practical experience in relational database design, PostgreSQL data types, constraints, primary keys, foreign keys, and table relationships.

I also improved my understanding of SQL queries, joins, filtering, grouping, and aggregate functions by implementing different reports for the EventHive system.

---

### 👨‍💻 About Me

**Aritro Mazumdar**
Aspiring Full Stack Developer | Bangladesh

I'm a passionate developer interested in building practical web applications and learning database design, backend development, and SQL.

This project is part of my Programming Hero Mission 3 Assignment 3, where I designed a relational database and implemented SQL queries using PostgreSQL.



