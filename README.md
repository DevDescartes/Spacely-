# Spacely – Space Rental Management System

Spacely is a responsive web system designed to manage the rental of spaces such as meeting rooms, auditoriums, coworking areas, and technology labs.  
The project was developed as part of a programming challenge focused on backend logic, usability, and innovation.

## 🔗 Live Demo
https://spacely-room-buddy.lovable.app

---

## 🎯 Project Objective

The goal of Spacely is to provide an intuitive and efficient platform where users can:
- View available spaces
- Check schedules and availability
- Make reservations without time conflicts
- Manage space information and pricing

The system simulates real innovation environments such as hubs, coworking spaces, and tech centers.

---

## 🧠 Main Features

### ✅ Core Features
- Space registration (name, type, capacity, price per hour)
- Reservation system with conflict detection
- Schedule visualization by date and time
- Responsive and user-friendly interface

### ✨ Additional Features
- Automatic conflict checking at database level
- Integration with Supabase (PostgreSQL)
- Clean and modern UI generated with Lovable
- Ready for multilingual support (English / Portuguese)

---

## 🛠️ Technologies Used

- **Frontend:** Lovable (Web App Builder)
- **Backend & Database:** Supabase (PostgreSQL)
- **Language:** Python (logic and backend concept)
- **Hosting:** Lovable Cloud
- **Database Functions:** SQL (conflict validation)

---

## 🗄️ Database Structure

### Spaces Table
| Field | Type | Description |
|------|------|------------|
| id | int8 | Auto-generated ID |
| name | text | Space name |
| type | text | Room, Auditorium, Lab |
| capacity | int4 | Maximum capacity |
| price_per_hour | int4 | Rental price per hour |
| description | text | Space details |

### Reservations Table
| Field | Type | Description |
|------|------|------------|
| id | int8 | Auto-generated ID |
| space_id | int8 | Related space |
| customer_name | text | Customer name |
| date | date | Reservation date |
| start_time | time | Start time |
| end_time | time | End time |

---

## ⚙️ Business Rules

- Reservations cannot overlap for the same space
- Time conflict validation is handled directly in the database
- Each reservation is linked to a registered space

---

## 📄 Documentation

This repository contains:
- System description
- Database structure
- Live system link
- Usage explanation

No local installation is required. The system runs entirely online.

---

## 👨‍💻 Author

Developed by **Gabriel de Souza Santana**  
Programming Challenge – 2025
