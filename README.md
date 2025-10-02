# 📇 Business Card App Server

An elegant Node.js REST API for managing users and business cards — with JWT auth, MongoDB, validation, logging, and static files.

---

## ✨ Features

- **👤 User Management**: Register, login, update, toggle business status (Admin, Business, Regular)
- **💳 Business Cards**: Create, read, update, delete, like/unlike
- **🔐 Authentication**: JWT-based protection with role checks
- **🖼️ Static Files**: Serve images, docs, sounds, videos
- **🗄️ Database**: MongoDB via Mongoose
- **✅ Validation**: Robust Joi input validation
- **🧩 Middleware**: CORS, logging, error handling

---

## 🧰 Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bcard-app-server
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   
   Create a `.env` file in the root directory or configure the following in `config/default.json`:
   ```json
   {
     "JWT_KEY": "your_jwt_secret_key",
     "DB_NAME": "your_database_name",
     "DB_PASSWORD": "your_database_password"
   }
   ```

4. **Database Setup**
   - For local MongoDB: Ensure MongoDB is running locally
   - For MongoDB Atlas: Update connection string in `db/dataBases/connectToAtlas.js`

---

## 🚀 Run

### 🧪 Development
```bash
npm run dev
```
This will start the server with nodemon for auto-restart on file changes.

### 🚢 Production
```bash
npm start
```

The server will start on `http://localhost:8181` (default port).

---

## 🌐 API Endpoints

### 🔑 Authentication
- `POST /users` - Register a new user
- `POST /users/login` - User login (returns JWT token)

### 👥 Users
- `GET /users` - Get all users (Admin only)
- `GET /users/:id` - Get user by ID
- `PUT /users/:id` - Update user profile
- `PATCH /users/:id` - Change user business status
- `DELETE /users/:id` - Delete user

### 🪪 Business Cards
- `GET /cards` - Get all business cards
- `GET /cards/my-cards` - Get current user's cards (requires auth)
- `GET /cards/:id` - Get specific business card
- `POST /cards` - Create new business card (Business users only)
- `PUT /cards/:id` - Update business card
- `PATCH /cards/:id` - Like/unlike business card
- `DELETE /cards/:id` - Delete business card

### 🗂️ Static Files
- `GET /images/*` - Serve uploaded images
- `GET /docs/*` - Serve documentation files
- `GET /sounds/*` - Serve audio files
- `GET /videos/*` - Serve video files

## 🔐 Authentication

The API uses JWT (JSON Web Tokens) for authentication. Include the token in the request header:

```
x-auth-token: your_jwt_token_here
```

---

## 📊 Data Models

### User Model
```javascript
{
  name: { first: String, last: String },
  phone: String (validated format),
  email: String (unique, validated),
  password: String (hashed),
  image: { url: String, alt: String },
  address: { state: String, country: String, city: String, street: String, houseNumber: Number, zip: String },
  isAdmin: Boolean,
  isBusiness: Boolean,
  createdAt: Date
}
```

### Business Card Model
```javascript
{
  title: String,
  subtitle: String,
  description: String,
  phone: String (validated format),
  email: String (unique, validated),
  web: String (URL format),
  image: { url: String, alt: String },
  address: { state: String, country: String, city: String, street: String, houseNumber: Number, zip: String },
  bizNumber: Number (7 digits),
  likes: [String],
  createdAt: Date,
  user_id: ObjectId
}
```

---

## 🧱 Project Structure

```
bcard-app-server/
├── auth/                    # Authentication services
├── cards/                   # Business card management
│   ├── helpers/            # Utility functions
│   ├── models/             # Mongoose models
│   ├── routes/             # API routes
│   ├── services/           # Business logic
│   └── validations/        # Input validation
├── config/                 # Configuration files
├── db/                     # Database connection
├── initialData/            # Seed data
├── logger/                 # Logging services
├── middlewares/            # Custom middleware
├── public/                 # Static files
├── router/                 # Main router
├── users/                  # User management
│   ├── helpers/           # Utility functions
│   ├── models/            # Mongoose models
│   ├── routes/            # API routes
│   ├── service/           # Business logic
│   └── validations/       # Input validation
└── utils/                  # Utility functions
```

---

## 🛡️ Security

- 🔑 Password hashing using bcryptjs
- 🎫 JWT token-based authentication
- ✅ Input validation and sanitization
- 🔄 CORS configuration
- 🧩 Role-based access control
- 🛡️ Injection prevention via Mongoose

---

## 📈 Logging

The application includes comprehensive logging:
- 🧾 Morgan HTTP request logger
- 📁 File-based logging with daily rotation
- 🚨 Error logging and tracking

---

## 🧪 Testing

Test files are available in the `tests/` directory:
- `testCors.html` - CORS testing
- `testStatic.html` - Static file serving testing

---

## 📦 Dependencies

### Runtime
- **express**: Web framework
- **mongoose**: MongoDB ODM
- **jsonwebtoken**: JWT authentication
- **bcryptjs**: Password hashing
- **joi**: Input validation
- **cors**: Cross-origin resource sharing
- **morgan**: HTTP request logger
- **config**: Configuration management
- **chalk**: Terminal string styling
- **lodash**: Utility library

### Development
- **nodemon**: Development server with auto-restart

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

## 📄 License

This project is licensed under the ISC License.

---

## 👨‍💻 Author

**Diego Szelepski**

---

## 📞 Support

For support and questions, please open an issue in the repository.
