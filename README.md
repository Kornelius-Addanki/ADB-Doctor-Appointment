# Doctor Appointment System

## Project Overview

Doctor Appointment System is a web-based healthcare management platform developed using Python Flask and MongoDB. The system enables patients to search hospitals, book doctor appointments, make payments, receive prescriptions, and access diagnostic reports online. Hospitals can manage doctors, while doctors can manage appointment schedules and patient consultations.

## Features

### Admin Module

* Secure Admin Login
* Manage Hospitals
* View All Appointments
* Monitor System Activities

### Hospital Module

* Hospital Registration and Login
* Doctor Verification and Approval
* Manage Doctor Accounts
* View Doctor Details

### Doctor Module

* Doctor Registration and Login
* Set Consultation Fees
* Manage Available Time Slots
* Approve or Reject Appointments
* Generate Prescriptions
* Upload Diagnostic Reports

### Patient Module

* Patient Registration and Login
* Browse Hospitals and Doctors
* Book Doctor Appointments
* Online Payment Facility
* View Appointment Status
* Download Prescriptions
* View Diagnostic Reports

### Appointment Management

* Dynamic Doctor Slot Creation
* 15-Minute Appointment Scheduling
* Appointment Approval Workflow
* Appointment Cancellation
* Appointment Tracking

### Payment Module

* Card-Based Payments
* Insurance-Based Payments
* Payment History Tracking

### Additional Features

* Email-Based Password Recovery
* OTP Verification
* Secure Session Management
* Prescription Management
* Diagnostic Report Management

## Technologies Used

### Frontend

* HTML5
* CSS3
* Bootstrap
* JavaScript

### Backend

* Python
* Flask Framework

### Database

* MongoDB

### Additional Libraries

* PyMongo
* Flask Sessions
* BSON ObjectId
* SMTP Email Integration

## Database Collections

* admin
* hospitals
* doctor
* patient
* slots
* appointment
* payment
* prescription
* diagnostics_report

## Project Workflow

1. Hospital registers in the system.
2. Doctors register under hospitals.
3. Hospital verifies doctors.
4. Doctors create available appointment slots.
5. Patients register and log in.
6. Patients book appointments.
7. Patients complete payment.
8. Doctors approve appointments.
9. Doctors provide prescriptions and diagnostic reports.
10. Patients view treatment records online.

## Installation

### Clone Repository

git clone https://github.com/Kornelius-Addanki/ADB-Doctor-Appointment.git

### Navigate to Project

cd ADB-Doctor-Appointment

### Install Dependencies

pip install flask pymongo

### Start MongoDB

mongod

### Run Application

python main.py

### Open Browser

http://127.0.0.1:5000

## Future Enhancements

* Video Consultation
* AI-Based Disease Prediction
* Online Pharmacy Integration
* SMS Notifications
* Doctor Ratings and Reviews
* Medical History Tracking

## Author

Cornelius Addanki

## License

This project is developed for educational and academic purposes.
