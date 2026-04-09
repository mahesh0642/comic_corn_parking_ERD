# 🚗 Comic-Con Parking System ER Diagram

## 📌 Overview

This project represents the **Entity-Relationship (ER) Diagram** for a multi-zone parking system designed for a large-scale event like Comic-Con.

The system is designed to efficiently manage vehicle entry, parking allocation, sessions, ticketing, and payments.

---

## 🎯 Features

* Track vehicles entering and exiting the parking facility
* Support multiple vehicle types (Car, Bike, SUV, EV)
* Multi-zone parking structure (levels, sections)
* Parking spot allocation based on category
* Handle multiple visits by the same vehicle
* Track parking sessions with entry and exit timestamps
* Generate parking tickets for each session
* Record payments with status and method

---

## 🧠 Key Design Concepts

* **Parking Session as Core Entity**
  Each visit is stored as a separate session with entry and exit time.

* **Reusability of Parking Spots**
  A single parking spot can be used across multiple sessions over time.

* **Vehicle Flexibility**
  One vehicle can have multiple parking sessions across different days.

* **Categorization**

  * Vehicle Categories (Car, Bike, EV, etc.)
  * Spot Categories (VIP, Staff, EV Charging)

* **Separation of Concerns**

  * Ticket system separated from sessions
  * Payment system handled independently

---

## 🗂️ Entities Included

* Vehicle
* Vehicle Category
* Parking Zone
* Parking Spot
* Spot Category
* Parking Session
* Parking Ticket
* Payment

---

## 🔗 Relationships

* One Vehicle → Many Parking Sessions
* One Parking Spot → Many Parking Sessions
* One Zone → Many Parking Spots
* One Session → One Ticket
* One Session → One Payment

---

## 🛠️ Tools Used

* Cursor (for ER diagram through code)

---

## 📷 Diagram

> Add your ER diagram image or screenshot here

---

## 🚀 Future Improvements

* Add dynamic pricing based on duration
* Real-time parking availability tracking
* EV charging slot management logic
* User authentication for staff and VIP access

---

## 💬 Author

Mahesh Dhondge
