# 🏥 Clinic & Hospital Management System
**Project Status:** 🔴 Not Started  
**Priority:** ⭐⭐⭐⭐⭐ Very High  
**Target Market:** Private clinics, small hospitals, dispensaries in Pakistan  
**Tech Stack (Planned):** Python (Flask/FastAPI) + SQLite + HTML/CSS/JS + WhatsApp Bot

---

## 📋 Project Overview

Pakistan mein thousands of private clinics hain jo abhi bhi manual registers use kar rahe hain.
Ek affordable, easy-to-use clinic management software jo offline bhi kaam kare aur 
WhatsApp automation support kare — yeh ek huge underserved market hai.

---

## ✅ Features To Develop (Kya Banana Hai)

### 1. 🔐 Login & User Management
- [ ] Admin login (Doctor/Owner)
- [ ] Receptionist login (limited access)
- [ ] Multi-user role system (Admin, Doctor, Receptionist, Pharmacist)
- [ ] Password change & security settings

### 2. 👤 Patient Registration (OPD)
- [ ] New patient registration form (Name, Age, Gender, Phone, Address, CNIC)
- [ ] Unique Patient ID / MR Number generation
- [ ] Patient photo upload (optional)
- [ ] Visit history tracking per patient
- [ ] Search patient by name, phone, MR number

### 3. 📅 Appointment & Queue Management
- [ ] Daily appointment booking (date + time slots)
- [ ] Walk-in queue management (token system)
- [ ] Doctor-wise appointment scheduling
- [ ] Appointment status (Waiting / In Progress / Done / Cancelled)
- [ ] Daily appointment list view

### 4. 🩺 Doctor Consultation / EMR (Electronic Medical Record)
- [ ] Chief complaint entry
- [ ] Diagnosis recording (ICD codes optional)
- [ ] Prescription writing (medicine name, dose, frequency, days)
- [ ] Lab test orders (refer to lab)
- [ ] Follow-up date scheduling
- [ ] Previous visit history visible to doctor

### 5. 💊 Prescription & Slip Printing
- [ ] Printable prescription with clinic header/logo
- [ ] 80mm thermal printer support
- [ ] A4/A5 prescription printing
- [ ] Prescription PDF save/share via WhatsApp

### 6. 💳 Billing & Payments
- [ ] Consultation fee collection
- [ ] Procedure / service charges
- [ ] Lab test billing
- [ ] Medicine sale billing (if in-house pharmacy)
- [ ] Payment modes: Cash, Bank Transfer, Easypaisa/JazzCash
- [ ] Receipt generation & printing
- [ ] Daily/monthly income report

### 7. 🧪 Lab Tests Management
- [ ] Lab test catalog (CBC, Urine, Sugar, etc.)
- [ ] Lab test orders linked to patient
- [ ] Result entry & printing
- [ ] Send lab reports via WhatsApp to patient

### 8. 💊 In-House Pharmacy / Dispensary
- [ ] Medicine stock management
- [ ] Medicine sale against prescription
- [ ] Low stock alerts
- [ ] Expiry date tracking
- [ ] Medicine purchase/restocking log

### 9. 📊 Reports & Analytics
- [ ] Daily OPD report (patients seen, revenue)
- [ ] Monthly income/expense report
- [ ] Most common diagnoses report
- [ ] Doctor-wise patient count
- [ ] Outstanding payments report

### 10. 📱 WhatsApp Automation
- [ ] Appointment confirmation message to patient
- [ ] Appointment reminder (1 day before)
- [ ] Prescription send via WhatsApp
- [ ] Lab report sharing via WhatsApp
- [ ] Follow-up reminder to patient
- [ ] Birthday wishes (optional)

### 11. ⚙️ Settings & Configuration
- [ ] Clinic name, logo, doctor name, address, phone
- [ ] Consultation fee default setting
- [ ] Working hours & days off
- [ ] WhatsApp QR link
- [ ] Backup & restore database

### 12. 🔒 Licensing System
- [ ] 15-day trial period
- [ ] License key activation
- [ ] PyArmor code protection
- [ ] Remote license validation (optional)

---

## 🛠️ Tech Stack Details

| Layer | Technology |
|-------|-----------|
| Backend | Python + Flask |
| Database | SQLite (offline) |
| Frontend | HTML + CSS + JS (Electron wrapper) |
| Printing | 80mm Thermal + A4/A5 PDF |
| WhatsApp | Baileys / WWebJS Node.js Bot |
| Packaging | PyInstaller (.exe) |

---

## 📁 Planned Folder Structure

```
Clinic-Hospital-Management/
├── app.py                  # Main Flask backend
├── database.py             # All DB models & queries
├── db_config.json          # DB path config
├── frontend/
│   ├── index.html          # Main dashboard
│   ├── patients.html       # Patient management
│   ├── appointments.html   # Appointment system
│   ├── consultation.html   # Doctor EMR screen
│   ├── billing.html        # Billing & payments
│   ├── pharmacy.html       # In-house pharmacy
│   ├── reports.html        # Reports & analytics
│   └── settings.html       # Settings page
├── whatsapp/
│   └── wa-server.js        # WhatsApp bot
├── generate_license_key.py
├── 1. Start_App.bat
├── 1. End_App.bat
└── PROJECT_PLAN.md
```

---

## 💰 Monetization Plan

| Plan | Price | Features |
|------|-------|----------|
| Trial | Free (15 days) | All features |
| Single Clinic | Rs. 8,000 - 15,000 | Full license |
| Annual Support | Rs. 3,000/year | Updates + support |
| Multi-Branch | Rs. 25,000+ | Network version |

---

## 🎯 Development Phases

| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 1 | Login + Patient Registration + OPD | 🔴 Not Started |
| Phase 2 | Appointments + Queue + Consultation/EMR | 🔴 Not Started |
| Phase 3 | Billing + Receipts + Printing | 🔴 Not Started |
| Phase 4 | Lab + Pharmacy module | 🔴 Not Started |
| Phase 5 | WhatsApp automation | 🔴 Not Started |
| Phase 6 | Reports + Licensing + Packaging | 🔴 Not Started |

---

## 📝 Notes & Ideas

- School-App ka same architecture reuse kar sakte hain (Flask + SQLite + WhatsApp)
- PharmaPOS ki pharmacy module yahan integrate ho sakti hai
- Ek alag "Dental Clinic" version bhi ban sakta hai baad mein
- Target: Doctor per clinic ko Rs. 10,000-15,000 mein sell karo

---

## 🔐 Final Phase: Security & Licensing System (Launch Se Pehle Lazim)

> **Is phase ko complete kiye baghair software sell nahi karna!**
> **Note:** School-App jaisi exact same security implement karo — same architecture hai.

### Steps (School-App Jaisi):

#### Step 1 — PC ID Generation (Python)
- [ ] `license_manager.py` — Windows `MachineGuid` → SHA256
- [ ] Fallback: MAC + hostname → SHA256

#### Step 2 — Trial (Server-Side, 15 days)
- [ ] Server pe register pehli baar, file nahi
- [ ] "Trial — X days remaining" dikhao

#### Step 3 — License Activation
- [ ] `XXXX-XXXX-XXXX-XXXX` key
- [ ] Server API `POST /activate` → `{key, pc_id}` → encrypted local save

#### Step 4 — Startup Validation
- [ ] PC ID check + expiry + har 3 din online verify
- [ ] 7-din offline grace

#### Step 5 — Deactivation + 3-Day Lock
#### Step 6 — Code Protection (PyArmor + mypyc + PyInstaller)
#### Step 7 — Admin License Panel

### Phase Table:
| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 7 | PC ID + Trial (server) | 🔴 Not Started |
| Phase 7 | License activation API | 🔴 Not Started |
| Phase 7 | Startup validation | 🔴 Not Started |
| Phase 7 | Deactivation + lock | 🔴 Not Started |
| Phase 7 | Admin license panel | 🔴 Not Started |
| Phase 7 | PyArmor + PyInstaller build | 🔴 Not Started |
