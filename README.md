# 🛕 Temple Slot Booking System
> A modern, web-based digital ticketing and reservation platform built to streamline *Darshan* visits, manage daily crowd capacities, and eliminate physical queue bottlenecks.
---
## 🚀 Overview
The **Temple Slot Booking System** allows devotees to reserve preferred time slots for temple visits online, reducing wait times and improving safety during high-footfall festival days. Administrators gain full visibility over visitor demographics, daily capacity limits, and hourly slot distribution.
---
## ✨ Key Features
### 👤 Devotee Portal
- **🔐 Secure Authentication:** User registration, login, and profile management.
- **📅 Interactive Slot Calendar:** Real-time visibility of available, limited, and sold-out time windows.
- **🎫 Digital E-Pass Generation:** Automatic generation of a digital pass with a unique Booking ID and visitor breakdown.
- **⚡ Instant Confirmation:** Downloadable or printable booking receipt.
### 🛡️ Admin Portal
- **📊 Real-time Dashboard:** Live analytics on total daily bookings, capacity utilization, and hourly traffic.
- **⚙️ Slot Configuration:** Dynamically adjust slot limits, open special event dates, or block off maintenance hours.
- **🔍 Pass Verification:** Quickly search or verify devotee bookings at entrance gates.
---
## 🛠️ Tech Stack

| Component | Technology Used |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Flexbox/Grid), JavaScript (ES6+) |
| **Backend** | Node.js with Express.js *(or Python Flask/FastAPI)* |
| **Database** | SQLite / PostgreSQL / MySQL |
| **Styling** | Custom Responsive CSS & FontAwesome Icons |

---
## 🗄️ Database Schema
### Core Tables Summary

| Table | Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`users`** | `user_id` | INT | Primary Key | Unique user identifier |
| | `name` | VARCHAR(100) | NOT NULL | Devotee's full name |
| | `email` | VARCHAR(100) | Unique | Login email address |
| **`slots`** | `slot_id` | INT | Primary Key | Unique time window ID |
| | `slot_date` | DATE | NOT NULL | Date of Darshan |
| | `time_window` | VARCHAR(50) | NOT NULL | e.g., "09:00 AM - 10:00 AM" |
| | `max_capacity`| INT | Default: 100 | Maximum allowed visitors |
| **`bookings`**| `booking_id` | INT | Primary Key | Unique pass reference |
| | `user_id` | INT | Foreign Key | Links to `users.user_id` |
| | `slot_id` | INT | Foreign Key | Links to `slots.slot_id` |
| | `devotee_count`| INT | NOT NULL | Number of accompanying guests |

---

## 💻 Getting Started

### Prerequisites
Make sure you have the following installed locally:
- [Node.js](https://nodejs.org/) (v16.x or higher)
- [Git](https://git-scm.com/)

### Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/abhiraksha12/temple-slot-booking.git](https://github.com/abhiraksha12/temple-slot-booking.git)
   cd temple-slot-booking
