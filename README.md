# CalibraCare

A web app for tracking medical equipment maintenance in hospitals. This is a student prototype built to explore how maintenance records, service schedules and equipment status can be managed in one place.

**Live demo:** https://calibracare.netlify.app/


**App:** https://calibracare.netlify.app/app.html

## Features

- **Equipment register:** store name, department, location, serial number and service interval for each device
- **Maintenance log:** record preventive, corrective, calibration and safety-inspection work with technician, cost and notes
- **Automatic due dates:** the next service date is worked out from the last service and the interval
- **Status tracking:** devices show as OK, Due soon (within 30 days), Overdue, Under repair or Retired
- **Dashboard:** counts of total, overdue, due-soon and under-repair equipment
- **Search and filter** by name, ID, department or status
- **Export to CSV and print** for audits and inspections
- **Installable and offline-capable:** works as a Progressive Web App (PWA)

## Built with

HTML, CSS and JavaScript (no frameworks), a web app manifest and service worker for installation and offline use, and browser local storage for data. Hosted on Netlify.

## How to run

Download the files and open `index.html` in a browser. To use the install and offline features, serve the folder over HTTPS (for example, on Netlify).

## Limitations

This is a **demo prototype, not for clinical or production use.**
- Data is saved only in each user's own browser, so it is not shared between devices or people
- There are no user logins, roles or audit trail
- Do not enter real hospital, patient or staff data

## Planned improvements

- Backend with a MySQL database and user login
- Role-based access (technician, biomedical engineer, admin)
- Overdue alerts by email
- Work orders and spare-parts tracking

## Author

B Sreevarshini Raj , Biomedical Engineering student
