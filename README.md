## 🎓 Tuition Management App

A mobile-first Tuition Management System built using Kotlin for modern educational institutes.
The system improves communication and academic management between Admin, Teachers, and Students using Firebase Realtime Database and Firebase Authentication.

## 📖 Project Overview

The Tuition Management App is a digital solution for tuition centers designed to streamline academic operations and improve efficiency.

It supports:
QR-based attendance tracking
Study material and assignment sharing
Student result management
Course and batch management
Real-time communication between users

## 🌟 Key Features
## 👤 Admin
Manage teachers and students
Create and manage courses/batches
Send announcements to users

## 👨‍🏫 Teacher
Mark student attendance using QR system
Upload study materials and assignments
Publish student results

## 🎓 Student
Scan QR code for attendance
Access study materials and assignments
View attendance history and results

## 🛠️ Tech Stack
Language: Kotlin
Database: Firebase Realtime Database
Authentication: Firebase Authentication (Email/Password)
QR Scanner: ZXing / Google ML Kit
Architecture: MVVM (Model-View-ViewModel)

## ⚙️ Installation & Setup
## 📌 Prerequisites
Android Studio (Latest Version)
Firebase Account
Minimum SDK: API 21+

## 📥 Setup Steps
git clone https://github.com/KawindyaLiyanage423/Tuition_Management_App_master.git
Open the project in Android Studio
Create a new project in Firebase Console
Register your Android app in Firebase
Download google-services.json
Place it inside:
    app/
Enable Firebase services:
Authentication (Email/Password)
Realtime Database
Sync Gradle and run the application

## 📂 Project Structure
app/src/main/java/com/example/tuitionapp/
│
├── ui/              → Activities & Fragments  
├── viewmodel/       → MVVM Logic  
├── model/           → Data Classes  
├── adapter/         → RecyclerView Adapters  
└── utils/           → Firebase & QR Helpers 

## 🧩 System Design
## 👤 Actors
Admin
Teacher
Student

## 🔗 Use Case Summary
Admin   → Manage Users, Courses, Announcements  
Teacher → Attendance, Materials, Results  
Student → QR Attendance, View Materials, View Results  

## 🔗 Use Case Relationships
## 👤 Admin
Manage Courses
<<include>> Add Course
<<include>> Update Course
<<include>> Delete Course
Send Announcements
<<extend>> Target Specific Group

## 👨‍🏫 Teacher
Mark Attendance
<<include>> Generate Attendance Session
<<include>> Store Attendance Data
Upload Materials
<<include>> Select File
<<include>> Upload to Firebase
Publish Results
<<include>> Enter Marks
<<include>> Save Results

## 🎓 Student
Scan QR Attendance
<<extend>> Mark Attendance
View Results
<<extend>> View Detailed Report

📌 Class Diagram
👤 User (Abstract Class)
User
-------------------------
+ userId: String
+ name: String
+ email: String
+ password: String
+ role: String
-------------------------
+ login()
+ logout()
+ updateProfile()
  
## 👨‍💼 Admin
Admin extends User
+ manageUsers()
+ manageCourses()
+ sendAnnouncement()
  
## 👨‍🏫 Teacher
Teacher extends User
+ markAttendance()
+ uploadMaterials()
+ publishResults()
  
## 🎓 Student
Student extends User
+ scanQR()
+ viewMaterials()
+ viewResults()
  
## 📚 Core Models
Course
+ courseId
+ courseName
+ description
+ teacherId
Attendance
+ attendanceId
+ courseId
+ studentId
+ date
+ status
Material
+ materialId
+ title
+ fileUrl
+ courseId
Result
+ resultId
+ studentId
+ courseId
+ marks
+ grade
  
## 📸 Application Flow
Teacher creates attendance session → Students scan QR → Attendance marked
Teacher uploads materials → Students access instantly
Teacher publishes results → Students view in real-time

## 🎯 Learning Outcomes
Android app development using Kotlin
Firebase integration (Authentication + Realtime Database)
MVVM architecture implementation
QR code scanning system
Real-time data handling

## 🚀 Future Improvements
Push notification system
Cloud file storage integration
Advanced admin analytics dashboard
Improved UI/UX design
Role-based advanced authentication

👨‍💻 My Contribution
This project was developed as a group project.

My Responsibilities:
Designed Use Case Diagram
Designed Class Diagram
Presented system to supervisor
Supported documentation and system analysis
