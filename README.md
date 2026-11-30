<p align="center">
  <img src="./banner.png" alt="CLINIQ Banner" width="100%" />
</p>

<p align="center">
  <strong>Clinic Queue Management and Real-Time Notification System</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Vite-990000?style=for-the-badge&logo=react&logoColor=white" alt="React Vite" />
  <img src="https://img.shields.io/badge/Capacitor-Android-0F1B4C?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor Android" />
  <img src="https://img.shields.io/badge/Kotlin-Ktor-990000?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin Ktor" />
  <img src="https://img.shields.io/badge/MySQL-Database-0F1B4C?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/WebSockets-Real--Time-990000?style=for-the-badge" alt="WebSockets" />
</p>

<p align="center">
  <a href="#-project-overview">Overview</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-technologies-used">Technologies</a> •
  <a href="#-installation-and-setup">Setup</a> •
  <a href="#-usage-guide">Usage</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-developers">Developers</a>
</p>

---

## 📋 Project Overview

**CLINIQ** is a clinic queue management and notification platform built with a **React (Vite)** web frontend, a **Capacitor Android** mobile build, and a **Ktor + Exposed ORM** backend connected to **MySQL**, with real-time **WebSocket** updates.

It streamlines check-ins, live queue monitoring, alerts, and visit records for four types of users:

| Role | Description |
| :--- | :--- |
| 🎓 **Students** | Enrolled students who check in and track their queue turn |
| 📝 **New Applicants** | Students applying for admission who need clinic services |
| 🏫 **Personnel** | Faculty and staff using clinic services |
| 🩺 **Clinic Staff** | Manage the live queue and visits through `/?staff` |

---

## ✨ Key Features

- **Role-Based Views & Flows** — Tailored experiences for Students, New Applicants, Personnel, and Clinic Staff (`/?staff`), including visit details and excuse slip / history views.
- **Live Queue & Staff Controls (`/?staff`)** — Real-time queue updates, calling the next patient, urgent priority handling, marking no-shows, completing visits, and toggling clinic cut-off status.
- **Approaching-Turn Alerts** — Audio chime (`playAlertChime()`) and vibration (`navigator.vibrate`) when a user's queue turn is approaching.
- **Cross-Device Notification Preferences Sync** — Syncs notification settings across sessions and devices via `PUT /api/users/{id}/notifications` and `PREFERENCES_UPDATED` WebSocket broadcasts.
- **Manage Devices** — Displays active device sessions so users can view and manage signed-in devices.
- **Android Build (`app-debug.apk`)** — Built via Capacitor and Gradle/Android Studio for testing on Android devices and emulators.

---


## 📱 Screenshots

### Patient Interface

| Sign In | Queue Status | Your Turn |
| :---: | :---: | :---: |
| <img src="./screenshots/sign-in.jpg" alt="Patient Sign In" width="220" /> | <img src="./screenshots/queue-status.jpg" alt="Queue Status" width="220" /> | <img src="./screenshots/your_turn.jpg" alt="Your Turn Notification" width="220" /> |
| Allows patients to securely sign in using their CLINIQ credentials. | Displays the patient's queue number, current queue status, and estimated waiting time. | Notifies patients when their queue number is called by clinic staff. |

### Clinic Staff Interface

| Staff Dashboard | Manage Queue | Call Next Patient |
| :---: | :---: | :---: |
| <img src="./screenshots/staff_dashboard.png" alt="Staff Dashboard" width="320" /> | <img src="./screenshots/manage_queue.png" alt="Queue Management" width="320" /> | <img src="./screenshots/call_next.png" alt="Call Next Patient" width="320" /> |
| Provides an overview of patient queues, waiting patients, priority cases, and clinic status. | Allows clinic staff to monitor patient tickets and manage queue priorities. | Enables clinic staff to call the next eligible patient and update their queue status. |

---

## 🛠️ Technologies Used

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, JavaScript |
| **Mobile** | Capacitor Android, Android Studio, Gradle |
| **Backend** | Kotlin, Ktor (`MainKt`, `Routing.kt`), Exposed ORM |
| **Database** | MySQL |
| **Real-Time Communication** | WebSockets |

---

## 🚀 Installation and Setup

### Prerequisites

- **Node.js & npm**
- **JDK** (`JAVA_HOME` configured in environment variables) and **Android Studio / Gradle**
- **IntelliJ IDEA** (or a Kotlin/Gradle runner) for running `MainKt`
- **MySQL** running and configured for the backend

### 1. Frontend & Capacitor Sync

```bash
cd cliniq-frontend
npm install
npm run build
npx cap sync android
```

### 2. Backend (`MainKt`)

1. Start MySQL and verify your backend database configuration.
2. Run `MainKt` from IntelliJ IDEA.

> [!NOTE]
> Update the static assets / `index.html` in the backend resources whenever you rebuild the web bundle.

### 3. Android Debug APK (`app-debug.apk`)

1. Make sure `JAVA_HOME` points to your JDK installation (for example, Android Studio's `jbr` folder), then restart the terminal/IDE.
2. Inside `cliniq-frontend/android`, run:

```bash
# Windows
.\gradlew assembleDebug

# macOS / Linux
./gradlew assembleDebug
```

This generates `app-debug.apk`.

---

## 📖 Usage Guide

1. **Start the Server & App** — Run `MainKt` on the backend, then open the web app or install `app-debug.apk` on your Android device.
2. **Queue & Staff Flow** — Use the patient flow to check in and track queue status or alerts. Open `/?staff` for staff queue actions, clinic cut-off controls, and visit details.
3. **Preferences & Devices** — Update notification toggles to test cross-device sync, and check active sessions under device management.
4. **Phone-to-Laptop / Hotspot Testing** — To test on a real phone:
   - Connect both devices to the same network (for example, connect the laptop to the phone's mobile hotspot).
   - Check the laptop's IPv4 address using `ipconfig`.
   - Point the app's API/WebSocket host to that IPv4 address instead of `localhost`.
   - Allow the Ktor port through Windows Firewall.

---

## 📁 Project Structure

```text
CLINIQ/
├── cliniq-frontend/   # React (Vite) frontend and Capacitor Android project (android/)
├── cliniq-backend/    # Ktor + Exposed ORM backend (MainKt, Routing.kt), static web resources, optional APK release folder
├── .gitignore         # Ignored build outputs, dependencies, and local files
└── README.md          # Project documentation and setup guide
```

---

## 👩‍💻 Developers

| Name | GitHub |
| :--- | :--- |
| **Kate Hannah Bem De Leon** | [@kateehannah](https://github.com/kateehannah) |
| **Cindy Pauleen Mortel** | [@cindymortel-cs](https://github.com/cindymortel-cs) |
| **Rechel Umali** | [@rechelalalala](https://github.com/rechelalalala) |

---

<p align="center">
  <img src="./footer_wave_logo.png" alt="CLINIQ Footer" width="100%" />
</p>
