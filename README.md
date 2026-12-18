# Salon Appointment Scheduler

An interactive Bash program backed by a PostgreSQL database that lets users schedule salon appointments from the command line. Built as part of the [freeCodeCamp Relational Databases Certification](https://www.freecodecamp.org/learn/relational-database/).

## Files

- `salon.sh` — Executable Bash script that displays available services, collects customer details, and books appointments.
- `salon.sql` — PostgreSQL database dump used to recreate the `salon` database, schema, and initial data.

## Database Schema

Database name: `salon`

| Table | Columns | Details |
| :--- | :--- | :--- |
| **`services`** | `service_id` (PK, auto-increment), `name` | Stores offered salon services (includes at least 3 services starting at `service_id = 1`). |
| **`customers`** | `customer_id` (PK, auto-increment), `phone` (`VARCHAR`, `UNIQUE`), `name` | Stores customer records, uniquely identified by phone number. |
| **`appointments`** | `appointment_id` (PK, auto-increment), `customer_id` (FK), `service_id` (FK), `time` (`VARCHAR`) | Links customers and services with the scheduled appointment time. |

## Prerequisites

- [PostgreSQL](https://www.postgresql.org/)
- Bash shell

## Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Restore the database:**
   ```bash
   psql -U postgres < salon.sql
   ```

3. **Make the script executable:**
   ```bash
   chmod +x salon.sh
   ```

4. **Run the appointment scheduler:**
   ```bash
   ./salon.sh
   ```

## How It Works

1. Displays a numbered list of available services (`#) <service>`).
2. Prompts for a service selection (`SERVICE_ID_SELECTED`). If an invalid ID is entered, the service list is shown again.
3. Prompts for the customer's phone number (`CUSTOMER_PHONE`).
4. If the phone number is not found in the `customers` table, prompts for the customer's name (`CUSTOMER_NAME`) and adds them to the database.
5. Prompts for the preferred appointment time (`SERVICE_TIME`).
6. Inserts the appointment into the `appointments` table, outputs the confirmation message, and exits:
   ```text
   I have put you down for a <service> at <time>, <name>.
   ```

## Example

```text
1) cut
2) color
3) perm

Which service would you like?
1

What's your phone number?
555-555-5555

I don't have a record for that phone number, what's your name?
Fabio

What time would you like your cut, Fabio?
10:30

I have put you down for a cut at 10:30, Fabio.
```
