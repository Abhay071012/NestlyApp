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
MongoDB connection

Server port

JWT authentication

Frontend origin / CORS

Groq API key

ImageKit credentials

Email service configuration

Use the exact variable names expected by the source code. Never upload secret credentials or API keys to GitHub.

5. Run the Application

Run the backend and frontend in separate terminals using the scripts defined in their respective package.json files.

# Backend
npm run dev

# Frontend
npm run dev

🔄 Application Workflow

Users register or log in to the platform.

Travellers browse, search, and filter property listings.

Property owners add accommodation details and upload images.

Travellers select a property and proceed through the booking workflow.

Users can view their booking history and details.

Users can generate AI-powered property descriptions and travel itineraries.

🚀 Deployment

Frontend: Netlify

Backend: Vercel

Database: MongoDB

🔮 Future Enhancements

Integration of a real payment gateway.

Improved booking availability and date-conflict validation.

Enhanced search and filtering capabilities.

Automated unit and integration testing.

Improved AI recommendation accuracy.

Better performance, scalability, and user experience.

⚠️ Current Limitations

Payment workflow is simulated; no real payment gateway is integrated.

Booking availability validation can be improved.

AI-generated content may require manual review.

Automated testing is not yet configured.

👨‍💻 Project Information

Project Name: NESTLY – AI-Powered Stay & Travel Platform
Project Type: Full-Stack Web Development Project
Domain: Property Booking & Travel Planning

## 🌐 Live Demo

Experience NESTLY here:

🔗 **[Visit NESTLY – Live Website](https://nestlyapp.netlify.app/)**

Explore the platform and experience its property browsing, booking workflow, and AI-powered travel planning features.

⭐ If you find this project interesting, feel free to explore the repository!

Built with ❤️ using React, Node.js, Express, MongoDB, and Groq AI.
