# CLINIQ
*Clinic Queue Management and Real-Time Notification System*

![CLINIQ Banner](./banner.png)

## Project Overview

CLINIQ is a clinic queue management and notification platform built with a React (Vite) web frontend, a Capacitor Android mobile build, and a Ktor + Exposed ORM backend connected to MySQL with real-time WebSocket updates. It streamlines check-ins, live queue monitoring, alerts, and visit records across Students, New Applicants, Personnel, and Clinic Staff (`/?staff`).

## Key Features

- **Role-Based Views & Flows:** Tailored experiences for Students, New Applicants, Personnel, and Clinic Staff (`/?staff`), including visit details and excuse slip / history views.
- **Live Queue & Staff Controls (`/?staff`):** Real-time queue updates, calling the next patient, urgent priority handling, marking no-shows, completing visits, and toggling clinic cut-off status.
- **Approaching-Turn Alerts:** Audio chime (`playAlertChime()`) and vibration (`navigator.vibrate`) when a user's queue turn is approaching.
- **Cross-Device Notification Preferences Sync:** Syncs notification settings across sessions/devices via `PUT /api/users/{id}/notifications` and `PREFERENCES_UPDATED` WebSocket broadcasts.
- **Manage Devices:** Displays active device sessions so users can view and manage signed-in devices.
- **Android Build (`app-debug.apk`):** Built via Capacitor and Gradle/Android Studio for testing on Android devices and emulators.

## Technologies Used

- **Frontend:** React, Vite, JavaScript
- **Mobile:** Capacitor Android, Android Studio, Gradle
- **Backend:** Kotlin, Ktor (`MainKt`, `Routing.kt`), Exposed ORM
- **Database:** MySQL
- **Real-Time Communication:** WebSockets

## Installation and Setup

### Prerequisites
- Node.js & npm
- JDK (`JAVA_HOME` configured in environment variables) and Android Studio / Gradle
- IntelliJ IDEA (or Kotlin/Gradle runner) for running `MainKt`
- MySQL running and configured for the backend

### Frontend & Capacitor Sync
1. Open `cliniq-frontend` and run `npm install`.
2. Build the web bundle with `npm run build`.
3. Sync with Android using `npx cap sync android`.

### Backend (`MainKt`)
1. Start MySQL and verify your backend database configuration.
2. Run `MainKt` from IntelliJ IDEA (and update static assets/`index.html` in backend resources whenever rebuilding the web bundle).

### Android Debug APK (`app-debug.apk`)
1. Ensure `JAVA_HOME` points to your JDK installation (e.g., Android Studio's `jbr` folder) and restart the terminal/IDE.
2. Inside `cliniq-frontend/android`, run `.\gradlew assembleDebug` (or `./gradlew assembleDebug`) to generate `app-debug.apk`.

## Usage Guide

1. **Start the Server & App:** Run `MainKt` on the backend and open the web app or install `app-debug.apk` on your Android device.
2. **Queue & Staff Flow:** Use the patient flow to check in and track queue status or alerts, and open `/?staff` for staff queue actions, clinic cut-off controls, and visit details.
3. **Preferences & Devices:** Update notification toggles to test cross-device sync and check active sessions under device management.
4. **Phone-to-Laptop / Hotspot Testing:** Connect both devices to the same network (such as connecting the laptop to the phone's mobile hotspot), check the laptop's IPv4 address via `ipconfig`, point the app's API/WebSocket host to that IPv4 address instead of `localhost`, and allow the Ktor port through Windows Firewall.

## Project Structure

- `cliniq-frontend/` — React (Vite) frontend application and Capacitor Android project (`android/`).
- `cliniq-backend/` — Ktor + Exposed ORM backend (`MainKt`, `Routing.kt`), static web resources, and optional APK release folder.
- `.gitignore` — Specifies ignored build outputs, dependencies, and local files.
- `README.md` — Project documentation and setup guide.

## Developers
- **Kate Hannah Bem De Leon** ('ak')
- **Cindy Pauleen Mortel** (`cindymortel-cs`)
- **Rechel Umali** (`rechelalalala`)
