<div align="center">
  <h1>🛡️ Role-Based Access Control (RBAC) API</h1>
  <p><i>A robust, scalable, and secure API built with Node.js to handle complex authentication and authorization flows.</i></p>
  <p>
    <strong>🔗 Code Repository: </strong>
    <a href="https://github.com/naveenbiswas-dev/role-based-dashboard">naveenbiswas-dev/role-based-dashboard</a>
  </p>
</div>

---

## 🎯 Project Intent
In modern applications, managing user access efficiently and securely is critical. This project was built to provide a scalable Role-Based Access Control (RBAC) backend foundation. It solves the challenge of handling hierarchical permissions and dynamic role assignments while ensuring enterprise-grade secure authentication practices.

**Unique Challenge Solved:** Implemented a fully functional JSON Web Token (JWT) based authentication and fully dynamic role & permission management engine from scratch using Express and SQLite. This eliminates the need for expensive third-party identity providers for small-to-medium scaled apps.

## 💻 Tech Stack
- **Backend:** Node.js, Express.js
- **Database:** SQLite with Sequelize ORM
- **Security:** JSON Web Tokens (JWT), bcrypt for password hashing
- **Testing:** Jest, Supertest
- **Tools:** npm, Git, Postman

## ✨ Key Features
- **🔒 Secure Authentication:** Complete user registration and login workflows with token-based access and password hashing.
- **👥 Role Management:** Hierarchical role architecture, custom role creation, and permission configuration.
- **🛡️ Authorization Engine:** Comprehensive endpoint protection, restricting access based on user roles and permissions dynamically.
- **✅ Test-Driven:** Extensive test suites built across auth flows, user operations, and edge cases to ensure long-term reliability.
- **🗂️ Data Integrity:** Relational data mapping using Sequelize ORM to prevent orphaned rows and enforce constraints.

## 📸 Screenshots
<div align="center">
  <img src="https://github.com/user-attachments/assets/f3e509ce-6cc8-4d12-b3e6-3b8fcb321e5f" width="400" alt="Screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/63fa55ee-8e97-423e-9184-56ff3a5feb45" width="400" alt="Screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/704a4705-b270-4866-b1bb-086428999876" width="400" alt="Screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/4b83dd14-14de-43c1-904e-9a30afc15aa0" width="400" alt="Screenshot 4"/>
</div>

<br />

## 📂 Folder Structure
```text
Backend/
├── config/           # Database and environment configurations
├── controllers/      # Core business logic (Auth, Roles, Users)
├── middleware/       # Express HTTP middleware (e.g., JWT Authentication)
├── models/           # Sequelize ORM schema definitions (User, Role)
├── routes/           # API endpoint routing definitions
├── tests/            # Jest & Supertest automated test suites
└── app.js            # Main application bootstrap
```

## 🚀 Installation & Setup

Follow these steps to get the project up and running locally.

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/naveenbiswas-dev/role-based-dashboard.git
   cd role-based-dashboard/Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables**
   Create a `.env` file in the root of the `Backend` directory and define the following variables:
   ```env
   PORT=5000
   JWT_SECRET=your_super_secret_jwt_key
   ```

4. **Run the Application**
   ```bash
   # Development Mode
   npm start
   
   # Run Test Suites
   npm test
   ```

## 👨‍💻 Author

**Naveen Biswash**
- 📧 Email: [naveen.biswas.dev@gmail.com](mailto:naveen.biswas.dev@gmail.com)
- 🐙 GitHub: [naveenbiswas-dev](https://github.com/naveenbiswas-dev)
- 💼 LinkedIn: [Your Profile Placeholder](https://linkedin.com/in/)
