# EventHive — PostgreSQL Database Assignment (B8A3)

## Project Overview

EventHive is an event management and ticket booking database built using PostgreSQL. It manages users, events, and ticket bookings while maintaining relationships and data integrity through primary keys, foreign keys, and constraints.

## Database Tables

The database consists of three tables:

### 1. Users
Stores information about organizers and attendees.

| Column | Description |
|---|---|
| id | Primary key |
| name | User's full name |
| email | Unique email address |
| role | Organizer or attendee |

### 2. Events
Stores event details, including schedules, locations, seat availability, and ticket prices.

| Column | Description |
|---|---|
| id | Primary key |
| title | Event title |
| category | Event category |
| date | Event date and time |
| location | Event location |
| total_seats | Total event capacity |
| available_seats | Remaining seats |
| price | Ticket price |
| organizer_id | Foreign key referencing users(id) |

### 3. Bookings
Stores ticket booking records made by attendees.

| Column | Description |
|---|---|
| id | Primary key |
| event_id | Foreign key referencing events(id) |
| attendee_id | Foreign key referencing users(id) |
| tickets_booked | Number of tickets booked |
| total_price | Total booking amount |
| status | Confirmed or cancelled |

## Entity Relationships

- One user (organizer) can organize multiple events.
- One event can have multiple bookings.
- One user (attendee) can make multiple bookings.
- Each booking belongs to one event and one attendee.

## SQL Queries

This assignment includes four PostgreSQL queries:

1. **Booking History:** Retrieves all bookings with attendee and event information, including cancelled bookings.
2. **Events with No Booking History:** Finds events that have never been booked using `NOT EXISTS`.
3. **Available Tech Events:** Retrieves available technology events starting on or after the specified date and time.
4. **Ticket Sales and Revenue:** Calculates confirmed booking counts, tickets sold, and revenue for events with more than two confirmed bookings.

## Technologies Used

- PostgreSQL
- SQL
- pgAdmin 4
- Git and GitHub

## Repository Structure

```text
eventhive-sql/
├── README.md
└── queries.sql
```

## Author

**Md. Sybeen Abrar Prohor**

GitHub: [Prohor67](https://github.com/Prohor67)

## Assignment

B8A3 — EventHive PostgreSQL Database Assignment
