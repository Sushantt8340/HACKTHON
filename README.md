
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:111827,50:1D4ED8,100:0F766E&height=180&section=header&text=AnnaDarpan&fontSize=55&fontColor=ffffff&fontAlignY=42&desc=Smart%20Ration%20Distribution%20Platform&descSize=18&descAlignY=68" width="100%" />

### A Smarter, More Transparent Approach to Public Distribution

A unified digital platform connecting **Citizens, Vendors and Government Administrators** to improve ration distribution, coordination and monitoring.

<br/>

<a href="https://anna-darpan.onrender.com">
<img src="https://img.shields.io/badge/EXPLORE%20LIVE%20PROJECT-Visit%20AnnaDarpan-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" />
</a>
<a href="https://github.com/Sushantt8340/HACKTHON">
<img src="https://img.shields.io/badge/SOURCE%20CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/Express.js-Framework-000000?style=flat-square&logo=express" />
<img src="https://img.shields.io/badge/MongoDB-Data%20Layer-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat-square&logo=socketdotio" />

</div>

---

## About the Project

**AnnaDarpan** is a web-based ration distribution and management platform designed to make the Public Distribution System (PDS) more organized, accessible and transparent.

It provides separate interfaces and workflows for three major stakeholders:

- **Citizens:** Access ration services and digital token workflows.
- **Vendors:** Manage token queues, inventory and distribution activities.
- **Government:** Monitor distribution activities, vendor reports and feedback analytics.

The platform aims to reduce manual coordination and improve visibility across the distribution process.

## Platform Modules

<table>
<tr>
<td width="33%" valign="top">

<h3 align="center">Citizen Portal</h3>
<p align="center">👤</p>

- Citizen access
- Digital token workflow
- Ration service journey
- User-focused interface

</td>
<td width="33%" valign="top">

<h3 align="center">Vendor Portal</h3>
<p align="center">🏪</p>

- Vendor authentication
- Dashboard
- Token queue management
- Stock updates
- Feedback workflow

</td>
<td width="33%" valign="top">

<h3 align="center">Government Portal</h3>
<p align="center">🏛️</p>

- Administrative dashboard
- Feedback analytics
- Distribution heatmap data
- Vendor reports

</td>
</tr>
</table>

## Core Capabilities

| Capability | Description |
|:---|:---|
| Role-based Access | Separate workflows for citizens, vendors and administrators |
| Secure Authentication | JWT-based authentication and bcrypt password hashing |
| Token Management | Token status and queue management |
| Real-time Communication | Socket.IO-based role-specific communication |
| Inventory Management | Vendor stock update functionality |
| Analytics | Government feedback analytics and reporting endpoints |
| AI-assisted Services | Prediction, slot recommendation, sentiment analysis and vendor recommendation endpoints |

## System Architecture

```mermaid
flowchart TB
    A["AnnaDarpan Platform"]

    A --> B["Citizen Portal"]
    A --> C["Vendor Portal"]
    A --> D["Government Portal"]

    B --> E["Express REST API"]
    C --> E
    D --> E

    E --> F["Authentication & Validation"]
    F --> G["Controllers / Services"]

    G --> H[("Data Layer")]
    G --> I["AI Service Endpoints"]
    G --> J["Socket.IO"]
```

## Technology Stack

| Layer | Technologies |
|:---|:---|
| Frontend | HTML5 · CSS3 · JavaScript |
| Backend | Node.js · Express.js |
| Database / ODM | MongoDB · Mongoose |
| Authentication | JWT · bcryptjs |
| Real-time | Socket.IO |
| Validation | express-validator |
| Utilities | Nodemailer · dotenv |

## Repository Structure

```text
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
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── styles.css
├── vendor.css
└── README.md
```

## Run Locally

### Prerequisites

- Node.js 18+
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Sushantt8340/HACKTHON.git
cd HACKTHON
```

### 2. Install dependencies

```bash
cd server
npm install
```

### 3. Configure environment

Create a `.env` file inside the `server` folder.

```env
PORT=5000
NODE_ENV=development
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=7d
USE_REAL_OTP=false
OTP_EXPIRY_MINUTES=5
ALLOWED_ORIGINS=*
```

### 4. Start the server

```bash
npm run dev
```

Or run:

```bash
npm start
```

## My Contribution

**Role: Frontend Developer | Team of 3 | 30-Hour Hackathon**

My primary contribution was focused on frontend development and the user-facing experience.

- Developed and refined frontend interfaces.
- Worked on responsive layouts and user workflows.
- Contributed to citizen, vendor and government portal experiences.
- Collaborated with teammates on frontend-backend integration.
- Used AI-assisted development tools to support implementation and debugging.

## Hackathon Achievement

<div align="center">

### Bharat Tech Hackathon

<table>
<tr>
<td align="center" width="50%">
<h1>Top 10</h1>
<strong>Round 1</strong>
</td>
<td align="center" width="50%">
<h1>Top 25</h1>
<strong>Round 2</strong>
</td>
</tr>
</table>

Built collaboratively by a three-member team during a 30-hour hackathon.

</div>

## Future Scope

- Integration with verified public distribution data sources.
- Production-grade persistent database configuration.
- Improved reporting and analytics.
- Enhanced OTP verification and security controls.
- Further development of AI-assisted forecasting and recommendations.

---

<div align="center">

### AnnaDarpan

**Technology for a more transparent distribution ecosystem.**

<br/>

<a href="https://anna-darpan.onrender.com">Live Project</a> ·
<a href="https://github.com/Sushantt8340/HACKTHON">GitHub Repository</a>

<br/><br/>

<sub>Developed as a collaborative hackathon project.</sub>

</div>
