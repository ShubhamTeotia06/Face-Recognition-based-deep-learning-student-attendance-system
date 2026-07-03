# Face Recognition-based Deep Learning Student Attendance System

## 📋 Overview
A Flask-based web application that uses **deep learning** and **face recognition** to automatically mark student attendance in real-time using camera feeds.

## 🎯 Key Features

### Deep Learning Components
- **Haar Cascade Classifier**: Real-time face detection
- **LBPH (Local Binary Patterns Histograms)**: Face recognition algorithm
- **Confidence Threshold**: 85% confidence for accurate identification

### System Capabilities
✅ **Admin Panel**
- Register students and teachers
- Capture student faces (100 images per student)
- Train the ML model
- Manage timetable
- Mark attendance via camera
- View and export attendance reports

✅ **Teacher Dashboard**
- View attendance statistics
- Check present/absent students
- View attendance logs

✅ **Student Dashboard**
- Check personal attendance records
- View attendance by subject
- Filter by date range (today, 7 days, 30 days)

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Backend** | Python 3.x, Flask 3.1.2 |
| **Database** | SQLite3 |
| **Deep Learning** | OpenCV 4.13.0, NumPy 2.4.2 |
| **Frontend** | HTML, Jinja2 Templates |
| **Data Export** | Pandas 3.0.0, OpenPyXL |

## 📊 Database Schema

```
User
├── id (PK)
├── username (UNIQUE)
├── password
└── role (admin/teacher/student)

Student
├── id (PK)
├── user_id (FK)
├── name
├── enrollment (UNIQUE)
└── course

Teacher
├── id (PK)
├── user_id (FK)
├── name
└── subject

Timetable
├── id (PK)
├── day
├── start_time
├── end_time
└── subject

Attendance
├── id (PK)
├── student_id (FK)
├── date
├── time
└── subject
```

## 🚀 Quick Start

### 1. Installation
```bash
pip install -r requirements.txt
```

### 2. Initialize Database
```bash
python database.py
```

### 3. Run Application
```bash
python run_app.py
```

Or use the batch file:
```bash
run_app.bat
```

### 4. Access Application
- **URL**: http://localhost:5000
- **Admin Login**: admin / admin
- **Teacher Login**: teacher / teacher
- **Student Login**: (enrollment_id) / 12345

## 📸 Face Recognition Workflow

### Step 1: Face Capture
1. Admin registers a new student
2. System captures 100 face images per student
3. Faces are stored in `dataset/{enrollment_id}/`

### Step 2: Model Training
1. Admin clicks "Train Model"
2. System processes all face images
3. LBPH algorithm creates `trainer/trainer.yml`
4. Model is ready for attendance marking

### Step 3: Attendance Marking
1. Camera stream starts
2. Haar Cascade detects faces in real-time
3. LBPH recognizer predicts student identity
4. If confidence > 85%: Attendance marked automatically
5. Duplicate marking prevented (10-minute interval)

## 🎓 Default Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | `admin` | `admin` |
| Teacher | `teacher` | `teacher` |
| Student | `enrollment_id` | `12345` |

## 📁 Project Structure

```
Face-Recognition-Attendance-System/
├── app.py                          # Flask application
├── database.py                     # Database initialization
├── model.py                        # Deep learning logic
├── requirements.txt                # Dependencies
├── run_app.py                      # Startup script
├── camera_config.txt               # Camera source config
├── instance/
│   └── database.db                 # SQLite database
├── dataset/                        # Student face images
│   └── {enrollment_id}/
│       ├── 1.jpg
│       ├── 2.jpg
│       └── ...
├── trainer/
│   └── trainer.yml                 # Trained ML model
├── static/                         # CSS, JS files
├── templates/                      # HTML templates
│   ├── index.html
│   ├── login.html
│   ├── admin_dashboard.html
│   ├── capture_faces.html
│   ├── mark_attendance.html
│   └── ...
└── README.md
```

## 🔧 Configuration

### Camera Source
Edit `camera_config.txt`:
- `0` - Default laptop webcam
- `1` - External USB camera
- `rtsp://...` - IP camera stream

### Model Hyperparameters
In `model.py`:
- **Confidence Threshold**: Line 165 (current: 85%)
- **Face Scale Factor**: `1.2` (detection sensitivity)
- **Min Neighbors**: `5` (detection stability)

## 📊 Reports & Analytics

### Attendance Export
- Export to Excel (.xlsx)
- Includes summaries by student and subject
- Date range filtering (today, 7 days, 30 days)

### Dashboard Statistics
- Total enrolled students
- Classes scheduled for today
- Present students count
- Recent attendance logs

## ⚙️ System Requirements

- Python 3.7+
- Webcam or IP camera
- 4GB+ RAM
- 500MB free disk space

## 🔐 Security Notes

⚠️ **Important**: This is a demonstration project.
- Change `SECRET_KEY` in `app.py` before production
- Use hashed passwords in production
- Implement proper authentication
- Secure camera streams with SSL/TLS

## 🐛 Troubleshooting

### Camera not opening
```bash
# Check camera config
cat camera_config.txt
```

### trainer.yml not found
```bash
# Train the model first
# Go to Admin Dashboard → Train Model
```

### Port already in use
```bash
# Change port in run_app.py
app.run(port=5001)
```

## 📝 License
Open source - feel free to modify and distribute

## 👨‍💻 Author
Shubham Kumar (ShubhamTeotia06)

## 🤝 Contributing
Pull requests welcome! Please submit issues and improvements.

---

**Made with ❤️ using Python, OpenCV, and Flask**
