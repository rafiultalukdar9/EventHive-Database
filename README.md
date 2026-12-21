# EventHive - Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project designed to manage users, events, and ticket bookings efficiently. It helps organizers manage their events and keeps track of ticket bookings, available seats, and revenue.

This project demonstrates relational database design principles, table relationships, data integrity, and practical SQL queries using PostgreSQL.

## Database Tables

The database consists of three main tables:

### 1. Users

The `users` table stores information about all registered users, including attendees and organizers.

| Column | Description |
|---|---|
| `id` | Primary Key; uniquely identifies each user. |
| `name` | Full name of the user. |
| `email` | Unique email address of the user. |
| `password` | Hashed password of the user. |
| `role` | User role (`attendee` or `organizer`), default is `attendee`. |
| `created_at` | Timestamp when the record was created. |
| `updated_at` | Timestamp when the record was last updated. |

### 2. Events

The `events` table stores information about events created by organizers.

| Column | Description |
|---|---|
| `id` | Primary Key; uniquely identifies each event. |
| `title` | Title of the event. |
| `description` | Description of the event. |
| `category` | Category of the event. |
| `date` | Date and time of the event. |
| `location` | Location of the event. |
| `total_seats` | Total number of seats available for the event. |
| `available_seats` | Number of seats currently available. |
| `price` | Price per ticket. |
| `organizer_id` | Foreign Key referencing `users(id)`. |
| `created_at` | Timestamp when the record was created. |
| `updated_at` | Timestamp when the record was last updated. |

### 3. Bookings

The `bookings` table stores ticket booking information and connects users with events.

| Column | Description |
|---|---|
| `id` | Primary Key; uniquely identifies each booking. |
| `event_id` | Foreign Key referencing `events(id)`. |
| `attendee_id` | Foreign Key referencing `users(id)`. |
| `tickets_booked` | Number of tickets booked. |
| `total_price` | Total booking amount based on the ticket price at booking time. |
| `status` | Booking status (`confirmed` or `cancelled`), default is `confirmed`. |
| `created_at` | Timestamp when the record was created. |
| `updated_at` | Timestamp when the record was last updated. |

## Table Relationships

The database contains three one-to-many (1:N) relationships:

| Relationship | Cardinality | Description |
|---|---|---|
| Users → Events | 1:N | One organizer can create multiple events, but each event belongs to one organizer. |
| Users → Bookings | 1:N | One user can make multiple bookings, but each booking belongs to one user. |
| Events → Bookings | 1:N | One event can receive multiple bookings, but each booking is associated with one event. |

**Many-to-Many (M:N) Relationship:**

Users and Events have a many-to-many relationship through the `bookings` table. One user can book multiple events, and one event can receive bookings from multiple users.

## Entity Relationship Diagram (ERD)

The ERD illustrates the three database tables, their columns, primary keys, foreign keys, constraints, and relationships.

![EventHive ERD](./ERD/drawSQL.jpg)

**[View EventHive Database ERD](https://drawsql.app/teams/rafiul-talukdar/diagrams/eventhive-database)**

## SQL Queries

All four PostgreSQL queries are available in the `queries.sql` file.

The queries cover the following SQL concepts:

| Query | SQL Concepts | Purpose |
|---|---|---|
| Query 1 | INNER JOIN | Retrieve booking history with attendee and event information, including cancelled bookings. |
| Query 2 | NOT EXISTS | Find events that have never received any bookings. |
| Query 3 | WHERE, AND, ORDER BY | Find available tech events based on the specified date and seat conditions. |
| Query 4 | WHERE, GROUP BY, HAVING, COUNT, SUM | Calculate confirmed bookings, tickets sold, and revenue for qualifying events. |

## Technologies Used

- PostgreSQL
- SQL
- DrawSQL (ERD Design)

## Viva Video

**[Watch Viva Video](https://drive.google.com/drive/folders/1KPv-NUopU42ybSxCA1YpLnXGOyjgtOvK?usp=sharing)**

## Conclusion

EventHive demonstrates how a relational database can efficiently organize and manage event-related information. Through proper table relationships, database constraints, and SQL queries, the project helps maintain data consistency and generate useful reports about event bookings, ticket sales, and revenue.

## Author

**Rafiul Talukdar**