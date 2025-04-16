# 🐾 Cat Hero / Neko Hero – System Requirements

---

## ✅ Functional Requirements

### 👤 User Registration and Authentication
- **FR001** – The system must allow new users (pet owners and sitters) to register.
- **FR002** – The system must allow login using email/password or third-party accounts (Google/Apple).
- **FR003** – The system must allow password recovery via email.

### 🐱 Profile Management
- **FR004** – Pet owners must be able to create and edit their personal profiles.
- **FR005** – Sitters must be able to create and edit their profiles, including services, pricing, and availability.
- **FR006** – Pet owners must be able to register multiple cats with details such as name, age, diet, medications, and behavior.

### 🔍 Sitter Search and Selection
- **FR007** – Pet owners must be able to search for sitters by location, service type, and availability.
- **FR008** – Pet owners must be able to view complete sitter profiles, including ratings, photos, and service descriptions.
- **FR009** – Pet owners must be able to favorite sitters.

### 📆 Service Scheduling
- **FR010** – Pet owners must be able to request a service with a specific sitter.
- **FR011** – Sitters must be able to accept or decline service requests.
- **FR012** – The system must display a calendar with confirmed appointments for both sitters and pet owners.

### 💬 Communication
- **FR013** – The system must enable chat between pet owners and sitters after a service request is sent.
- **FR014** – The system must send notifications about new messages and updates.

### 💸 Payments
- **FR015** – The system must allow pet owners to make online payments for services.
- **FR016** – The system must automatically calculate the service fee.
- **FR017** – The system must release payment to the sitter after the service is completed.

### 📷 Service Updates and Monitoring
- **FR018** – Sitters must be able to send reports with photos and comments during the service.
- **FR019** – Pet owners must receive notifications with updates from the sitter.

### ⭐ Ratings and Feedback
- **FR020** – Pet owners must be able to rate the sitter after each service.
- **FR021** – Sitters may optionally rate pet owners.

### ⚠️ Additional Features
- **FR022** – Sitters must be able to set their geographic service radius.
- **FR023** – The system must display nearby available sitters on a map based on the pet owner's location.
- **FR024** – Pet owners must be able to edit or cancel a scheduled appointment in advance.

---

## 🚀 Non-Functional Requirements

### ⏱️ Performance
- **NFR001** – The system must respond to user actions within 2 seconds for most interactions.
- **NFR002** – Sitter search results must load within 3 seconds when filters are applied.

### 📶 Availability and Connectivity
- **NFR003** – The app must support Android devices running version 8.0 (Oreo) or higher.
- **NFR004** – The system must display a friendly message when no internet connection is available.
- **NFR005** – Certain features (e.g., chat and notifications) must require an active internet connection.

### 🔐 Security
- **NFR006** – Passwords must be securely stored using salted hash encryption.
- **NFR007** – All communications between client and server must be encrypted via HTTPS.
- **NFR008** – User data must comply with LGPD/GDPR standards for data protection and privacy.

### 💾 Storage and Backup
- **NFR009** – The system must store user profiles and bookings in a cloud-based database.
- **NFR010** – Media and updates sent during services must be retained for a minimum of 6 months.

### 🧭 Usability
- **NFR011** – The interface must be intuitive and easy to use, with clear icons and navigation.
- **NFR012** – The app must follow Material You design guidelines for Android.
- **NFR013** – The system must support accessibility features (e.g., screen readers, high-contrast mode).

### 🌐 Internationalization
- **NFR014** – The system must support multiple languages (initially Portuguese and English).
- **NFR015** – The system must adapt date, time, and currency formats based on the user’s locale.

### 📱 Updates
- **NFR016** – The app must allow updates via the Play Store without affecting user data.
- **NFR017** – Critical changes must be accompanied by a changelog screen on first launch post-update.

### 🧪 Testability and Maintenance
- **NFR018** – The app must be built with a modular architecture to simplify testing and maintenance.
- **NFR019** – The backend must include a logging system to record errors and crashes.
