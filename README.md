# Hospital Booking & Patient Management System (MySQL)

## 📌 Overview
This project implements a **relational database management system** for a medical hospital.  
It provides a structure for managing **patients, doctors, appointments, services, prescriptions, and payments**.  

The database is designed in **MySQL workbench** and demonstrates:
- Proper normalization (up to 3NF)
- Primary & Foreign key constraints
- One-to-One, One-to-Many, and Many-to-Many relationships
- Referential integrity

---

## 🏥 Main Features
- **Patients**: Register and track patient details.
- **Doctors**: Special staff with licenses and specialties.
- **Appointments**: Book, update, cancel, and track appointments with doctors.
- **Services**: Record consultations, treatments, and procedures.
- **Prescriptions & Medications**: Track prescriptions and prescribed medicines.
- **Invoices & Payments**: Manage billing and payment history.
- **Roles & Users**: Different access levels for staff (admin, doctor, nurse, receptionist, etc.).

---

## 🗂️ Database Schema (Entities)
- `patients` – Patient demographics and medical record numbers.
- `doctors` – Specialized staff table (linked to staff).
- `roles` – Role definitions (Admin, Doctor, Nurse, etc.).
- `users` – System login accounts (linked to roles).
- `specialties` – Medical specialties (e.g., Cardiology, Pediatrics).
- `doctor_specialties` – Many-to-Many link between doctors and specialties.
- `clinics` – Clinic branches/locations.
- `rooms` – Rooms within each clinic (consultation, surgery, lab, etc.).
- `services` – Medical services offered by the clinic.
- `appointments` – Patient bookings with doctors.
- `appointment_services` – Services linked to each appointment.
- `medications` – Available drugs/medications.
- `prescriptions` – Doctor-issued prescriptions.
- `prescription_items` – Medications included in prescriptions.
- `invoices` – Billing for patients.
- `payments` – Payments linked to invoices.
- `patient_insurance` – Insurance details (optional).

---

## 🔗 Relationships
- **One-to-Many**: Patients → Appointments, Doctors → Appointments
- **Many-to-Many**: Doctors ↔ Specialties, Appointments ↔ Services
- **One-to-One**: Patient ↔ Insurance
- **One-to-Many**: Invoices → Payments

---

## ⚙️ Setup Instructions
1. Clone this repository or download the `.sql` file.
2. Open **MySQL Workbench** or any MySQL client.
3. Run the schema file:

   ```sql
   SOURCE myhospital_db_schema.sql;
