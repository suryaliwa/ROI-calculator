### **Project Documentation: Full-Stack ROI Calculator**

* **Author Name:** `Surya liwa`  
* **Author Email:** `mr.suryaliwa@gmail.com`  
* **Date:** 07th October 2025

---

### **1\. Project Overview & Goals 💡**

#### **1.1. Problem Statement**

To design, develop, and deploy a full-stack web application that allows users to calculate the Return on Investment (ROI) for a given venture. The application must provide a clean user interface for input, display the calculated results, and offer registered users the ability to save and review their calculation history.

#### **1.2. Project Goal**

The primary goal is to build a functional and deployed **Minimum Viable Product (MVP)** within the 2-hour timeframe. This includes a React frontend, a Node.js/Express backend API, and a MongoDB database, demonstrating proficiency across the full stack.

---

### **2\. Process & Approach**

### This project will be executed in two main phases: a quick planning and architecture phase, followed by an intensive development and deployment phase.

#### **2.1. Phase 1: Planning & Architecture** 

#### **Requirements Analysis:**

* **Functional:**  
  * Allow anonymous users to perform a basic ROI calculation.  
    * Allow users to register and log in.  
    * Authenticated users can save their calculations.  
    * Authenticated users can view a list of their past calculations.  
  * **Core Calculation Logic:**  
    * Inputs: **Initial Investment**, **Final Return**.  
    * Output: **ROI Percentage**. Formula: ROI=Initial Investment(Final Return−Initial Investment)​×100%


  


  

  **Technology Selection (MERN Stack):**

  * **Frontend:** **React** (with Vite for speed) & **Tailwind CSS** for rapid styling.  
  * **Backend:** **Node.js** with the **Express.js** framework for creating a simple RESTful API.  
  * **Database:** **MongoDB** (with Mongoose ODM) for its flexible, schema-less nature, which is ideal for rapid prototyping.  
  * **Deployment:** **Vercel** for the frontend (seamless Git integration) and **Render/Heroku** for the backend API and database.

  **Data Modeling:** Two main data models will be required:

  * **User Model:**  
    * `username` (String, required, unique)  
    * `email` (String, required, unique)  
    * `password` (String, required)  
  * **Calculation Model:**  
    * `initialInvestment` (Number, required)  
    * `finalReturn` (Number, required)  
    * `roi` (Number, required)  
    * `createdAt` (Date, default: Date.now)  
    * `userId` (ObjectId, ref: 'User') \- To associate the calculation with a user.

#### **2.2. Phase 2: Development & Deployment (Next 1 Hour 45 Minutes)**

This phase will follow a **backend-first** approach.

1. **Backend Development (API):**  
   * **Setup:** Initialize Node.js project, install Express, Mongoose, bcryptjs (for hashing passwords), and JWT (for authentication).  
   * **Database Connection:** Establish a connection to the MongoDB database.  
   * **Models:** Create the `User` and `Calculation` Mongoose models based on the schema defined above.  
   * **API Endpoints:**  
     * `POST /api/auth/register` \- Create a new user.  
     * `POST /api/auth/login` \- Authenticate a user and return a JWT.  
     * `POST /api/calculations` \- (Protected) Save a new calculation for the logged-in user.  
     * `GET /api/calculations` \- (Protected) Fetch all calculations for the logged-in user.  
2. **Frontend Development (UI):**  
   * **Setup:** Initialize React project using Vite. Install `axios` for API requests and `react-router-dom` for navigation.  
   * **Component Structure:**  
     * `CalculatorForm.js`: The main form for inputting investment values.  
     * `ResultsDisplay.js`: A component to show the calculated ROI.  
     * `HistoryPage.js`: A page to display the list of saved calculations.  
     * `LoginPage.js` & `RegisterPage.js`: Forms for user authentication.  
   * **State Management:** Use React's `useState` and `useContext` for managing user authentication state globally.  
   * **API Integration:** Connect the frontend components to the backend API endpoints using `axios`.  
3. **Deployment:**  
   * Push the completed backend code to a GitHub repository and deploy it on Render/Heroku.  
   * Push the completed frontend code to a separate GitHub repository and deploy it on Vercel, connecting it to the live backend API URL.

---

### **3\. Final Expected Output** 

The final submission will consist of a fully deployed and functional application with the following key deliverables and features:

#### **3.1. A Live, Publicly Accessible Application**

* A **Live URL** where the ROI Calculator can be accessed and used.  
* **User Journey:**  
  1. A user can visit the page and immediately use the calculator.  
  2. The user has the option to **register** for an account.  
  3. After registering, the user can **log in**.  
  4. Once logged in, any calculation they perform can be **saved** with a click.  
  5. The user can navigate to a "History" page to see a **chronological list** of their saved calculations.

#### **3.2. A Well-Structured GitHub Repository**

* A **GitHub link** containing two folders: `/frontend` and `/backend`.  
* **Clean Code:** The code will be well-formatted and include comments where necessary.  
* **README.md:** A simple `README.md` file explaining how to run the project locally.

#### 

#### **3.3. Core Functionality Checklist**

* \[✓\] User registration and login with JWT-based authentication.  
* \[✓\] Real-time ROI calculation on the frontend.  
* \[✓\] Functionality to save calculation results to the database for logged-in users.  
* \[✓\] A dedicated page to display the calculation history for the logged-in user.  
* \[✓\] A fully responsive design that works on both desktop and mobile devices.

