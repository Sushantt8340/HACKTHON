<div align="center">🌾 AnnaDarpan

Smart Public Distribution System

Making India's Public Distribution System Smarter, Faster & More Transparent.

""Live Demo" (https://img.shields.io/badge/Live-Demo-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)" (https://anna-darpan.onrender.com)
""GitHub" (https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)" (https://github.com/Sushantt8340/HACKTHON)
"Node.js" (https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
"Express" (https://img.shields.io/badge/Express.js-Backend-black?style=for-the-badge&logo=express)
"MongoDB" (https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
"JavaScript" (https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>---

📌 Overview

AnnaDarpan is a technology-driven Smart Public Distribution System (PDS) designed to improve the traditional ration distribution process.

The platform aims to reduce long queues, simplify ration collection, improve stock visibility, and promote transparency by connecting citizens, ration vendors, and government administrators through a centralized digital system.

It provides digital slot booking, QR-based tokens, vendor inventory management, role-based dashboards, and prediction-related services through backend APIs.

🚀 Live Application

Resource| Link
🌐 Live Demo| https://anna-darpan.onrender.com
💻 Source Code| https://github.com/Sushantt8340/HACKTHON

✨ Key Features

👤 Citizen Portal

- Citizen authentication and access to ration services.
- Digital ration collection slot booking.
- QR-based token generation and token tracking.
- Access to relevant distribution information.

🏪 Vendor Dashboard

- Vendor authentication and dashboard.
- View and manage token queues.
- Update ration stock and inventory.
- Update token distribution status.
- Submit vendor feedback.

🏛️ Government Dashboard

- Administrative dashboard and monitoring.
- Vendor reports and feedback analytics.
- Heatmap data and distribution insights.
- Centralized visibility into distribution activities.

⚡ Smart System Capabilities

- Role-based access for different user categories.
- JWT-based authentication.
- Password hashing with bcryptjs.
- Real-time communication using Socket.IO.
- Input validation and protected backend operations.
- Dedicated prediction and recommendation API endpoints.

🧠 How It Works

flowchart TD
    A["Citizen"] --> B["Authentication"]
    B --> C["Browse Ration Services"]
    C --> D["Book Collection Slot"]
    D --> E["Generate Digital Token"]
    E --> F["Vendor Verification"]
    F --> G["Ration Distribution"]
    G --> H["Update Token Status"]
    H --> I["Government Monitoring"]

    J["Vendor"] --> K["Manage Inventory"]
    K --> F
    L["Government Admin"] --> I

🏗️ System Architecture

AnnaDarpan follows a client-server architecture.

flowchart TB
    A["Frontend - HTML, CSS, JavaScript"]
    B["Express.js REST API"]
    C["Authentication & Middleware"]
    D["Controllers & Services"]
    E["MongoDB / Mongoose Models"]
    F["Socket.IO Real-Time Events"]
    G["Prediction & Recommendation APIs"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G

🛠️ Tech Stack

Category| Technologies
Frontend| HTML5, CSS3, JavaScript
Backend| Node.js, Express.js
Database / ODM| MongoDB, Mongoose
Authentication| JWT, bcryptjs
Real-Time Communication| Socket.IO
Validation| Express Validator
Email Service| Nodemailer
Development Tools| Git, GitHub, VS Code

📂 Project Structure

HACKTHON/
│
├── client/
│   ├── css/
│   ├── js/
│   └── index.html
│
├── server/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   │
│   ├── .env.example
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── styles.css
├── vendor.css
└── README.md

⚙️ Installation & Setup

Prerequisites

- Node.js 18 or above
- npm
- Git

1. Clone the Repository

git clone https://github.com/Sushantt8340/HACKTHON.git

cd HACKTHON

2. Install Backend Dependencies

cd server
npm install

3. Configure Environment Variables

Create a ".env" file inside the "server" directory.

You can use ".env.example" as a reference.

PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/annadarpan
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=7d
USE_REAL_OTP=false
OTP_EXPIRY_MINUTES=5
ALLOWED_ORIGINS=http://localhost:5500,http://127.0.0.1:5500

Important: Never commit your real secrets or private credentials to GitHub.

4. Start the Backend

Development mode:

npm run dev

Production mode:

npm start

The server starts on:

http://localhost:5000

Health check:

http://localhost:5000/health

Database Note: The current backend startup code initializes an in-memory MongoDB instance and seeds initial data. The "MONGO_URI" variable in the example configuration is not currently used by that startup flow.

5. Open the Frontend

Open "client/index.html" using VS Code Live Server or another local static server.

The frontend communicates with the backend API, so ensure the backend is running and the API configuration is correct.

🔐 Security & Backend

- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-specific backend routes.
- Request validation using Express Validator.
- Centralized error-handling middleware.
- CORS configuration.
- Socket.IO communication for connected clients.

🎯 Project Objectives

- Reduce waiting time at ration distribution centers.
- Make ration collection more convenient for citizens.
- Improve inventory visibility for vendors.
- Digitize token-based distribution workflows.
- Support transparent monitoring and administrative reporting.

🔮 Future Scope

- Integration with real-world SMS/OTP gateways.
- Advanced demand forecasting and inventory optimization.
- Multilingual user interface.
- Enhanced analytics and reporting.
- Improved fraud monitoring and verification mechanisms.

👥 Team & Contribution

AnnaDarpan was developed collaboratively as a project for the Bharat Tech Hackathon.

The project focuses on combining web technologies with practical solutions for public service delivery.

⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

---

<div align="center">🌾 AnnaDarpan

Technology for Transparent and Efficient Ration Distribution.

Made with ❤️ by the AnnaDarpan Development Team.

</div>
