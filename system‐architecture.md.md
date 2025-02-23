# System Architecture

[Return to Home](Home)

AetherCare follows a **modular architecture** for scalability and maintainability.

### 🖥 Backend:
- **Framework:** Node.js (Express + TypeScript)
- **Database:** PostgreSQL
- **ORM:** `sqlQuest`
- **Authentication:** JWT + TOTP (Speakeasy)
- **Cloud Storage:** Cloudinary (for medical images)
- **Logging:** Winston

### 📱 Frontend:
- **Framework:** Flutter (Mobile) & React (Web)
- **State Management:** Riverpod (Flutter), Redux (React)

### 🔗 API & External Services:
- Cloudinary (File Storage)
- Firebase (Notifications)
- Redis (Caching)