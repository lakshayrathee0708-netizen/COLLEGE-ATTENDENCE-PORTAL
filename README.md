# 🎓 Student Attendance Management Portal

A lightweight, responsive, single-page web application built using **pure HTML, CSS, and JavaScript** for managing daily classroom attendance. Designed for educators to effortlessly add students, mark attendance statuses, and track real-time attendance metrics without any external build tools or backend dependencies.

---

## ✨ Key Features

- **Institutional Header & Live Date:** Displays the college header along with the dynamically formatted current date.
- **Quick Student Enrollment:** Add new students via the input field using either the **Add Student** button or the `Enter` key, complete with empty-input and duplicate-name validation.
- **Real-Time Attendance Dashboard:** Automatically calculates and updates **Total Students**, **Present**, and **Absent** counts immediately upon any status change or roster update.
- **Interactive Class Roster:**
  - Individual **Present**, **Absent**, and **Remove** controls for every student.
  - Dynamic status badges (`Present`, `Absent`, `Unmarked`) and generated initials avatars.
  - Bulk utility actions including **Mark All Present** and **Reset Sample** to restore initial demo data.
- **Zero-Dependency & Single-File Architecture:** Runs directly in any modern web browser with no installation, bundler, or server required.
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile viewports.

---

## 🛠️ Tech Stack

- **HTML5:** Semantic structure and accessible form controls.
- **CSS3:** Custom properties (CSS variables), Flexbox, CSS Grid, and responsive media queries.
- **Vanilla JavaScript (ES6+):** DOM manipulation, state management, event handling, and HTML escaping for input sanitization.

---

## 📂 Project Structure

```text
student-attendance-management/
├── index.html      # Complete single-file application (HTML, CSS, and JS)
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

Because this project uses pure frontend technologies with zero dependencies, setup takes seconds:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/student-attendance-management.git
   ```
2. **Navigate to the project folder:**
   ```bash
   cd student-attendance-management
   ```
3. **Launch the application:**
   - Double-click `index.html` to open it directly in your default browser, **or**
   - Use the **Live Server** extension in VS Code for local development.

---

## 📖 Usage Guide

1. **Add a Student:** Type a student's full name into the input box and click **+ Add Student** (or press `Enter`).
2. **Mark Attendance:** Click **Present** or **Absent** next to any student's name to update their badge and recalculate the top summary counters.
3. **Bulk Actions:** Use **Mark All Present** to mark the entire class at once, or **Reset Sample** to restore the default sample roster.
4. **Remove a Student:** Click **Remove** on any student row to delete them from the active roster.

---

## 🔮 Future Enhancements

- [ ] Persist attendance records across browser refreshes using `localStorage`.
- [ ] Export daily attendance reports as `.csv` files.
- [ ] Add search and filter controls (`All`, `Present`, `Absent`, `Unmarked`).
- [ ] Include student roll numbers alongside student names.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
