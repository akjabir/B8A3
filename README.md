# EventHive Event Booking System 

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.  
It stores users, events, and bookings, and answers practical organizer questions such as which events have never received a booking, which upcoming tech events still have open seats, and how much revenue each popular event has earned.

The project demonstrates relational design (primary keys, foreign keys, CHECK constraints, and triggers) together with four core SQL query patterns: joins, existence checks, filtering, and grouped aggregation.

---

## Design Considerations
- The database has three tables: `users`, `events`, and `bookings`.
- Both `attendee` and `organizer` roles can book tickets, except an organizer cannot book tickets for their own event.
- A user can book the same event more than once, and different events can share the same title.
- Roles and booking statuses use `CHECK` constraints instead of `ENUM` types, so the allowed values are easy to maintain later.
- A booking stores `total_price` as a snapshot (`tickets_booked * events.price`) at the time of booking. Later ticket price changes do not affect earlier bookings.
- `available_seats` always stays between `0` and `total_seats`, inclusive. A new event starts with all seats available, a confirmed booking reduces availability, and cancelling a booking restores seats while keeping the row in booking history.
- Passwords are stored as hashes in `password`, never as plain text.
- Every table has `created_at` and `updated_at` timestamps populated automatically, with triggers refreshing `updated_at` whenever a row changes.
- SQL keywords are written in `UPPERCASE` and every table uses a short alias (`u`, `e`, `b`) to keep queries readable.

---

## Database Tables

### Users Table
Stores the accounts for people who organize or attend events.

Attributes:
- `id` (`BIGSERIAL`, Primary Key, auto-generated)
- `name` (`VARCHAR(100)`, required)
- `email` (`VARCHAR(255)`, Unique, required)
- `password` (`TEXT`, required, hashed)
- `role` (`VARCHAR(20)`, `attendee` or `organizer`, default `'attendee'`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, required, auto-populated)

---

### Events Table
Stores the events created by organizers.

Attributes:
- `id` (`BIGSERIAL`, Primary Key, auto-generated)
- `title` (`VARCHAR(200)`, required, not unique because different events can share a title)
- `description` (`TEXT`, required)
- `category` (`VARCHAR(50)`, required)
- `date` (`TIMESTAMPTZ`, required, event date and time)
- `location` (`VARCHAR(255)`, required)
- `total_seats` (`INTEGER`, required, greater than `0`)
- `available_seats` (`INTEGER`, required, between `0` and `total_seats`, initialized to `total_seats` on insert)
- `price` (`NUMERIC(10, 2)`, required, `0` or more, two decimal places)
- `organizer_id` (`BIGINT`, Foreign Key referencing `users(id)`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, required, auto-populated)

---

### Bookings Table
Stores every booking made by a user for an event. It links `users` and `events`.

Attributes:
- `id` (`BIGSERIAL`, Primary Key, auto-generated)
- `event_id` (`BIGINT`, Foreign Key referencing `events(id)`, required)
- `attendee_id` (`BIGINT`, Foreign Key referencing `users(id)`, required)
- `tickets_booked` (`INTEGER`, required, at least `1`)
- `total_price` (`NUMERIC(10, 2)`, required, `0` or more, fixed at booking time)
- `status` (`VARCHAR(20)`, `confirmed` or `cancelled`, default `'confirmed'`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, required, auto-populated)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | `1:N` | `N:1` | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | `1:N` | `N:1` | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | `1:N` | `N:1` | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | `M:N` | `M:N` | A user can attend many events and an event can have many attendees. The `bookings` table resolves this relationship separately from `organizer_id`. |

---

## ERD
[EventHive ERD Diagram](https://drawsql.app/teams/ak-jabir/diagrams/b8a3)

---

## `queries.sql` Explanation

All four queries are written in `queries.sql`, in order, and each one is labelled with a comment.

---

### Query 1: Booking history (`INNER JOIN`)
Requirement:  
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking. Include cancelled bookings and order by booking ID from lowest to highest.

Explanation:  
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both using `INNER JOIN`.  
Because foreign keys enforce a valid user and event on every booking, no booking row is lost.  
Both `confirmed` and `cancelled` bookings appear in the result, and `ORDER BY b.id ASC` orders the records from lowest to highest booking ID.

---

### Query 2: Events with no booking history (`NOT EXISTS`)
Requirement:  
Find events that have never received a booking. An event with only cancelled bookings still has booking history. Return the event ID, title, and category in ascending event ID order.

Explanation:  
For each event, the correlated subquery checks `bookings` for any row matching `b.event_id = e.id` regardless of status.  
`NOT EXISTS` keeps the event only when no matching booking row exists.  
An event whose bookings were all cancelled (such as Event `106`) still has booking history, so it is excluded.

---

### Query 3: Available tech events (`WHERE`, `AND`, `ORDER BY`)
Requirement:  
Find events in the `tech` category that have at least one available seat and start on or after `2027-02-01 09:00:00+06` (Dhaka time). Return the event ID, title, available seats, and price. Sort by start time, then event ID, both ascending.

Explanation:  
Three conditions are combined with `AND`: `e.category = 'tech'`, `e.available_seats >= 1`, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`.  
The fixed `TIMESTAMPTZ` cutoff ensures the exact start time is included and works the same way regardless of when the query is run.  
Sold-out tech events (such as Event `104`) and earlier events (such as Event `106`) are filtered out.  
Results are ordered by `e.date ASC, e.id ASC`.

---

### Query 4: Ticket sales and revenue (`GROUP BY`, `HAVING`, `COUNT`, `SUM`)
Requirement:  
Report only events with more than two confirmed bookings. Show event ID, title, number of confirmed bookings, total tickets sold, and revenue from confirmed bookings. Keep events with the same title separate. Sort by highest revenue first, then smallest event ID first.

Explanation:  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping so they do not affect booking counts, ticket totals, or revenue.  
`GROUP BY e.id, e.title` creates one group per event ID, keeping distinct events with the same title (such as Events `101` and `104`) separate.  
`HAVING COUNT(b.id) > 2` removes events with two or fewer confirmed bookings after aggregation (such as Event `102`).  
Results are sorted with `ORDER BY revenue DESC, e.id ASC` so ties in revenue (Events `101` and `107`) place the smaller event ID first.

---

## Key Features
- Clean three-table relational design with primary keys, foreign keys, `CHECK` constraints, and triggers
- Historical price snapshotting via `bookings.total_price`
- Automatic seat management and `updated_at` timestamp maintenance
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `AND`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, and `ORDER BY`
- Tested in PostgreSQL against the sample dataset (`5` users, `7` events, `15` bookings)

---

## Viva Video
[EventHive Viva Video](https://drive.google.com/drive/u/0/folders/1u3eyPklTBU6ViK3jDCBvxSkDak8I8bfs)

---

## Conclusion
EventHive shows how an event booking platform can be modeled with three related PostgreSQL tables, enforced with constraints and triggers, and queried reliably with joins, existence checks, filters, and grouped reports.
