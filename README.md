# 🪑 Smart Exam Seating

A web-based application that automates examination seating arrangements, manages room allocation, and enables students to find their assigned examination rooms.

## 👨‍💻 Repository Maintainer

**Sharath Lakkakula**

- 🎓 BE in Information Technology
- 🏫 Sreenidhi Institute of Science and Technology
- 📍 Hyderabad, India
- 💻 [GitHub](https://github.com/Sharath933)
- 🔗 [LinkedIn](https://www.linkedin.com/in/lakkakula-sharath-46ba48293/)

---

## 🔍 Overview

Smart Exam Seating simplifies examination management through automated seating allocation.

- **Students:** Find their allocated examination room using their roll number.
- **Admins:** Configure rooms, select branches, enter roll number ranges and generate seating arrangements.

## ✨ Features

- Automated seating allocation
- Branch-wise student distribution
- Room capacity management
- Student room lookup
- Roll number validation
- Duplicate allocation checks
- MongoDB database integration
- Downloadable PDF reports

## 🛠️ Technology Stack

| Technology | Tools |
|------------|-------|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | MongoDB |
| API | REST API, Axios |
| PDF Generation | ReportLab |
| Development Tools | VS Code, Git, GitHub |

---

## 🏠 Homepage

![Homepage](./homepage.png)

## 🚀 Getting Started

### Prerequisites

- Python 3
- Node.js
- MongoDB
- Git
- VS Code (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Sharath933/smart-exam-seating.git
cd smart-exam-seating
```

### 2. Backend Setup

Start your local MongoDB service and run the following commands in Windows Command Prompt.

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install flask flask-cors pymongo reportlab
python app.py
```

Backend URL: http://localhost:5000

### 3. Frontend Setup

Open another terminal in the project root directory.

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: http://localhost:5173

---

## 🧑‍💼 Admin Panel

![Admin Seating Panel](./adminpage.png)

### Features

- Select examination rooms.
- Select multiple branches.
- Enter starting and ending roll numbers.
- Validate student information.
- Generate seating arrangements.
- Download printable PDF reports.

### Available Actions

| Button | Functionality |
|--------|---------------|
| Submit | Saves input data to MongoDB |
| Generate | Generates the seating arrangement |
| Download PDF | Downloads the seating report |

---

## 🧠 Seating Allocation Algorithm

The application uses a branch-wise round-robin approach to distribute students across available seats.

### Working Process

1. Collect student roll number ranges.
2. Validate room capacity.
3. Group students according to their branches.
4. Allocate seats by alternating between branches.
5. Leave unused seats blank.
6. Store the generated arrangement in MongoDB.
7. Generate a printable PDF report.

The algorithm aims to reduce same-branch adjacency, although complete separation is not guaranteed.

---

## 🗃️ Database Management

![MongoDB Database](./database.png)

**Database:** exam_seating

| Collection | Purpose |
|------------|---------|
| raw_data | Stores submitted information |
| seating_arrangement | Stores generated seating plans |

---

## 🪑 Seating Arrangement Output

![Seating Arrangement](./seating%20arrangement.png)

### Example Layout

- Room Number: C-301
- Rows: 6
- Columns: 5
- Total Capacity: 30
- Output Format: PDF

Each occupied seat displays the student's roll number and branch.

---

## 🎓 Student Room Lookup

![Student Room Lookup](./student%20lookup.png)

Students can find their allocated examination room by entering their roll number.

### Example

- Roll Number: 1601-22-733-010
- Room Number: C-301
- Date: Current lookup date

---

## 🔮 Future Enhancements

- Graph coloring-based seating optimization
- Email notifications
- Excel report generation
- QR code-based seat lookup
- Secure administrator authentication
- Cloud deployment

---

## 📬 Contact

**Sharath Lakkakula**

- [GitHub](https://github.com/Sharath933)
- [LinkedIn](https://www.linkedin.com/in/lakkakula-sharath-46ba48293/)

---

⭐ If you find this project useful, consider giving it a star!
