# **PowerPlate Wiki**

![PowerPlate Logo](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/Screenshot_2024-10-21_at_6.17.08_PM.png)

## **A. Overview**

### **Project Name:**  
**PowerPlate**

### **Purpose:**  
PowerPlate is a mobile app designed to help users track their nutritional intake and achieve their dietary goals. The app offers personalized meal suggestions, meal logging, and detailed nutritional insights based on user preferences and available ingredients.

### **Brief Description:**  
PowerPlate combines a user-friendly meal logging system with AI-powered recipe suggestions. It allows users to log their meals, track macros, and get tailored recipes based on what ingredients they have at home, ensuring they meet their nutritional goals.

### **Main Features:**  
- **Nutritional Tracking:** Track your daily intake of calories, protein, fat, and other nutrients.
- **AI Recipe Suggestions:** Receive customized recipe suggestions based on available ingredients.
- **Personalized Goals:** Set and track your nutritional goals, such as calorie limits or macro distribution.
- **Meal Logging:** Easily log and edit meals, helping you stay on top of your diet.

### **Technologies Used:**  
- **Languages:** Dart (Flutter)  
- **Frontend:** Flutter, FlutterFlow  
- **Backend:** Firebase Authentication, Firestore, Cloud Functions  
- **Analytics:** Google Analytics  
- **Design:** Figma

---

## **B. Architecture**

### **Purpose:**  
This section details the overall structure of PowerPlate, covering both the frontend and backend components.

### **Architecture Diagram**  
Below is a visual representation of PowerPlate's architecture, showing how different components interact:

![Architecture Diagram](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/Arch%20diagram.png)

### **Frontend Architecture**  
The frontend is built using Flutter and FlutterFlow, which help create a responsive, user-friendly interface. Major components include:
- **Home Screen:** Displays the user's meal log and nutritional data.
- **Recipe Screen:** Displays AI-generated recipes based on available ingredients.
- **Profile Screen:** Allows users to manage their nutritional goals and personal settings.

![Frontend Architecture](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/frontendarch.png)

### **Backend Architecture**  
The backend is built on Firebase, which manages authentication, real-time database storage, and cloud functions. Key components include:
- **Firebase Authentication:** Manages user login and authentication.
- **Firestore Database:** Stores user data, including meals, goals, and preferences.
- **Cloud Functions:** Handle server-side processing for tasks like recipe generation and meal logging.

![Backend Architecture](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/backendarch.png)

---

## **C. UX Flow**

### **Purpose:**  
This section outlines the user experience flow, explaining how users interact with the app from screen to screen.

### **Wireframes**  
Wireframes show the basic layout and design of each screen in the app before it’s fully developed.

![Wireframe 1](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow1.png)  
![Wireframe 2](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow2.png)  
![Wireframe 3](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/pageflow3.png)

### **App Screen Flow**  
Here’s a flowchart depicting how users navigate through the app, starting from the home screen to logging meals and receiving recipe suggestions.

![App Screen Flow](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/flowchart.png)

---

## **D. Database Schema**

### **Purpose:**  
This section provides a detailed look at the Firestore database schema used in PowerPlate.

### **Database Diagram**  
The following diagram shows the Firestore collections and their relationships:

![Database Diagram 1](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema1.png)  
![Database Diagram 2](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema2.png)  
![Database Diagram 3](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema3.png)  
![Database Diagram 4](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema4.png)  
![Database Diagram 5](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/schema5.png)

### **Collections and Documents**  
PowerPlate’s Firestore database includes collections for users, meals, and recipes. Each collection contains documents that store relevant information.

### **Fields and Data Types**  
- **User Collection:** Includes fields like `userId` (String), `profileSettings` (Map), and `mealLogs` (Array).
- **Meal Collection:** Includes fields like `mealName` (String), `calories` (Number), and `ingredients` (Array).
- **Recipe Collection:** Includes fields like `recipeId` (String), `ingredients` (Array), and `instructions` (String).

### **JSON Schema**  
![json.png](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/json.png)

---

## **E. Metrics**

### **Metrics Description - HEART Framework**  
PowerPlate uses the HEART framework to track user engagement and satisfaction:
- **Happiness:** User ratings, feedback, and app reviews.
- **Engagement:** Frequency of app usage and feature interaction.
- **Adoption:** Number of new users over time.
- **Retention:** The percentage of users who continue using the app after the first month.
- **Task Success:** How well users can achieve their dietary goals using the app.

### **Metrics Collection**  
Metrics are collected using Google Analytics and Firebase Analytics to track app performance and user behavior.

![Metrics Collection](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/googlelytics.png)

---

## **F. API Documentation**

### **Purpose:**  
This section documents the APIs used by PowerPlate, including third-party services like Edamam for recipe suggestions.

### **API Endpoints**  
- **GET /recipes:** Fetches recipe suggestions based on user-input ingredients.
- **POST /meal-log:** Logs a user’s meal to the database.
- **GET /user-profile:** Retrieves a user’s profile and nutritional goals.

![API Endpoint 1](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/API1.png)  
![API Endpoint 2](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/API2.png)

### **Request and Response Formats**  
*To be added*: Detailed explanation of the expected request and response formats, including headers, parameters, and body content.

### **Authentication**  
Authentication is handled using Firebase Authentication. API requests are validated using tokens provided during the login process.

---

## **G. Backend Services**

### **Purpose:**  
This section covers the backend services integrated with PowerPlate, including authentication and cloud functions.

### **Authentication**  
PowerPlate uses Firebase Authentication to handle user login. Supported methods include:
- Email/password login
- Google authentication
- Facebook authentication (optional)

### **Cloud Functions**  
PowerPlate uses Firebase Cloud Functions to perform server-side tasks like processing recipes or logging meals.

### **Database Security**  
Firebase Firestore security rules ensure that user data is protected. Only authorized users can access their own meal logs and profiles.

### **Metrics/Analytics**  
User engagement and app performance are tracked through Firebase Analytics. Data is analyzed to improve user experience and app features.

![Analytics](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/googlelytics2.png)

### **Remote Configuration**  
Remote Configuration is used to update certain features of the app without requiring a new version release. For example, nutritional goal settings can be adjusted remotely based on user feedback.
