# SOLY ACADEMIC HUB

SOLY ACADEMIC HUB is a lightweight, responsive web platform designed to connect students, teachers, and administrators in private digital classrooms. It supports uploading learning materials, creating timed multiple-choice and theory tests, submitting student questions, and sharing live session links.

---

## Project Structure

```text
soly_academic_hub/
├── index.html             # Complete application (HTML, CSS, and JavaScript)
├── README.md              # Project documentation and usage guide
└── assets/                # Images used across the landing page
    ├── learning-1.jpg
    ├── learning-2.jpg
    └── learning-3.jpg
```

---

## Getting Started

Because this build runs purely in the browser without requiring a backend server or build step:

1. Extract the ZIP archive.
2. Open `soly_academic_hub/index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
3. All data (classes, registered users, resources, tests, and results) is stored locally in your browser via `localStorage`.

> **Note:** Because data is saved in browser storage (`localStorage`), clearing browser site data will reset the hub, and uploaded files are limited to **1.2 MB** per file.

---

## User Roles & Login Access

Click **Portal Login** (or **Access your portal**) on the home page and enter a Registration ID:

### 1. Administrator
- **Master Registration ID:** `SOLY2022`
- **First-Time Setup:** Enter `SOLY2022`, then create an administrator account using an email address and a password (minimum 8 characters).
- **Capabilities:**
  - Create and manage private classes.
  - Register teachers and students (generates unique Registration IDs automatically).
  - Delete user accounts or classes.
  - Upload learning materials, publish timed tests, and post live meeting links across any class.

### 2. Teacher
- **Registration ID:** Generated when an Administrator registers the teacher (e.g., `KWAME4821`).
- **Capabilities:**
  - Create private classes and enroll registered students.
  - Register new students into classes.
  - Upload learning resources (PDFs, documents, images, or external URLs).
  - Build timed multiple-choice and theory assessments.
  - Review student submissions and publish live class links (Google Meet, Zoom, etc.).

### 3. Student
- **Registration ID:** Generated when an Administrator or Teacher registers the student.
- **Capabilities:**
  - Access enrolled private classrooms.
  - View and download learning materials and past questions.
  - Take timed tests with automatic grading for multiple-choice questions.
  - Submit questions or attached files to tutors for assistance.
  - Join scheduled live virtual sessions.

---

## What Was Fixed in This Update

- **Fixed Non-Working Modal Buttons (`openModal`):** Previously, a duplicate script block overwrote `openModal()` and referenced `window.__originalOpenModal` (which was never assigned), causing buttons such as **Upload learning material**, **Create a timed test**, **Submit a question**, and **Add a live class** to fail silently. All modal triggers now open properly.
- **Class Context Support:** Quick actions from the Administrator or Teacher Overview dashboard now provide a class dropdown selector when no specific classroom is currently open, ensuring resources, tests, and live links always attach cleanly to a valid class.

- **Assignments Section:** Added a dedicated **Assignments** section in the workspace sidebar and inside private classrooms where teachers and administrators can upload assignment files in multiple formats (PDF, Word, PowerPoint, Excel, CSV, TXT, ZIP/RAR, OpenDocument, and images) or external links, and students can download assignments and submit completed files.
