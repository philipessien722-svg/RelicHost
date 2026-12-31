[relichost-readme.md](https://github.com/user-attachments/files/37057235/relichost-readme.md)
# 🏢 RelicHost — Hostel Accommodation & Complaint Management System

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-0f172a?style=for-the-badge)

**RelicHost** is a self-contained, single-file web application for managing a **300-room, single-building hostel** (1,200 total bedspaces). It provides dedicated portals for **Students**, **Hostel Wardens**, and **Administrators** with automated bedspace allocation, 8-digit One-Time Code (OTC) check-in verification, and an end-to-end complaint tracking workflow.

---

## ✨ Key Features

### 🔐 Authentication & Role-Based Access

* Unified dark-navy & crimson login/registration portal with password visibility toggle.
* Role-based routing for **Students**, **Hostel Wardens**, and **Administrators**.
* **Public Registration:** Open to Students and Wardens only (Administrator registration is disabled for security).
* **Warden Approval Gate:** Newly registered wardens cannot access room rosters or complaints until approved and assigned rooms by an Administrator.

### 🎓 Student Portal

* **My Allocation:** View assigned room number, bedspace (`A`–`D`), session, room occupancy (`x/4`), assigned warden, and roommates.
* **OTC Check-In Verification:** Displays a unique 8-digit **One-Time Code (OTC)** and live on-site check-in status (`Pending Check-In` / `Checked In`).
* **Room Booking:** Apply for a room or request a room change (moves status to `Pending` for admin approval).
* **Complaints:** Lodge categorized maintenance complaints (Plumbing, Electrical, Furniture, Security, Cleanliness, Other) or confidential **Complaints Concerning a Warden**, and track ticket statuses (`Open`, `Assigned`, `In Progress`, `Resolved`).

### 🛡️ Hostel Warden Portal

* **Rooms & Overview:** View all rooms assigned by the Administrator and a full bedspace-by-bedspace resident roster (`A`–`D`).
* **On-Site OTC Check-In:** Verify a student's 8-digit OTC on arrival and toggle their **Checked In** status (with timestamp logging and reset confirmation).
* **Complaints Hub:** View assigned student tickets, mark work as `In Progress` or `Resolved`, and submit new hostel-wide or room-specific maintenance complaints directly to the Admin.

### ⚙️ Administrator Portal

* **Overview Dashboard:** Live KPIs for total rooms (`300`), total bedspaces (`1,200`), occupied vs. available beds, approved students, and approved wardens.
* **Master Hostel Records:** Paginated table (15 rooms per page) covering Rooms `1–300` with live room search, occupancy badges, OTC codes, check-in status, assigned wardens, individual bedspace clearing, and bulk reset.
* **Manage Wardens:** Approve or deny pending warden requests, remove wardens, and assign/reassign rooms using **live search** or **range selection** (e.g., `1-20`, `100-150`).
* **Manage Students:** Approve or deny pending student bookings. Approving **sequentially auto-assigns** the next available room & bedspace (`A`–`D`) and generates a unique 8-digit OTC.
* **Manage Complaints:** Dispatch room and warden-submitted complaints to approved wardens, and review sensitive **Complaints Concerning Wardens** in a dedicated admin-only section.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Structure** | HTML5 (Single-File Architecture) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) (via CDN) + Custom CSS |
| **Icons & Fonts** | [Font Awesome 6.5.1](https://fontawesome.com/) & [Inter](https://fonts.google.com/specimen/Inter) |
| **Logic** | Vanilla JavaScript (ES6+) |
| **Persistence** | Browser `localStorage` (`relichost_db_v2_300rooms` & `relichost_session_v1`) |

---

## 🚀 Getting Started

Because RelicHost is a single-file application with zero build steps or backend dependencies, running it takes seconds:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/YOUR_USERNAME/relichost.git
   cd relichost
   ```
2. **Open the application:**
   * Double-click `RELIC HOST (BETTER).html` to open it directly in any modern web browser, **or**
   * Serve it locally using VS Code **Live Server** (recommended).

---

## 🔑 Demo Accounts

The app comes pre-seeded with demo data stored in `localStorage`. You can log in immediately using these credentials:

| Role | Email | Password | Status / Notes |
| :--- | :--- | :--- | :--- |
| **Administrator** | `philipessien722@gmail.com` | `abcdefg` | Full system access |
| **Student** | `student@relichost.edu` | `123456` | Approved (Room 1, Bed B) |
| **Student** | `grace@relichost.edu` | `123456` | Pending room approval |
| **Hostel Warden** | `gabriel@relichost.edu` | `123456` | Approved (Rooms `1–5`) |
| **Hostel Warden** | `larry@relichost.edu` | `123456` | Pending admin approval |

> **Tip:** To reset the database back to its initial seeded state, open your browser's DevTools (`F12`), go to **Application → Local Storage**, and delete the `relichost_db_v2_300rooms` key, then refresh the page.

---

## 📁 Project Structure

```text
relichost/
├── RELIC HOST (BETTER).html   # Complete single-file application (UI, CSS, JS, DB seed)
└── README.md                  # Project documentation
```

---

## ⚠️ Important Note

RelicHost is a **client-side prototype** that persists data in the browser's `localStorage`.

* Data is stored locally per browser/device and is not shared across different users or devices.
* Passwords are stored in plain text inside `localStorage` for demonstration purposes only. Do **not** deploy this version with real user credentials without connecting a secure backend API and database.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
