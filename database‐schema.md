# Database Schema

[Return to Home](Home)

### 📌 Users Table
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  role VARCHAR(50) NOT NULL,
  totp_secret TEXT
);
```
### 📌 Doctors Table
```sql
CREATE TABLE doctors (
  doctor_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  specialty VARCHAR(255) NOT NULL
);
```