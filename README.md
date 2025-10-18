# oddball-code-challenge-repo-1760791192700-wilson-full-stack-developer

# Coding Challenge

## Problem Description
Hello Sarah, this challenge is designed for the Full Stack Developer position you are applying for. As this is a senior level role, we expect you to demonstrate your expertise in building RESTful APIs with authentication and database integration while adhering to security best practices.

## Requirements
- Build a RESTful API that allows users to register and log in.
- Implement JWT authentication for user sessions.
- Create a PostgreSQL database schema for storing user data.
- Ensure proper error handling, including validation errors and server errors.
- Follow security best practices to protect sensitive user information.

## Technical Specifications  
- Use Node.js with Express for the backend.
- Use PostgreSQL as the database.
- The API should support the following endpoints:
  - `POST /api/register` for user registration.
  - `POST /api/login` for user authentication.
- Include middleware for authentication and error handling.
- Use environment variables for sensitive configuration settings.

## Starter Files

### File 1: server.js
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const { Pool } = require('pg');
const jwt = require('jsonwebtoken');

const app = express();
const port = process.env.PORT || 3000;
const pool = new Pool({
  user: 'your_user',
  host: 'localhost',
  database: 'your_database',
  password: 'your_password',
  port: 5432,
});

app.use(bodyParser.json());

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});

// Routes will be defined here

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

### File 2: routes/user.js  
```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');
const pool = require('../db');

const router = express.Router();

// User registration
router.post('/register', async (req, res) => {
  const { username, password } = req.body;
  const hashedPassword = await bcrypt.hash(password, 10);
  const result = await pool.query('INSERT INTO users (username, password) VALUES ($1, $2)', [username, hashedPassword]);
  
  res.status(201).json({ message: 'User registered successfully!' });
});

// User login
router.post('/login', async (req, res) => {
  const { username, password } = req.body;
  const user = await pool.query('SELECT * FROM users WHERE username = $1', [username]);
  
  if (!user.rows.length || !(await bcrypt.compare(password, user.rows[0].password))) {
    return res.status(401).json({ message: 'Invalid credentials' });
  }

  const token = jwt.sign({ id: user.rows[0].id }, 'your_jwt_secret', { expiresIn: '1h' });
  res.json({ token });
});

module.exports = router;
```

### File 3: db.js  
```javascript
const { Pool } = require('pg');

const pool = new Pool({
  user: 'your_user',
  host: 'localhost',
  database: 'your_database',
  password: 'your_password',
  port: 5432,
});

const createTable = async () => {
  const query = `
  CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
  )`;
  await pool.query(query);
};

createTable();

module.exports = pool;
```

## Sample Data
To test your API, use the following sample data for registration:

```json
{
  "username": "testuser",
  "password": "testpassword"
}
```

## Evaluation Criteria
- Correctness: The API should function as intended without errors.
- Security: Proper handling of passwords and tokens.
- Code Quality: Clean, maintainable, and well-structured code.
- Error Handling: Comprehensive error handling for all routes.

## Submission Instructions
Please submit your solution as a zip file containing the following:
- All code files
- A README.md file with instructions on how to run your application
- Your database setup instructions

Ensure that your code is well-commented and easy to follow. Good luck!