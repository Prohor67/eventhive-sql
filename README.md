# EventHive - Event Management & Ticket Booking System

> **B8A3 PostgreSQL Database Assignment**

## Project Overview

EventHive is a PostgreSQL database project designed for managing events and ticket bookings.

It stores users, events, and booking records, and answers practical questions such as which events have never been booked, which technology events still have available seats, and how much revenue has been generated from confirmed bookings.

The project demonstrates relational database design, including primary keys, foreign keys, constraints, joins, existence checks, filtering, and aggregate queries.

---

## Design Considerations

- The database consists of three tables: users, events, and bookings.
- Users can have two roles: organizer and attendee.
- One organizer can create multiple events.
- One attendee can make multiple bookings.
- One event can have multiple bookings.
- The bookings table connects attendees and events through foreign keys.
- Event ticket prices are stored in the events table.
- Each booking stores its own total_price, preserving the original booking amount even if the event price changes later.
- Available seats must remain between zero and the total number of seats.
- Ticket prices and booking totals cannot be negative.
- Booking statuses are restricted to confirmed or cancelled using CHECK constraints.
- All SQL queries use clear table aliases and descriptive column names.

---

## Database Tables

### 1. Users Table

Stores information about event organizers and attendees.

**Attributes:**

- `id` - Primary Key.
- `name` - User's full name (required).
- `email` - Unique email address (required).
- `role` - User role (organizer or attendee).

### 2. Events Table

Stores information about events, including schedules, locations, ticket prices, and seat availability.

**Attributes:**

- `id` - Primary Key.
- `title` - Event title (required).
- `category` - Event category (required).
- `date` - Event date and time (TIMESTAMPTZ).
- `location` - Event location.
- `total_seats` - Total event capacity (greater than zero).
- `available_seats` - Remaining seats (between zero and total seats).
- `price` - Ticket price (zero or more, two decimal places).
- `organizer_id` - Foreign Key referencing `users(id)`.

### 3. Bookings Table

Stores ticket booking records made by attendees for different events.

**Attributes:**

- `id` - Primary Key.
- `event_id` - Foreign Key referencing `events(id)`.
- `attendee_id` - Foreign Key referencing `users(id)`.
- `tickets_booked` - Number of tickets booked (greater than zero).
- `total_price` - Total booking amount (zero or more).
- `status` - Booking status (confirmed or cancelled).

---

## Table Relationships

| Relationship | Cardinality | Description |
|---|---|---|
| Users → Events (organizer) | 1:N | One organizer can organize multiple events. |
| Users → Bookings (attendee) | 1:N | One attendee can make multiple bookings. |
| Events → Bookings | 1:N | One event can have multiple bookings. |
| Attendees ↔ Events | M:N | An attendee can book multiple events, and an event can have multiple attendees. The bookings table connects them. |

---

## ERD (Entity Relationship Diagram)

The database structure and relationships are illustrated in the following ERD:

[EventHive Database ERD](https://dbdiagram.io/d/Eventhive-ERD-6b28030e458fa74b3115223d)

The diagram contains all three tables, their primary keys, foreign keys, data types, and relationships.

---

## queries.sql Explanation

All four PostgreSQL queries are included in `queries.sql` in the required order.

### Query 1: INNER JOIN - Booking History

**Requirement:**

Show every booking with the attendee's name and event information, including cancelled bookings.

**Explanation:**

The bookings table is joined with users through attendee_id and with events through event_id.

INNER JOIN retrieves the corresponding attendee and event details for every booking.

Cancelled bookings are also included because there is no status filter. The results are sorted by booking ID in ascending order.

### Query 2: NOT EXISTS - Events with No Booking History

**Requirement:**

Find events that have never been booked.

**Explanation:**

NOT EXISTS checks whether any booking record exists for each event.

The inner SELECT searches the bookings table for records matching the event ID.

Only events without any booking records are returned. Events with only cancelled bookings are still considered booked.

The results are sorted by event ID.

### Query 3: WHERE - Available Tech Events

**Requirement:**

List technology events that still have available seats and start on or after February 1, 2027, at 09:00 (UTC+06:00).

**Explanation:**

The WHERE clause applies three conditions:

1. The event category must be `tech`.
2. The available seat count must be greater than zero.
3. The event date must be greater than or equal to the specified cutoff timestamp.

The cutoff is inclusive, meaning an event starting exactly at the specified time is included.

The results are sorted by event date and then event ID.

### Query 4: GROUP BY and HAVING - Ticket Sales and Revenue

**Requirement:**

Show events with more than two confirmed bookings, including the number of confirmed bookings, tickets sold, and revenue.

**Explanation:**

The bookings table is joined with events, and the WHERE clause excludes cancelled bookings.

GROUP BY groups the confirmed bookings by event ID and title.

COUNT calculates the number of confirmed booking records, while SUM calculates the total tickets sold and revenue.

HAVING filters the grouped results to include only events with more than two confirmed bookings.

Finally, the results are sorted by revenue in descending order, followed by event ID in ascending order.

---

## Key Features

- Three-table relational database design.
- Primary keys and foreign key relationships.
- UNIQUE, NOT NULL, and CHECK constraints.
- One-to-many and many-to-many relationships.
- INNER JOIN for retrieving related records.
- NOT EXISTS for identifying events without booking history.
- WHERE for filtering records.
- GROUP BY and HAVING for aggregate reporting.
- COUNT and SUM for calculating bookings, tickets, and revenue.
- Historical booking prices preserved independently of current event prices.

## Sample Dataset and Testing

The database was tested in PostgreSQL using the assignment's sample dataset:

- 5 users
- 7 events
- 15 bookings

All four SQL queries were executed and their results were checked against the expected outputs provided in the assignment.

## Repository Structure

```text
eventhive-sql/
├── README.md
└── queries.sql
```

## Technologies Used

- PostgreSQL
- SQL
- pgAdmin 4
- Git and GitHub
- dbdiagram.io

## Viva Video

The viva video will contain answers to all four assignment questions.

**Video Link:** [Viva](https://youtu.be/I--s7hVBY-I).

## Conclusion

EventHive demonstrates how a relational database can be designed to manage event information and ticket bookings efficiently.

Through primary keys, foreign keys, constraints, and four practical SQL queries, the project demonstrates fundamental PostgreSQL database design and querying concepts.

---

**Assignment:** B8A3 - EventHive PostgreSQL Database Assignment

**Author:** Md. Sybeen Abrar Prohor

**GitHub:** [Prohor67](https://github.com/Prohor67)
