# EventHive — Event Management Database

> **Assignment 3: Database Design & SQL Queries**  
> **Database:** PostgreSQL

## Project Overview

EventHive is a PostgreSQL database for an event management platform.

It stores users, events and bookings. It also supports booking history, event availability, ticket sales and revenue reports.

The project demonstrates relational database design and core SQL operations.

---

## Design Considerations

- The database has three tables: `users`, `events` and `bookings`.
- Users can have the `attendee` or `organizer` role. The default role is `attendee`.
- Both roles can book events. Organizers cannot book their own events.
- Each event belongs to one organizer.
- A user can book the same event more than once.
- Booking status can be `confirmed` or `cancelled`. The default is `confirmed`.
- Confirmed bookings reduce available seats.
- Cancelled bookings restore seats but remain in the database.
- Each booking stores its price at the time of booking.
- Cancelled bookings do not count towards ticket sales or revenue.
- Event capacity must be greater than zero.
- Available seats must be between zero and total capacity.
- Event prices cannot be negative.
- Each booking must contain at least one ticket.
- Monetary values use two decimal places.
- Passwords are stored as hashes.
- All tables have `created_at` and `updated_at` timestamps.

---

## Database Tables

### Users

Stores attendees and organizers.

**Attributes:**

- `id` — Primary Key, auto-generated
- `name` — Required
- `email` — Required, unique
- `password_hash` — Required
- `role` — `attendee` or `organizer`; default `attendee`
- `created_at`, `updated_at` — Automatic timestamps

### Events

Stores events created by organizers.

**Attributes:**

- `id` — Primary Key, auto-generated
- `title` — Required, not unique
- `description` — Required
- `category` — Required
- `event_date` — Required, date and time
- `location` — Required
- `total_seats` — Greater than zero
- `available_seats` — Between zero and `total_seats`
- `price` — Zero or greater, two decimal places
- `organizer_id` — Foreign Key referencing `users.id`
- `created_at`, `updated_at` — Automatic timestamps

### Bookings

Stores event booking records.

**Attributes:**

- `id` — Primary Key, auto-generated
- `event_id` — Foreign Key referencing `events.id`
- `attendee_id` — Foreign Key referencing `users.id`
- `tickets_booked` — Greater than zero
- `total_price` — Booking price at the time of booking
- `status` — `confirmed` or `cancelled`; default `confirmed`
- `created_at`, `updated_at` — Automatic timestamps

---

## Table Relationships

| Relationship | Cardinality | Meaning |
|---|---|---|
| Users → Events | 1:N | A user can organize many events. Each event has one organizer. |
| Users → Bookings | 1:N | A user can make many bookings. Each booking belongs to one user. |
| Events → Bookings | 1:N | An event can have many bookings. Each booking belongs to one event. |

The `bookings` table connects users and events. It also stores ticket quantity, price and booking status.

---

## ERD

[View the EventHive Entity Relationship Diagram](https://drawsql.app/teams/adnan-rafi/diagrams/evenhive)

---

## SQL Queries

All four queries are in `queries.sql`. Each query has a comment that identifies its purpose.

### Query 1: Booking History — INNER JOIN

**Requirement:** Show all bookings with the user's name and event details.

**Explanation:**  
The query joins `bookings` with `users` and `events`. It uses `INNER JOIN` to retrieve the related records. It includes both confirmed and cancelled bookings. Results are sorted by booking ID in ascending order.

### Query 2: Events with No Booking History — NOT EXISTS

**Requirement:** Find events that have never been booked.

**Explanation:**  
The subquery checks for bookings that match each event. `NOT EXISTS` returns events with no matching booking. Cancelled bookings still count as booking history.

### Query 3: Available Tech Events — WHERE

**Requirement:** Find available tech events starting on or after February 1, 2027, at 09:00 (UTC+6).

**Explanation:**  
The `WHERE` clause checks three conditions:

- Category must be `tech`.
- Available seats must be greater than zero.
- Event date must be on or after the cutoff.

The query sorts results by event date and event ID in ascending order.

### Query 4: Ticket Sales and Revenue — GROUP BY and HAVING

**Requirement:** Find events with more than two confirmed bookings.

**Explanation:**  
The `WHERE` clause excludes cancelled bookings. `GROUP BY` creates one group for each event.

The query uses:

- `COUNT` to count confirmed bookings.
- `SUM` to calculate tickets sold.
- `SUM` to calculate confirmed revenue.

`HAVING` keeps events with more than two confirmed bookings. Results are sorted by revenue in descending order, then by event ID in ascending order.

---

## Key Features

- Three-table relational database.
- Primary keys and foreign keys.
- Unique user email addresses.
- Defined user roles and booking statuses.
- Event capacity and booking validation rules.
- Booking history retained after cancellation.
- Booking prices preserved at booking time.
- Confirmed-only sales and revenue reports.
- Four SQL queries tested in PostgreSQL.

---

## Viva Video

**Video Link:** https://youtu.be/YCYZ04kbJV4

The video covers:

1. Primary Keys
2. Foreign Keys
3. WHERE vs HAVING
4. INNER JOIN vs LEFT JOIN

---

## Conclusion

EventHive demonstrates relational database design with PostgreSQL. Its three tables support event management, booking records and SQL-based reports.