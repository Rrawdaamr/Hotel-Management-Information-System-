# Hotel Management Information System 🏨

## Description
This project is a **Hotel Management Information System (HMIS)** designed to manage hotel operations efficiently.  
It automates tasks like **room management, customer handling, bookings, and services**, providing a structured way for hotel staff to operate.  

This project is based on **Object-Oriented Programming (OOP)** concepts and includes a conceptual design of classes and system flow.  
Even if the original code is unavailable, the README provides enough detail to demonstrate the project idea.

---

## Features ✨
- **Room Management**: Track room availability, types, and pricing.  
- **Customer Management**: Maintain profiles, booking history, and personal details.  
- **Booking Management**: Add, update, or cancel bookings.  
- **Service Management**: Manage hotel services like room service, spa, or restaurant.  
- **Reporting & Analytics** (conceptual): Occupancy reports, revenue summaries, and service usage statistics.  
- **GUI / Console Interface**: Optional interface for staff interaction.

---

## Conceptual Classes 📦
Below is an example of how the system can be structured using classes:

1. **Room**
   - Attributes: `room_number`, `room_type`, `price`, `is_available`
   - Methods: `book_room()`, `release_room()`, `update_price()`

2. **Customer**
   - Attributes: `customer_id`, `name`, `contact`, `booking_history`
   - Methods: `add_booking()`, `cancel_booking()`, `update_info()`

3. **Booking**
   - Attributes: `booking_id`, `customer`, `room`, `check_in`, `check_out`, `status`
   - Methods: `confirm_booking()`, `cancel_booking()`, `calculate_total()`

4. **Service**
   - Attributes: `service_id`, `service_name`, `price`, `availability`
   - Methods: `add_service()`, `update_service()`, `use_service()`

5. **HotelManagementSystem**
   - Attributes: `rooms`, `customers`, `bookings`, `services`
   - Methods: `add_customer()`, `add_booking()`, `check_availability()`, `generate_report()`

---

## System Flow 📊
1. Staff logs in to the system.  
2. Add or update **rooms** and **services**.  
3. Add **customers** or update existing profiles.  
4. Create **bookings** by checking room availability.  
5. Record **services used** by customers.  
6. Generate **reports** for management analysis.

---

## Tools & Technologies 🛠️
- Programming: Python / Java / C++ (depending on implementation)  
- OOP Principles: Classes, Inheritance, Encapsulation, Polymorphism  
- Optional GUI: Tkinter (Python) or Java Swing  
- Data storage: CSV, JSON, or Database (SQLite/MySQL)


## Author 👩‍💻
**Rawdaa Amr** – Assiut National University, Faculty of Artificial Intelligence
