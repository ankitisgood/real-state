# 🏠 Real Estate Full-Stack Mobile App

A modern, high-performance real estate application built with **React Native**, **Expo SDK 52**, and **Appwrite**. This project demonstrates a seamless property browsing experience with Google Authentication, dynamic listings, and a robust search engine.

---

## 🚀 Tech Stack

| Tool | Purpose |
| :--- | :--- |
| **Expo SDK 52** | Framework for universal native apps & File-based routing |
| **React Native** | Cross-platform UI development |
| **Appwrite** | Backend-as-a-Service (Auth, Database, Storage) |
| **TypeScript** | Type safety and scalable code architecture |
| **NativeWind** | Tailwind CSS styling for React Native |

---

## ✨ Features

* **🔐 Google OAuth:** Secure and seamless user sign-in.
* **🏘️ Dynamic Listings:** Real-time data fetching for latest and recommended properties.
* **🔍 Advanced Search:** Filter and search through properties with ease.
* **📄 Property Details:** Rich media galleries, agent info, and detailed descriptions.
* **👤 User Profiles:** Personalized settings and account management.
* **⚡ Optimized Data Fetching:** Custom hooks inspired by TanStack Query for efficient API management.

---



[Image of mobile app architecture diagram]


---
## 🛠️ Quick Start

Follow these steps to set up the project locally.

### Prerequisites

* [Git](https://git-scm.com/)
* [Node.js](https://nodejs.org/)
* [npm](https://www.npmjs.com/)

### 1. Clone the Repo
```bash
git clone https://github.com/ankitisgood/real-state.git
cd real-state
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Set Up Environment Variables
Create a .env.local file in the root directory and add your Appwrite credentials:

```bash
EXPO_PUBLIC_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
EXPO_PUBLIC_APPWRITE_PROJECT_ID=your_project_id
EXPO_PUBLIC_APPWRITE_DATABASE_ID=your_db_id
EXPO_PUBLIC_APPWRITE_GALLERIES_COLLECTION_ID=your_id
EXPO_PUBLIC_APPWRITE_REVIEWS_COLLECTION_ID=your_id
EXPO_PUBLIC_APPWRITE_AGENTS_COLLECTION_ID=your_id
EXPO_PUBLIC_APPWRITE_PROPERTIES_COLLECTION_ID=your_id
```
### 4. Run the Application
```bash
npx expo start
```

From here, you can run the app on an Android Emulator, iOS Simulator, or via the Expo Go app on your physical device.

## 🗄️ Appwrite Database Setup
To get your backend running exactly like this demo, follow the database configuration guide [here](https://jsmastery.notion.site/Database-Setup-16260f3cbaf3807f8fb6cbed8d1e84fd)
