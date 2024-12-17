# **PowerPlate**

![logo](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/Screenshot_2024-10-21_at_6.17.08_PM.png)

## **What is PowerPlate?**
PowerPlate is an app designed to help users set and track their dietary goals, including calorie, protein, fat, and other nutritional targets. Users can log their meals and track progress toward their goals. The app also includes a recipe generator that uses AI to suggest recipes based on user-provided keywords.

## **Main Features:**  
- **Nutrition Tracking:** Track daily macros, protein, and overall nutrient intake.  
- **Recipe Suggestions:** Provide recipes tailored to the user’s available ingredients.  
- **Profile Management:** Allow users to edit their meals and profile.  

## **Technologies Used:**  
- **Languages:** Dart (Flutter)  
- **Frontend:** Flutter and FlutterFlow  
- **Backend:** Firebase Authentication, Firestore, Cloud Functions  
- **Analytics:** Google Analytics  
- **Design:** Figma  

---

## **B. Architecture**

### **Purpose**  
The architecture section provides a detailed breakdown of the app's structure, including its frontend and backend components.

### **Architecture Diagram**  

![logo](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/Arch%20diagram.png)

The architecture diagram highlights the integration of the app's frontend (built with Flutter and FlutterFlow), backend (Firebase services), and third-party APIs.

### **Frontend Architecture**  

![frontendarch.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/frontendarch.png)

The frontend architecture showcases the Flutter widget hierarchy, UI flows, and state management strategies.

### **Backend Architecture**  

![backendarch.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/backendarch.png)

The backend architecture outlines Firebase Authentication for user login, Firestore for real-time data storage, and Cloud Functions for handling logic and API interactions.

---

## **C. UX Flow**

### **Purpose**  
This section explains the app’s user experience flow, illustrating navigation and interaction between app screens.

### **Wireframes**  
Wireframes demonstrate the app layout and user interface design.  
![pageflow1.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow1.png)  
![pageflow2.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow2.png)  
![pageflow3.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow3.png)  

### **App Screen Flow**  
![flowchart.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/flowchart.png)  

The screen flow diagram maps out user interactions, including onboarding, meal logging, recipe generation, and goal tracking.

---

## **D. Database Schema**

### **Purpose**  
The database schema section describes the structure of the Firestore database used to store user data, recipes, and nutrition goals.

### **Database Diagram**  
Firestore database diagrams illustrate the hierarchical structure:  
![schema1.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema1.png)  
![schema2.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema2.png)  
![schema3.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema3.png)  
![schema4.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema4.png)  
![schema5.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema5.png)  

### **JSON Schema**  
*To be added*: The JSON schema will follow the 305Soft standard for defining collections and document structures.

---

## **E. Metrics**

### **Purpose**  
Metrics measure app performance, user engagement, and feature usage to inform improvements.

### **Metrics Description (HEART Framework)**  
![heartframe.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/heartframe.png)

Using the HEART framework (Happiness, Engagement, Adoption, Retention, Task Success), the app evaluates key metrics for user satisfaction and goal achievement.

### **Metrics Collection**  
Google Analytics tracks user behavior and app performance.  
![googlelytics.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/googlelytics.png)  

---

## **F. API Documentation**

### **Purpose**  
This section documents the external Web APIs and backend Cloud Functions utilized by the app.

### **API Used**  
The Edamam API provides recipe suggestions based on user-input keywords and available ingredients.  
[Edamam API](https://www.edamam.com/)  

### **API Endpoints**  
Example API endpoints for retrieving recipes and nutrition data:  
![API1.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/API1.png)  
![API2.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/API2.png)  

### **Request and Response Formats**  
*To be added*: This will include details of request headers, parameters, and JSON body content returned.

### **Authentication**  
*To be added*: Authentication mechanisms involve Firebase Authentication for secure access.

---

## **G. Backend Services**

### **Purpose**  
This section explains the various backend services integrated into PowerPlate.

### **Authentication and Cloud Functions**  
Firebase Authentication ensures secure user login and account management.  
![backendarch.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/backendarch.png)

### **Database Security**  
*To be added*: Firestore security rules will define access control, ensuring user privacy and data integrity.

### **Metrics/Analytics**  
Google Analytics integration enables the collection of user interaction data.  
![googlelytics2.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/googlelytics2.png)

*To be added*: A detailed explanation of how user behavior data is collected and analyzed.

### **Remote Configuration**  
*To be added*: Firebase Remote Config allows dynamic app configuration without requiring updates, improving flexibility for user preferences.

---
