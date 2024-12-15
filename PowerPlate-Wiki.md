![Alt Text](https://github.com/mconnors55/PowerPlate/blob/main/assets/images/Group_10.png)

Welcome to the **PowerPlate** documentation! This Wiki contains all the information developers need to understand, set up, and maintain the PowerPlate app.

---

## A. Overview

### **Project Name:**  
**PowerPlate**

### **Purpose:**  
PowerPlate is a personalized nutrition and meal planning app that empowers users to create tailored diets and recipes based on their health goals, preferences, and lifestyle. Its goal is to simplify meal prep, improve dietary adherence, and support long-term health.

### **Brief Description:**  
PowerPlate integrates user-specific inputs such as age, activity level, gym time, and dietary preferences to generate meal plans, track nutrients, and recommend recipes using available ingredients.

### **Main Features:**  
- **Custom Diet Plans:** Generate diets based on user data like goals and preferences.  
- **Recipe Suggestions:** Provide recipes tailored to the user’s available ingredients.  
- **Nutrition Tracking:** Track daily macros, protein, and overall nutrient intake.  
- **Profile Management:** Allow users to upload and edit profile photos securely.  

### **Technologies Used:**  
- **Languages:** Dart (Flutter)  
- **Frontend:** Flutter and FlutterFlow  
- **Backend:** Firebase Authentication, Firestore, Cloud Functions  
- **Analytics:** Google Analytics  
- **Design:** Figma  

---

## B. Architecture

### **Purpose:**  
This section outlines the structure of the PowerPlate app, covering both frontend and backend components.

### **Architecture Diagram:**  
![Architecture Diagram](link_to_image)  
*(A visual representation of how the frontend, backend, and third-party integrations interact.)*

### **Frontend Architecture:**  
- **Framework:** Flutter  
- **Structure:**  
  - Screens for each feature (e.g., Home, Diet Plan, Recipes)  
  - Reusable components in the `widgets/` directory  
  - Navigation handled via `Navigator` with clear routing for modularity  

### **Backend Architecture:**  
- **Firebase Authentication:** Secure login and sign-up methods (email/password, OAuth).  
- **Firestore Database:** Centralized data storage for user profiles, diet plans, and recipes.  
- **Cloud Functions:** Serverless functions for recipe generation and nutrient analysis.  
- **Google Analytics:** Collect user behavior metrics to improve user experience.  

---

## C. UX Flow

### **Purpose:**  
Detailing how users navigate and interact with PowerPlate for seamless experiences.

### **Wireframes:**  
*(Sketches of screens including Home, Profile, Meal Plan, and Recipes)*  

### **App Screen Flow:**  
*(A flowchart depicting user interactions and transitions, e.g., Sign-In → Home → Meal Plan → Recipe Details.)*  

---

## D. Database Schema

### **Purpose:**  
Define the structure of the Firestore database used in PowerPlate.

### **Database Diagram:**  
*(Visual representation of collections and their relationships.)*

### **Collections and Documents:**  

### **Fields and Data Types:**  
Each document includes metadata for easy querying and filtering, e.g., `createdAt` (Timestamp).

### **JSON Schema:**  

## E. Metrics

### **Metrics Description (HEART Framework):**  
1. **Happiness**: User satisfaction with generated meal plans.  
2. **Engagement**: Frequency of app usage.  
3. **Adoption**: Number of new users signing up weekly.  
4. **Retention**: Percentage of users returning after a month.  
5. **Task Success**: Number of successfully completed meal plans or recipes.  

---

## F. API Documentation

### **Purpose:**  
Document APIs and cloud functions, including endpoints, request methods, and authentication mechanisms.

### **API Endpoints:**  


### **Request and Response Formats:**  
