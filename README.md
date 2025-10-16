# airbnb-clone-project

# 🏡 Airbnb Clone Project

## 📖 Project Overview

The **Airbnb Clone Project** is a full-stack web application inspired by Airbnb. It allows users to list, discover, and book properties worldwide.  
The main goal of the project is to **replicate the core functionalities** of Airbnb—user registration, property management, bookings, payments, and reviews—using modern web technologies.

### 🎯 Project Goals

- Build a scalable and modular full-stack web application.
- Design a relational database to manage users, properties, and bookings.
- Implement secure RESTful or GraphQL APIs.
- Develop CI/CD pipelines for efficient collaboration and deployment.

### 🧰 Tech Stack

- **Backend:** Django / Django REST Framework
- **Database:** PostgreSQL
- **Frontend:** React (or HTML/CSS templates for backend rendering)
- **API Layer:** GraphQL (optional integration with REST API)
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Hosting:** AWS / Render / Vercel

---

## 👥 Team Roles

| Role                             | Description                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| **Project Manager**              | Oversees project planning, timelines, and task allocation. Ensures deliverables are met. |
| **Backend Developer**            | Builds server-side logic, APIs, authentication, and database models using Django.        |
| **Frontend Developer**           | Creates the user interface and integrates frontend with backend APIs.                    |
| **Database Administrator (DBA)** | Designs, manages, and optimizes the PostgreSQL database schema.                          |
| **UI/UX Designer**               | Ensures the platform is user-friendly, intuitive, and visually appealing.                |
| **DevOps Engineer**              | Sets up CI/CD pipelines, containerization, and manages deployment environments.          |
| **QA Engineer**                  | Tests features, identifies bugs, and ensures product quality before release.             |

---

## 🧱 Technology Stack

| Technology                      | Purpose in Project                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------- |
| **Django**                      | A Python web framework used to build backend APIs and manage server logic.            |
| **Django REST Framework (DRF)** | Extends Django to create RESTful APIs for client-server communication.                |
| **PostgreSQL**                  | A robust relational database for storing user, property, and booking data.            |
| **GraphQL**                     | Enables flexible and efficient API querying, reducing unnecessary data transfer.      |
| **React.js**                    | Builds dynamic and interactive user interfaces for the platform.                      |
| **Docker**                      | Containerizes the application for consistent development and deployment environments. |
| **GitHub Actions**              | Automates testing, building, and deployment processes (CI/CD).                        |
| **AWS (or Render/Vercel)**      | Provides scalable hosting for the backend and frontend.                               |

---

## 🗃️ Database Design

### **Entities and Key Fields**

1. **User**

   - id (Primary Key)
   - name
   - email
   - password (hashed)
   - role (host or guest)

2. **Property**

   - id (Primary Key)
   - title
   - description
   - price_per_night
   - location
   - owner_id (Foreign Key → User)

3. **Booking**

   - id (Primary Key)
   - property_id (Foreign Key → Property)
   - user_id (Foreign Key → User)
   - start_date
   - end_date
   - total_amount

4. **Review**

   - id (Primary Key)
   - property_id (Foreign Key → Property)
   - user_id (Foreign Key → User)
   - rating
   - comment

5. **Payment**
   - id (Primary Key)
   - booking_id (Foreign Key → Booking)
   - payment_method
   - amount
   - status (e.g., successful, pending)

### **Relationships**

- A **User** can own multiple **Properties**.
- A **Property** can have many **Bookings**.
- A **Booking** is linked to one **Property** and one **User**.
- A **Property** can have multiple **Reviews**.
- Each **Booking** can have one **Payment** record.

---

## 🧩 Feature Breakdown

| Feature                 | Description                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **User Management**     | Enables user registration, login, and profile updates with authentication and authorization. |
| **Property Management** | Allows hosts to list, edit, and delete properties with images and descriptions.              |
| **Booking System**      | Guests can view property availability, make reservations, and manage bookings.               |
| **Review System**       | Users can leave ratings and feedback for properties after stays.                             |
| **Payment Integration** | Handles secure payments for bookings (via Stripe, PayPal, etc.).                             |
| **Search & Filter**     | Allows users to find properties by location, price range, and amenities.                     |
| **Admin Dashboard**     | Admins can manage users, properties, and review reports.                                     |

---

## 🔐 API Security

### **Key Security Measures**

- **Authentication:** Using JWT (JSON Web Tokens) to verify user identity.
- **Authorization:** Restricting access to sensitive routes (e.g., only hosts can add properties).
- **Input Validation:** Preventing SQL injection and malicious input.
- **Rate Limiting:** Protecting the API from brute-force attacks.
- **Data Encryption:** Ensuring sensitive data (like passwords and payments) are encrypted.

### **Importance**

- Protects **user data** and personal information.
- Secures **payment transactions** from fraud.
- Maintains **system integrity** by preventing unauthorized access.
- Builds **trust** with users by ensuring privacy and safety.

---

## ⚙️ CI/CD Pipeline

### **Overview**

Continuous Integration (CI) and Continuous Deployment (CD) automate testing, building, and deploying code to production.  
They ensure smooth collaboration, faster releases, and reliable builds.

### **Pipeline Tools**

- **GitHub Actions:** Automates testing and deployment workflows.
- **Docker:** Ensures consistent environments across development and production.
- **AWS / Render / Vercel:** Deployment environments for backend and frontend.
- **Pytest / Jest:** For backend and frontend automated testing.

### **Benefits**

- Reduces human error in deployments.
- Speeds up feature delivery.
- Ensures the app is always stable and production-ready.

---

✅ **Repository Link:** [airbnb-clone-project](https://github.com/charlestrawberry/airbnb-clone-project)
