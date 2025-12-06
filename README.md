# 🌱 SproutFlux — Version 1

SproutFlux is an intelligent waste-management iOS application designed for **The Six Farms**. It enables staff to log waste efficiently and helps managers gain insight into waste patterns through data and AI.

Version **1** adds **authentication**, forming the foundation for secure and personalized user workflows in future updates.

---

## 🚀 App Overview
SproutFlux aims to:

- Digitize farm waste logging  
- Classify waste using **Azure AI Vision**  
- Store data securely in Azure (Cosmos DB, Blob Storage)  
- Provide dashboards and weekly insights  
- Enable staff vs. manager role-based access  
- Offer notifications when thresholds are exceeded  

Version 1 focuses primarily on the **sign-in experience**.

---

## ✔️ What’s Completed in v1

### **Authentication**
- Login screen with email + password  
- “Continue as Guest” option  
- User session stored using `UserDefaults`  
- Authentication state managed via `AuthManager`  
- App routing based on login status  

### **User Model**
- `User` struct with email, name, and ID  
- Conforms to `Codable` and `Identifiable`

### **Main App Navigation**
- Tab bar navigation (Log Waste, Dashboard)  
- Placeholder views carried over from v0  

---

## ❗ Not Implemented Yet
- Waste logging  
- Image picker / photo capture  
- Local or cloud database storage  
- Azure backend & AI classification  
- Dashboard analytics  
- Role-based access  
- Push notifications  

---

## 🖥️ Screens Included

### **Login Screen**
- Email & password fields  
- “Sign In” button  
- Guest mode  
- Loading & error handling  

### **App Home Tabs**
After login:
- **Log Waste**
- **Dashboard**

Both contain placeholder UI for now.

---

## 🛠 Tech Stack
- Swift / SwiftUI  
- MVVM architecture  
- `ObservableObject` + `@Published` state  
- UserDefaults for session persistence  
- iOS 17+  

---

## 📁 Folder Structure
SproutFlux-v1
 ├── AuthManager.swift
 ├── LoginView.swift
 ├── ContentView.swift
 ├── LogWasteView.swift
 ├── DashboardView.swift
 ├── Models/
 │    └── User.swift
 └── assets/   ← add screenshots here

![Login Screen](assets/login_v1.png)

Demo Video:
[https://www.youtube.com/watch?v=ef2ahlGh1rw]
