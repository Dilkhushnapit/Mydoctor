# Mydoctor
# 🩺 MyDoctor – Online Doctor Appointment System

MyDoctor is a **full-stack web application** that allows patients to book appointments with doctors, and doctors to manage their profiles, appointments, and availability.  
Built with **React.js**, **Tailwind CSS**, **Node.js**, **Express**, and **MongoDB**.

---
## 📂 Project Structure


├── backend/ # Express API server<br>
├── frontend(frontend for Client)/ # React frontend<br>
├── Admin(Frontend for Admin and Doctors)/ # React frontend<br>
├── README.md # Project documentation


## 🏗️ System Design & Architecture

MY Doctor follows a **three-layer architecture** that separates the presentation layer, application logic, and data persistence.

### Architecture Components

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React.js, Tailwind CSS | User interface and dashboards |
| Routing | React Router | Navigation and protected routes |
| State Management | React Context API | Authentication and global state |
| API Communication | Axios | HTTP requests to backend |
| Backend | Node.js, Express.js | REST API and business logic |
| Authentication | JWT, bcrypt | Secure authentication and password hashing |
| Database | MongoDB Atlas, Mongoose | Persistent application data |
| Image Storage | Cloudinary | Image and media management |
| Payment | Razorpay | Online payment processing |
| Email | Nodemailer | Email notifications |

### Core Modules

- **Authentication:** User registration, login, password hashing, and JWT-based authentication.
- **Doctor Management:** Doctor profiles, specialties, and doctor discovery.
- **Appointment Management:** Appointment booking and management.
- **Payment Integration:** Online payment processing through Razorpay.
- **Media Management:** Cloudinary integration for image storage.
- **Email Notifications:** Nodemailer integration for sending emails.

### Request Flow

1. Users interact with the React frontend.
2. Axios sends HTTP requests to the Express.js REST API.
3. JWT middleware verifies authentication for protected routes.
4. Controllers process incoming requests and execute business logic.
5. Mongoose communicates with MongoDB Atlas to retrieve or update data.
6. External services such as Razorpay, Cloudinary, and Nodemailer handle their respective operations.
7. The backend returns JSON responses to the frontend.

### Deployment

- Frontend: Render
- Backend: Render
- Database: MongoDB Atlas
- Media Storage: Cloudinary

The architecture provides modularity, separation of concerns, maintainability, and scalability.




[![Architecture diagram of dilkhushnapit/mydoctor](https://gitdiagram.com/dilkhushnapit/mydoctor/diagram.png)](https://gitdiagram.com/dilkhushnapit/mydoctor?utm_source=readme&utm_medium=picture)
