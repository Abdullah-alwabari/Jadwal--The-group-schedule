# 📅 Jadwal the group schedule

🔗 **Live Demo:**  https://abdullah-alwabari.github.io/Jadwal--The-group-schedule/

A simple web app for scheduling meetings and hangouts between family members or friends. Every group member sees the meetings added by others **instantly** from any device.

---

## ✨ Features

- **Simple login**: name + group type (Individual / Family / Friends) + group number or name.
- **Shared calendar** with three views:
  - **Day view**: like Microsoft Teams — hours stacked vertically with a current-time indicator.
  - **Week view**: 7 days side by side; clicking any day switches to day view.
  - **Month view**: full month grid.
- **Real-time sync** across all devices via Firebase Realtime Database — any meeting added by a member appears for everyone instantly.
- **Group members**: sidebar listing all members with their colors and avatars.
- **Profile**: phone number, email, profile picture (uploaded from device), and a personal color.
- **Distinct colors**: each member has a color, and every meeting they add automatically takes that color.
- **Delete meetings**: each member can delete only their own meetings.
- **Side panel**: shows the month/week/day meetings, or a "No meetings" message when empty.
- **Responsive design**: works on mobile and desktop.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML | Frontend (single `index.html` file) |
| Firebase Realtime Database | Data storage and real-time sync |
| GitHub Pages | Website hosting |
| localStorage | Saves the user session (name + group) |

---

## 🚀 Running Locally

No installation needed. Just:

1. Download `index.html`.
2. Open it in any browser.

> Note: Sync requires an internet connection because it relies on Firebase.

---

## ⚙️ Setup (Firebase)

The site is already connected to a Firebase project. If you want to use your own:

1. Create a project on [Firebase Console](https://console.firebase.google.com/).
2. Create a **Realtime Database** (choose location `asia-southeast1`).
3. From **Project Settings → General → Your apps**, add a web app and copy `firebaseConfig`.
4. Replace `firebaseConfig` inside `index.html`.
5. Set up **Rules** (see the Security section below).

---

## 🔒 Security Rules (Important)

The current Firebase rules (test mode) allow anyone to read and write until a specific date. **Before going live**, replace them with these rules in **Realtime Database → Rules**:

```json
{
  "rules": {
    "groups": {
      "$group": {
        ".read": true,
        ".write": true
      }
    }
  }
}

---

## 🤖 Built with AI

This project was built with the help of AI (Deepseek) for code generation, design, and debugging.
