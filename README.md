# Personal Portfolio Website

A full-stack personal portfolio website built using **Flask**, **SQLite**, **HTML**, **CSS**, and **JavaScript**. This project serves as a digital portfolio to showcase personal information, technical skills, projects, education, certifications, and contact details in a professional and responsive manner.

## 📌 Project Overview

The Personal Portfolio Website is designed to provide a centralized platform for presenting professional achievements, technical expertise, and project experience. The application includes dynamic project management, a contact form, database integration, and a modern responsive user interface.

This project was developed as part of the **Thiranex Internship Program** to demonstrate full-stack web development skills and practical implementation of frontend-backend integration.

---

## 🚀 Features

### 🏠 Home Section
- Professional introduction
- Profile photo
- Career objective
- Resume download button
- Social media links

### 👨‍💻 About Section
- Personal background
- Education details
- Career interests
- Technical goals

### 🛠 Skills Section
- Programming Languages
- Web Development Technologies
- Database Technologies
- Cybersecurity Skills

### 📂 Projects Section
- Display project details dynamically
- Project descriptions
- Technology stack used
- GitHub repository links

### 🎓 Education Section
- Academic qualifications
- Institution details
- Graduation information

### 🏆 Certifications Section
- Internship Certificates
- Technical Certifications
- Course Completion Certificates

### 📞 Contact Section
- Contact form
- User message submission
- Database storage for messages

### 🔐 Admin Features (Optional)
- Admin Login
- Add Projects
- Update Projects
- Delete Projects
- View Contact Messages

---

## 💻 Technologies Used

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

### Backend
- Python
- Flask

### Database
- SQLite

### Development Tools
- VS Code
- Git
- GitHub

---

## 📂 Project Structure

```text
portfolio-website/
│
├── app.py
├── portfolio.db
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── projects.html
│   ├── contact.html
│   ├── about.html
│   └── admin.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│       └── profile.jpg
│
└── README.md
```

---

## 🗄 Database Schema

### Projects Table

```sql
CREATE TABLE projects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    github_link TEXT,
    technologies TEXT
);
```

### Contact Messages Table

```sql
CREATE TABLE contacts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    message TEXT NOT NULL
);
```

---

## ⚙️ Installation Guide

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/personal-portfolio-website.git
cd personal-portfolio-website
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Mac/Linux

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install flask
```

### Step 5: Run Application

```bash
python app.py
```

### Step 6: Open Browser

```text
http://127.0.0.1:5000
```

---

## 📸 Screenshots

### Home Page
- Professional profile introduction
- Navigation bar
- Resume button

### Skills Section
- Technical skills displayed using cards/progress bars

### Projects Section
- Dynamic project showcase

### Contact Page
- User message form

---

## 🎯 Learning Outcomes

Through this project, the following concepts were learned and implemented:

- Frontend Development
- Responsive Web Design
- Flask Framework
- Database Integration
- CRUD Operations
- Form Handling
- Backend Development
- Full Stack Application Development
- Git and GitHub Version Control

---

## 🔮 Future Enhancements

- User Authentication System
- Dark Mode Support
- Project Search Functionality
- Resume Builder Integration
- Blog Section
- Email Notification System
- Admin Dashboard Analytics

---

## 📈 Expected Outcome

A professional portfolio website capable of showcasing personal achievements, skills, certifications, and projects while demonstrating practical knowledge of full-stack web development and database integration.

---

## 👨‍🎓 Internship Information

**Internship Program:** Thiranex Internship Program

**Domain:** Full Stack Web Development

**Project:** Personal Portfolio Website

---

## 👤 Author

**Dharani Prathipati**

Computer Science Engineering Student

GitHub: https://github.com/DharaniP-27

LinkedIn: Add Your LinkedIn Profile Link

---

## 📄 License

This project is developed for educational and internship purposes. Free to use and modify for learning purposes.# Thiranex-task-1
