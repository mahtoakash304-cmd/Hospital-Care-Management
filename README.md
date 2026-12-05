# MyHospitalCare

A modern, responsive, single-page **Hospital Care Management** web application prototype built with vanilla HTML, CSS, and JavaScript. It provides an intuitive healthcare interface for patients to explore specialists and book appointments, alongside an administrative dashboard view for tracking hospital metrics.

> ** Frontend Prototype Notice:** This project currently covers the frontend UI and client-side interactivity only. It does not persist data to a database, send real confirmation emails, or perform server-side authentication. Backend integration is planned for upcoming releases.

---

##  Key Features

- **Landing & Services Overview:** Hero section with quick-access CTAs, medical department highlights (Emergency Care, Pharmacy, Diagnostics, Maternity, Neurology), and key hospital statistics.
- **Interactive Doctor Directory:** Browse certified specialists across multiple cities and hospitals with real-time search filtering by doctor name or specialization, star ratings, and one-click appointment pre-selection.
- **Appointment Scheduling:** Validated booking form with future-date enforcement, doctor selection dropdown, booking guidelines, emergency helpline details, and confirmation modal feedback.
- **Authentication UI (Login & Register):** Tabbed sign-in and registration views with client-side validation and role-based redirection to the Admin Dashboard.
- **Admin Dashboard:** Overview panel featuring hospital KPI cards (Total Patients, Active Doctors, Monthly Appointments, Average Rating) and a color-coded appointment status tracker (`Booked`, `Completed`, `Cancelled`).
- **Responsive Dark-Mode Design:** Built with a custom Navy & Teal theme (`Playfair Display` + `DM Sans` typography) that adapts cleanly across desktop and mobile viewports.

---

## Screenshots

| Home | Appointment booking |
|:--:|:--:|
| ![MyHospitalCare home page](assets/screenshots/home.png) | ![Appointment booking page](assets/screenshots/appointment.png) |

| Sign in | Dashboard |
|:--:|:--:|
| ![Sign-in page](assets/screenshots/login.png) | ![Admin dashboard](assets/screenshots/dashboard.png) |

## Tech Stack

- **Structure & Styling:** HTML5, CSS3 (Custom Properties, Flexbox, CSS Grid, Responsive Media Queries)
- **Interactivity:** Vanilla JavaScript (ES6+)
- **Typography & Icons:** [Google Fonts](https://fonts.google.com/) (`Playfair Display` & `DM Sans`), [Font Awesome 6](https://fontawesome.com/)

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/mahtoakash304-cmd/Hospital-Care-Management.git](https://github.com/mahtoakash304-cmd/Hospital-Care-Management.git)
cd Hospital-Care-Management
2. Run Locally
You can open myhospitalcare.html directly in any web browser, or serve it via a local development server:

Bash
python -m http.server 8000
Then open http://localhost:8000/myhospitalcare.html in your browser. (An internet connection is required to load Google Fonts and Font Awesome icons from CDNs.)

🔐 Demo Credentials
To preview the Admin Dashboard flow from the Login page, use the following client-side demo credentials:

Email: admin@mhc.com

Password: admin123

(Note: Logging in with any other email/password combination redirects to the standard patient Home view.)

🗺️ Roadmap (Upcoming)
[ ] Backend & Database Integration: Connect appointment forms and user accounts to a REST API and relational database (PostgreSQL / MySQL).

[ ] Real Authentication: Implement secure JWT/session-based login for patients, doctors, and admins.

[ ] Dynamic Dashboard CRUD: Allow admins to update appointment statuses, add new doctors, and manage patient records dynamically.

[ ] Email Notifications: Automated booking confirmation emails.

👤 Author
Akash Kumar Mahto

GitHub: @mahtoakash304-cmd
