# Hader — teacher attendance demo

Clickable front-end prototype of Hader (حاضر), a teacher-attendance system for schools, built by ElwanTech.

It is a single self-contained index.html: no build step, no backend, no dependencies. Open it and click through the 11 screens.

## What is inside

- Classroom kiosk on an Android tablet: current lesson, teacher, time left to sign in on time, next lesson.
- Sign-in: NFC card, PIN keypad, rotating QR. The keypad and the NFC zone both complete a sign-in and show the result.
- Admin: dashboard with live lesson status, teachers, classrooms and tablets, weekly timetable, reports with CSV export and print view, notification log with filters, users and permissions matrix.
- Teacher view with a working sign-in button and monthly summary.
- Login screen that takes you into the dashboard.

Working interactions: hash routing between the 11 screens, PIN/NFC sign-in, teacher sign-in, search on teachers and classrooms, filters on the notification log, add-teacher and add-class dialogs (in memory), CSV export of the report table, and print view.

Everything is Arabic, right-to-left, with demo data. Nothing is saved: reloading resets the demo. This is a design prototype, not the production system.

## Run it

Open index.html in any browser, or visit the GitHub Pages URL for this repository.

## Note

Screens use a fictional school and teachers as demo data.
