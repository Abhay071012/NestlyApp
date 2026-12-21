# 🏡 NESTLY – AI-Powered Stay & Travel Platform

**NESTLY** is a full-stack property booking and travel platform designed to connect travellers with property owners. It allows users to explore properties, manage accommodation listings, make bookings, and leverage AI-powered tools to simplify travel planning.

The platform combines property management, booking functionality, and AI-powered assistance to deliver a convenient accommodation and travel-planning experience.

## ✨ Key Features

### 👤 User Authentication
- User registration and login.
- Secure authentication using JSON Web Tokens (JWT).
- HTTP-only cookies for token handling.
- Password hashing using bcrypt.
- Forgot password and password reset functionality.

### 🏠 Property Management
- Browse and explore available properties.
- Search and filter property listings.
- View detailed property information.
- Property owners can create and manage accommodation listings.
- Upload property images and profile avatars using ImageKit.

### 📅 Booking Management
- Create property booking orders.
- Simulated payment workflow.
- View booking history and booking details.
- Manage current booking information.

### 🤖 AI-Powered Features
- **AI Property Description Generator:** Generates property descriptions using Groq AI.
- **AI Trip Planner:** Generates day-wise travel itineraries based on destination, budget, duration, number of travellers, and interests.
- Provides accommodation suggestions based on trip requirements.

### 📍 Location Integration
- Interactive maps using Leaflet and OpenStreetMap.
- Address geocoding using Nominatim.

### 📧 Email Integration
- Password recovery emails using Nodemailer.
- Email templates generated with Mailgen.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js 18, Vite |
| State Management | Redux Toolkit |
| Routing | React Router DOM |
| UI | CSS, Ant Design |
| HTTP Requests | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| AI Integration | Groq AI |
| Image Storage | ImageKit |
| Email Services | Nodemailer, Mailgen |
| Maps | Leaflet, OpenStreetMap, Nominatim |
| Deployment | Netlify, Vercel |

## 🏗️ Project Architecture

NESTLY follows a client-server architecture.

1. **Frontend:** React.js provides the user interface and manages application state using Redux Toolkit.
2. **API Communication:** Axios sends HTTP requests between the frontend and backend.
3. **Backend:** Node.js and Express.js handle API requests, authentication, business logic, and integrations.
4. **Database:** MongoDB stores user, property, and booking information.
5. **External Services:** Groq AI, ImageKit, Nodemailer, and mapping services provide additional functionality.

## 🗄️ Database Models

The project primarily uses the following MongoDB models:

- **User:** Stores user account and profile information.
- **Property:** Stores accommodation details, images, pricing, amenities, and location.
- **Booking:** Stores booking-related information and booking records.

## 📂 Project Structure

```text
NESTLY/
│
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── assets/
│   │   └── ...
│   └── package.json
│
├── server/                 # Node.js backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   └── ...
│
└── README.md
```

*Note: Directory names are illustrative. Update them according to the actual repository structure.*

## ⚙️ Installation & Setup

### Prerequisites
- Node.js
- npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Abhay071012/NestlyApp
cd NESTLY
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

```bash
cd ../server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory and configure the
