# Secure Login System

A production-ready Node.js authentication system with Express, MongoDB, and JWT.

## Features

- ✅ Password hashing with bcrypt (salt rounds: 12)
- ✅ JWT token authentication with HTTP-only cookies
- ✅ Input validation with express-validator
- ✅ Rate limiting (5 auth attempts per 15 minutes)
- ✅ Security headers (XSS, CSRF protection)
- ✅ MongoDB with Mongoose ODM
- ✅ Environment configuration

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment:**
   Update `.env` file with your MongoDB URI and JWT secret:
   ```
   MONGO_URI=mongodb://localhost:27017/secure-login
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   NODE_ENV=development
   ```

3. **Start MongoDB:**
   Make sure MongoDB is running on your system.

4. **Run the server:**
   ```bash
   npm start
   ```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/profile` - Get user profile (protected)
- `GET /api/auth/verify` - Verify token validity

### Health Check
- `GET /health` - Server health status

## Usage Examples

### Register
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}' \
  -c cookies.txt
```

### Access Protected Route
```bash
curl -X GET http://localhost:3000/api/auth/profile \
  -b cookies.txt
```

## Security Features

- **Rate Limiting**: 5 authentication attempts per 15 minutes per IP
- **Password Hashing**: bcrypt with 12 salt rounds
- **Secure Cookies**: HTTP-only, SameSite=strict
- **Input Validation**: Email format and password length validation
- **Security Headers**: XSS protection, content type options, frame options
- **Error Handling**: Generic error messages to prevent information leakage

## Production Considerations

1. Use HTTPS in production
2. Set strong JWT_SECRET (32+ characters)
3. Configure proper CORS policies
4. Set up proper logging and monitoring
5. Use environment-specific configurations
6. Consider implementing refresh tokens for longer sessions