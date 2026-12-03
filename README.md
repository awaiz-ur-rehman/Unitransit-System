# UniTransit — Smart University Transportation System

UniTransit digitises university bus operations in one web application. Students see
routes, timetables, live bus status, estimated arrival times and occupancy; drivers
start and end trips and record a check-in at every stop; administrators manage
students, drivers, buses, routes, stops, schedules, monitoring, announcements and
issue reports.

The project follows the UniTransit SRS and the SE1001 ITSE course project brief:
a static website with a Local Storage data layer, deployed on GitHub Pages.

## Live site

The live GitHub Pages link will be added here after deployment.

## Demo accounts

| Role | User ID / roll number | Password |
| --- | --- | --- |
| Student (Route R-02, bus on the road) | `25F-6503` | `student123` |
| Student (Route R-01) | `25F-3037` | `student123` |
| Driver (UT-14) | `D-101` | `driver123` |
| Driver (UT-27) | `D-102` | `driver123` |
| Administrator | `A-001` | `admin123` |

A deactivated student (`25F-9900`) is included to demonstrate the login refusal for
inactive accounts.

## Run the project

No build step and no server code are required.

1. Download or clone the repository.
2. Open `index.html` in a browser, or serve the folder with any static server
   (for example `python3 -m http.server 3000`) and open `http://localhost:3000`.
3. Sign in with one of the demo accounts above.

Students sign in with the roll number and password an administrator issues them (Administrator → Students → **Add student**).

Demo data is seeded into Local Storage on the first visit. It is never overwritten on
reload; use **Reset demo data** on the sign-in page to restore the original dataset.

## Features

### Student

- Dashboard with the assigned route, current bus status, occupancy, delay, next
  departure, recent notifications and the available buses.
- Routes and schedules: every route with stops in travelling order and the timetable
  for any day of the week (routes without a departure on that day show “No scheduled trips”).
- Bus tracking based on the driver's latest stop check-in: last reported stop, update
  time, current delay, occupancy and ETA at any stop, with a warning when the last
  update is more than five minutes old.
- Notifications limited to the assigned route and to notices sent to all students,
  including past notifications.
- Issue report submission with category, description, optional bus and route, plus
  the status and administrator response of every report.

### Driver

- Dashboard with the assigned bus and route, today's departures, trip state, bus
  status and occupancy.
- My route: stops with scheduled times and a **Start trip** action for an assigned,
  non-cancelled departure that operates today.
- Active trip: next stop, one-tap stop check-in with optional status and occupancy,
  a status-only update, recorded stop history with delays, and end trip.
- Stop check-ins enforce travelling order, reject duplicate arrivals, recalculate the
  delay, update the bus's last reported stop and notify students when the status
  becomes Delayed, Breakdown or Not in Service.

### Administrator

- Overview with ten live totals calculated from stored records, active trips and the
  fleet status mix.
- Student management: add a student by **roll number** and a password you choose — the account is created immediately, gives the student a working login, and can be assigned a route. Also edit, view, deactivate/reactivate.
- Driver management: add, edit, contact details, bus assignment, deactivate/reactivate.
- Bus management: add, edit, capacity, status, driver assignment, deactivate/reactivate.
- Route management: create, edit, delete, add stops and reorder them with up/down controls.
- Stop management: add, edit and delete stops (deletion is blocked while a route uses it).
- Schedule management: route, bus, driver, operating days, departure time and arrival
  time at every stop, with order validation, midnight wrap, bus/driver conflict checks
  and cancellation.
- Bus monitoring: status, occupancy, last reported stop and last update time for every
  bus, stale updates marked “Not recently updated”, filters and 15-second refresh.
- Announcements to one route or to all students.
- Issue reports: review, change status (Open, In Review, Resolved) and add a response.

## Business rules implemented

- Role-based access and a session that ends after 30 minutes of inactivity.
- Passwords are stored as salted hashes in Local Storage (demo only).
- Bus status values: On Time, Delayed, Breakdown, Not in Service.
- Occupancy values: Low (< 40%), Medium (40–74%), High (75%+), Full.
- `ETA = scheduled arrival at the stop + delay recorded at the last stop check-in`,
  with midnight-safe time arithmetic.
- A bus update older than five minutes during an active trip is labelled
  “Not recently updated”; the stored status is never changed automatically.
- Service changes generate notifications for the affected route.

## Project structure

```
unitransit/
├── index.html                  landing page
├── login.html                  role-aware sign in
├── student/                    dashboard, routes, tracking, notifications, issues
├── driver/                     dashboard, my-route, active-trip
├── admin/                      dashboard, students, drivers, buses, routes, stops,
│                               schedules, monitoring, announcements, issues
├── assets/css/                 style, auth, student, driver, admin, responsive
├── assets/js/
│   ├── storage.js              Local Storage data access layer
│   ├── data.js                 demo dataset and initialisation
│   ├── auth.js                 login, session and role guards
│   ├── utils.js, eta.js        formatting, clock arithmetic, delay and ETA
│   ├── routes.js, buses.js, schedules.js, trips.js,
│   │   notifications.js, issues.js   domain logic
│   ├── validation.js           form reading and field errors
│   ├── ui.js                   shell, icons, tables, modals, toasts
│   ├── student.js, driver.js, admin.js   page controllers
│   └── app.js                  bootstrap and routing
└── assets/images/favicon.svg
```

All styles live in external CSS files and every event handler is attached from
external JavaScript; there are no inline `style` attributes or `onclick` handlers.

## Data model

Collections stored in Local Storage: `users`, `students`, `drivers`, `administrators`,
`buses`, `routes`, `busStops`, `schedules`, `trips`, `stopCheckIns`, `notifications`,
`announcements`, `issueReports`. Records are linked by ID; trips reference a schedule,
bus, driver and route; check-ins reference a trip and a stop.

## Limitations (academic simulation)

- Data is stored in the browser's Local Storage, so it is per device and per browser.
  It does not support multi-user concurrency or automatic server backups.
- Bus location is the driver's last stop check-in, not GPS; there is no map integration.
- Passwords are hashed in the browser for demonstration. Production authentication
  must verify credentials on a server with a slow password hash.
- There is no SMS or email delivery; all notifications are in-app.
