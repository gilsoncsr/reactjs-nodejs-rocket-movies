# Rocket Movies

A full-stack movie rating and review application built with React.js frontend and Node.js backend, featuring user authentication, movie management, and rating systems.

## 🎯 Project Overview

Rocket Movies is a comprehensive movie application that allows users to rate, review, and manage their favorite movies. The application consists of a React.js frontend and a Node.js/Express backend with SQLite database, providing a complete movie management experience.

## 🛠️ Technologies Used

### Frontend

- **React 18** - Modern React with hooks and functional components
- **React Router** - Client-side routing
- **Styled Components** - CSS-in-JS styling
- **Axios** - HTTP client for API communication
- **Vite** - Fast build tool and development server

### Backend

- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **SQLite** - Lightweight database
- **Knex.js** - SQL query builder
- **JWT** - JSON Web Tokens for authentication
- **Multer** - File upload middleware
- **bcryptjs** - Password hashing
- **PM2** - Process manager for production

## 📁 Project Structure

```
rocket-movies/
├── web/                       # Frontend React application
│   ├── src/
│   │   ├── components/        # Reusable React components
│   │   ├── pages/            # Page components
│   │   ├── routes/           # Routing configuration
│   │   ├── services/         # API services
│   │   ├── styles/           # Global styles and themes
│   │   └── hooks/            # Custom React hooks
│   ├── public/               # Static assets
│   ├── package.json          # Frontend dependencies
│   └── vite.config.js        # Vite configuration
├── server/                    # Backend Node.js application
│   ├── src/
│   │   ├── controllers/      # Request handlers
│   │   ├── routes/           # API routes
│   │   ├── database/         # Database configuration
│   │   ├── middleware/       # Custom middleware
│   │   ├── configs/          # Configuration files
│   │   └── utils/            # Utility functions
│   ├── database/             # SQLite database files
│   ├── tmp/                  # File uploads
│   └── package.json          # Backend dependencies
└── README.md                 # Project documentation
```

## 🚀 Features

### User Management

- **User Registration** - Create new accounts
- **User Authentication** - Login/logout functionality
- **Profile Management** - Update user information
- **Avatar Upload** - Profile picture management

### Movie Management

- **Create Movies** - Add new movies with titles and descriptions
- **Edit Movies** - Modify existing movie information
- **Delete Movies** - Remove movies from the system
- **Movie Categories** - Organize movies with tags
- **Search Movies** - Find movies by title or tags

### Rating System

- **Movie Ratings** - Rate movies from 1 to 5 stars
- **User Reviews** - Add personal reviews and comments
- **Rating Display** - Visual star rating system
- **Average Ratings** - Calculate and display average ratings

### File Management

- **File Upload** - Attach images to movies
- **Image Support** - Upload and display movie posters
- **File Storage** - Secure file storage system

## 🎨 Design Features

- **Modern UI** - Clean and intuitive interface
- **Responsive Design** - Works on all device sizes
- **Dark/Light Theme** - Theme switching capability
- **Professional Styling** - Consistent design language
- **User Experience** - Intuitive navigation and interactions

## 🚀 How to Run

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Backend Setup

```bash
cd server
npm install
npm run dev
```

### Frontend Setup

```bash
cd web
npm install
npm run dev
```

### Database Setup

```bash
cd server
npm run migrate
```

### Production Setup

```bash
cd server
npm start
```

## 📱 Application Structure

### Frontend Pages

- **Sign In** - User authentication
- **Sign Up** - User registration
- **Home** - Movies dashboard
- **New Movie** - Create movie form
- **Movie Details** - View and edit movies
- **Profile** - User profile management

### Backend API Endpoints

- **Authentication** - `/sessions` (POST)
- **Users** - `/users` (POST, PUT)
- **Movies** - `/movies` (GET, POST, PUT, DELETE)
- **Tags** - `/tags` (GET, POST, DELETE)
- **Files** - `/files` (static file serving)

## 🔧 Technical Features

### Frontend

- ✅ **React Hooks** - Modern React patterns
- ✅ **Context API** - State management
- ✅ **Custom Hooks** - Reusable logic
- ✅ **Responsive Design** - Mobile-first approach
- ✅ **Error Handling** - Graceful error management
- ✅ **Loading States** - User feedback

### Backend

- ✅ **RESTful API** - Standard API design
- ✅ **Authentication** - JWT-based security
- ✅ **File Upload** - Multer integration
- ✅ **Database** - SQLite with Knex.js
- ✅ **Validation** - Input validation and sanitization
- ✅ **Error Handling** - Comprehensive error management
- ✅ **PM2 Process Manager** - Production deployment

## 🗄️ Database Schema

### Users Table

- `id` - Primary key
- `name` - User's full name
- `email` - Unique email address
- `password` - Hashed password
- `avatar` - Profile picture filename
- `created_at` - Account creation timestamp
- `updated_at` - Last update timestamp

### Movies Table

- `id` - Primary key
- `title` - Movie title
- `description` - Movie description
- `rating` - Movie rating (1-5)
- `user_id` - Foreign key to users
- `created_at` - Movie creation timestamp
- `updated_at` - Last update timestamp

### Tags Table

- `id` - Primary key
- `name` - Tag name
- `movie_id` - Foreign key to movies
- `user_id` - Foreign key to users

## 🔐 Security Features

- **Password Hashing** - bcryptjs for secure password storage
- **JWT Authentication** - Secure token-based authentication
- **Input Validation** - Server-side validation
- **File Upload Security** - Secure file handling
- **CORS Configuration** - Cross-origin resource sharing

## 📊 Performance Features

- **Database Indexing** - Optimized queries
- **File Compression** - Efficient file storage
- **Caching** - Response caching strategies
- **Lazy Loading** - Component and route lazy loading
- **Code Splitting** - Optimized bundle sizes
- **PM2 Process Management** - Production optimization

## 🎯 Use Cases

This application is ideal for:

- **Movie Enthusiasts** - Personal movie collections
- **Film Critics** - Professional movie reviews
- **Movie Clubs** - Shared movie discussions
- **Entertainment Platforms** - Movie recommendation systems
- **Content Management** - Movie database management

## 🔗 API Documentation

### Authentication Endpoints

- `POST /sessions` - User login
- `POST /users` - User registration
- `PUT /users` - Update user profile

### Movies Endpoints

- `GET /movies` - List user movies
- `POST /movies` - Create new movie
- `PUT /movies/:id` - Update movie
- `DELETE /movies/:id` - Delete movie

### Tags Endpoints

- `GET /tags` - List movie tags
- `POST /tags` - Create tag
- `DELETE /tags/:id` - Delete tag

## 🎬 Movie Features

### Rating System

- **Star Ratings** - 1 to 5 star rating system
- **User Reviews** - Personal movie reviews
- **Average Ratings** - Calculated average ratings
- **Rating Display** - Visual star representation

### Movie Organization

- **Categories** - Movie genre classification
- **Tags** - Custom movie tags
- **Search** - Find movies by title or tags
- **Sorting** - Sort movies by rating, date, etc.

## 📈 Future Enhancements

- **Movie Database Integration** - TMDB API integration
- **Advanced Search** - Full-text search capabilities
- **Movie Recommendations** - AI-powered suggestions
- **Social Features** - User following and sharing
- **Mobile App** - React Native version
- **Real-time Updates** - WebSocket integration
