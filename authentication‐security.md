# Authentication & Security

[[Return to Home](https://chatgpt.com/c/Home)](Home)

AetherCare uses **multi-layered security**, including:
- **JWT Tokens** for session management
- **TOTP (Two-Factor Authentication)** using Speakeasy
- **Password hashing** with bcrypt
- **Role-based Access Control (RBAC)**

This document provides a structured **Wiki Page** detailing the **user authentication and TOTP verification flow** in AetherCare.

---

## **📌 Application Flow - AetherCare Authentication**

### **📝 Overview**
This page explains the authentication and TOTP (Time-based One-Time Password) verification flow in the AetherCare application. Users must authenticate using their email and password. Doctors require an additional TOTP code for login verification.

---

## **🔹 User Authentication Flow**

### **1️⃣ Signup Process**
1. User submits **signup request** with email, password, and role (**doctor, patient, admin**).
2. System validates the request and creates the user.
3. User receives an **OTP via email** for verification.
4. User submits the OTP to complete the signup process.
5. If the user is a **doctor**, a **TOTP secret** is generated and stored in the database.
6. System returns user details and a QR code for TOTP setup (doctors only).

### **2️⃣ Login Process**
- **Patients & Admins:**
  1. Enter **email and password** → System verifies credentials.
  2. If valid, user is authenticated, and a JWT token is issued.

- **Doctors:**
  1. Enter **email and password** → System verifies credentials.
  2. If valid, the system checks the user role:  
   - **Patient/Admin** → System issues a JWT token immediately.  
   - **Doctor** → System checks if the **TOTP secret is already generated**:  
     - ✅ **If generated** → System sends a message confirming the status and waits for the otp to be sent to verifytotp endpoint.  
     - ❌ **If not generated** → System generates and stores the TOTP secret, then sends it along with a message. 
  3. **/verify-totp** → Enter TOTP code → System verifies using `speakeasy`.
     - ✅ **If valid**, JWT token is issued.
     - ❌ **If invalid**, system returns an error.

---

## **🔹 Backend API Flow**

### **1️⃣ `POST /signup` - User Signup**
- **Controller:** `UserController.signup`  
- **Flow:**  
   - Validate payload  
   - Create user  
   - Return response  

### **2️⃣ `POST /login` - Login**  
- **Controller:** `AuthController.login`  
- **Flow:**  
   - Validate credentials  
   - Check user role  
   - **Patient/Admin** → Issue JWT token  
   - **Doctor** → Check TOTP status  
     - If generated, send confirmation message  
     - If not generated, create TOTP secret and send with message  

### **3️⃣ `POST /verify-totp` - Verify TOTP Code**  
- **Controller:** `AuthController.verifyTOTP`  
- **Flow:**  
   - Fetch stored TOTP secret from DB  
   - Verify user-provided TOTP code  
   - If valid → Generate JWT token  
   - If invalid → Return error  

---

## **🔹 TOTP Verification Code (Speakeasy Implementation)**
```typescript
const isValid = speakeasy.totp.verify({
  secret: user.totp_secret,
  encoding: "base32",
  token: totpCode,
  window: 1, // Allows slight time drift
});
```

---

## **📌 Flowchart - Authentication & TOTP Verification**

```plaintext
[ User Login ]
     ↓
[ Check Credentials ]
     ↓
[ Role: Doctor? ] -- No --> [ Issue JWT Token ]
     ↓ Yes
[ Prompt for TOTP Code ]
     ↓
[ Verify Code with Speakeasy ]
     ↓
[ Valid? ] -- No --> [ Return Error ]
     ↓ Yes
[ Issue JWT Token ]
```

---

### **🛠️ Debugging & Common Issues**
1️⃣ **"Invalid input syntax for type uuid" Error**
   - Ensure that the **UUID** is correctly formatted.

2️⃣ **"Invalid TOTP Code"**
   - Check if the authenticator app is correctly set up.
   - Verify that the **TOTP secret** stored in the database matches the one in the app.
   - Ensure that the server and client time are synchronized.

---

### **📌 Next Steps**
- ✅ Store **TOTP secrets** securely.
- ✅ Implement **backup codes** for doctors who lose authenticator access.
- ✅ Allow doctors to **reset TOTP settings** if needed.

---

This **Wiki Page** is structured for a **GitHub Wiki** or **Notion Wiki**. Let me know if you need any modifications! 🚀