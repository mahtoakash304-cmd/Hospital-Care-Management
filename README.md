# MyHospitalCare

MyHospitalCare is a responsive, single-page hospital care management interface. It brings a doctor directory, appointment form, sign-in screens, and an admin-style dashboard together in one simple website.

> **Project status:** This is a front-end demonstration, not a production healthcare service. It does not connect to a server, send email, save appointments, or securely manage accounts or medical records. Use fictional information only.

## What you can explore

- Browse a sample directory of doctors and filter by name or specialty.
- Choose a doctor and fill out an appointment request.
- Switch between sign-in and registration screens.
- View a sample administration dashboard with illustrative metrics and appointments.
- Navigate between the home, about, doctors, appointment, login, and dashboard sections.

## Getting started

No package installation or build step is needed.

1. Download or clone this project.
2. Open `myhospitalcare.html` in a modern web browser.

For a local web server, open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000/myhospitalcare.html](http://localhost:8000/myhospitalcare.html).

The page loads Google Fonts and Font Awesome from external CDNs, so an internet connection is needed for those assets. The core page is a standalone HTML file.

## Demo sign-in

The sign-in screen accepts the following hard-coded demo administrator credentials:

- **Email:** `admin@mhc.com`
- **Password:** `admin123`

These credentials are visible in the client-side source and are for demonstration only. The sign-in and registration screens do not authenticate users or create accounts.

## Project structure

```text
Hospital Care Management/
├── .gitattributes
├── README.md
└── myhospitalcare.html
```

The HTML file contains the page markup, styles, sample doctor data, and browser-side interactions.

## Built with

- HTML
- CSS
- JavaScript
- Google Fonts and Font Awesome (loaded from CDNs)

## Before using this as a real service

Connect the interface to a properly secured backend before handling real users or health information. In particular, implement server-side authentication and authorization, secure storage, appointment persistence, and real confirmation delivery; replace the sample dashboard data; and review privacy, accessibility, and applicable healthcare regulations.
