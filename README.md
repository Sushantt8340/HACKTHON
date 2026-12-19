🌾 AnnaDarpan – Smart AI-Integrated Public Distribution System

Making India's Public Distribution System Smarter, Faster, and More Transparent.

AnnaDarpan is a technology-driven Smart Public Distribution System (PDS) designed to modernize traditional ration distribution. It aims to eliminate long queues, improve inventory visibility, and ensure transparent ration delivery through digital slot booking, QR-based tokens, real-time inventory tracking, and role-based dashboards.

The platform connects citizens, ration vendors, and government administrators through a centralized system, enabling efficient distribution and better governance.

🚀 Live Demo

- Live Application: https://anna-darpan.onrender.com
- GitHub Repository: https://github.com/Sushantt8340/HACKTHON

✨ Key Features

- Citizen Portal: User authentication and digital access to ration distribution services.
- Smart Slot Booking: Enables citizens to book convenient ration collection slots.
- QR-Based Token System: Generates digital tokens to streamline ration collection and verification.
- Vendor Dashboard: Helps ration vendors manage distribution and verify citizen tokens.
- Real-Time Inventory Tracking: Provides visibility into ration stock and availability.
- Government Dashboard: Supports administrative monitoring and transparency across the distribution system.
- Role-Based Access Control: Separates permissions for citizens, vendors, and government administrators.
- Secure Authentication: Uses JWT-based authentication and protected backend routes.

🛠️ Technology Stack

Layer| Technologies
Frontend| HTML, CSS, JavaScript
Backend| Node.js, Express.js
Database| MongoDB, Mongoose
Authentication| JWT, bcryptjs
Real-Time Communication| Socket.IO
Validation| Express Validator
Email Services| Nodemailer
Development Tools| Git, GitHub, VS Code

🏗️ System Architecture

AnnaDarpan follows a client-server architecture.

1. Citizen: Registers or logs in, accesses ration services, and books a collection slot.
2. Authentication: JWT verifies user identity and protects authorized routes.
3. Backend: Express.js handles API requests, business logic, and role-based authorization.
4. Database: MongoDB stores application data through Mongoose.
5. Vendor: Verifies citizen details and digital tokens before distribution.
6. Government: Monitors system activities through administrative dashboards.

📂 Project Structure

HACKTHON/
│
├── client/              # Frontend application
│
├── server/              # Backend application
│   ├── utils/           # Utility functions and seed data
│   ├── server.js         # Backend entry point
│   └── package.json      # Backend dependencies
│
├── styles.css
├── vendor.css
└── README.md

⚙️ Installation & Setup

Prerequisites

- Node.js (v18 or above)
- MongoDB
- Git
- npm

1. Clone the Repository

git clone https://github.com/Sushantt8340/HACKTHON.git
cd HACKTHON

2. Install Backend Dependencies

cd server
npm install

3. Configure Environment Variables

Create a ".env" file inside the "server" directory and configure the required environment variables according to the backend configuration.

PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

4. Start the Backend Server

npm run dev

For production:

npm start

5. Run the Frontend

Open the frontend application from the "client" directory using your configured local development server.

🔐 Security & Authentication

- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based authorization.
- Protected API endpoints.
- Request validation using Express Validator.

🎯 Project Objectives

- Reduce waiting time at ration distribution centers.
- Improve accessibility and convenience for citizens.
- Minimize manual verification and distribution inefficiencies.
- Improve inventory visibility and administrative monitoring.
- Promote transparency and accountability in the Public Distribution System.

🔮 Future Enhancements

- AI-powered demand forecasting and inventory optimization.
- Advanced analytics for government administrators.
- Multilingual support for wider accessibility.
- SMS and WhatsApp notifications for booking updates.
- Enhanced fraud detection and distribution monitoring.

👨‍💻 Contributors

AnnaDarpan Development Team

Developed as a collaborative project for the Bharat Tech Hackathon.

📄 License

This project is licensed under the MIT License.

---

AnnaDarpan – Technology for Transparent and Efficient Ration Distribution.
