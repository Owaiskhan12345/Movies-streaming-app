# 🎬 Advanced Movie Streaming & Discovery App

A modern, fully responsive Movie Application using React.js with a premium UI/UX design, featuring Netflix-inspired interface, AI recommendations, and comprehensive movie management.

## 📱 Features Overview

### Authentication System
- User Registration & Login
- Forgot Password Recovery
- Remember Me Functionality
- Social Login (Google, GitHub)
- JWT-based Authentication

### Home Page
- Hero Banner with Featured Movies
- Trending Movies Slider
- Popular Movies Section
- Top Rated Movies Section
- Upcoming Movies Section
- Latest Releases Section
- Movie Categories Carousel

### Movie Search & Filtering
- Real-time Search with Suggestions
- Advanced Filters:
  - Genre
  - Language
  - Country
  - Rating
  - Release Year
  - Popularity

### Movie Details
- Movie Poster & Backdrop Image
- Title, Description, Genres
- Runtime, Release Date, Ratings
- Cast & Director Information
- Official Trailer
- Similar Movies
- Reviews & Comments

### User Features
- Watchlist Management
- Favorites Collection
- User Profile with Watch History
- Account Settings
- Dark & Light Mode Toggle

### Reviews System
- Write & Rate Movies
- Edit & Delete Reviews
- Community Ratings

### AI Features
- Personalized Movie Recommendations
- Mood-based Movie Finder
- Smart Search Assistant

### Admin Dashboard
- Manage Movies
- Manage Users
- Manage Reviews
- Analytics Dashboard
- Content Moderation

## 🛠️ Tech Stack

### Frontend
- **React.js** - UI Framework
- **React Router** - Navigation
- **Redux Toolkit** - State Management
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **Axios** - HTTP Client
- **React Query** - Data Fetching

### Backend
- **Node.js** - Runtime
- **Express.js** - Web Framework
- **MongoDB** - Database
- **JWT** - Authentication
- **Mongoose** - ODM

### APIs
- **TMDB Movie API** - Movie Data
- **YouTube API** - Trailer Videos

### Additional Tools
- **PWA** - Progressive Web App
- **Docker** - Containerization
- **Redis** - Caching

## 📁 Project Structure

```
Movies-streaming-app/
├── frontend/                 # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/      # Reusable Components
│   │   ├── pages/           # Page Components
│   │   ├── redux/           # Redux Store & Slices
│   │   ├── services/        # API Services
│   │   ├── utils/           # Utility Functions
│   │   ├── hooks/           # Custom Hooks
│   │   ├── context/         # React Context
│   │   ├── styles/          # Global Styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── backend/                  # Node.js Backend
│   ├── models/              # MongoDB Schemas
│   ├── controllers/         # Route Controllers
│   ├── routes/              # API Routes
│   ├── middleware/          # Custom Middleware
│   ├── config/              # Configuration Files
│   ├── utils/               # Utility Functions
│   ├── validators/          # Input Validators
│   ├── .env.example
│   ├── server.js
│   └── package.json
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+)
- npm or yarn
- MongoDB
- TMDB API Key

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

## 📝 Environment Variables

### Frontend (.env)
```
VITE_API_BASE_URL=http://localhost:5000/api
VITE_TMDB_API_KEY=your_tmdb_api_key
VITE_YOUTUBE_API_KEY=your_youtube_api_key
VITE_GOOGLE_CLIENT_ID=your_google_client_id
VITE_GITHUB_CLIENT_ID=your_github_client_id
```

### Backend (.env)
```
PORT=5000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d
TMDB_API_KEY=your_tmdb_api_key
YOUTUBE_API_KEY=your_youtube_api_key
```

## 🎨 Design Principles

- **Modern Netflix-Inspired Design**
- **Glassmorphism Effects**
- **Smooth Animations with Framer Motion**
- **Loading Skeletons**
- **Beautiful Hover Effects**
- **Professional Typography**
- **Mobile-First Responsive Design**

## ✨ Performance Optimizations

- Infinite Scrolling
- Lazy Loading Images
- API Caching with Redis
- Code Splitting
- SEO Optimization
- PWA Support
- Offline Mode Support

## 👨‍💻 Developer Information

**Developer Name:** Owais Khan  
**Email:** owaiskhanmmd1@gmail.com  
**WhatsApp:** +92 346 2358655

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please follow the project's code style and conventions.

## 📞 Support

For support, email owaiskhanmmd1@gmail.com or reach out on WhatsApp.

---

**Built with ❤️ by Owais Khan**