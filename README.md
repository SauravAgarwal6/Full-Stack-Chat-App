# 💬 Real-Time Private Chat Application

A full-stack, real-time chat application built with the MERN stack (MongoDB, Express.js, React, Node.js) and Socket.IO. This project allows users to sign up, log in, select other users, and engage in private, real-time conversations.

**Live Demo:** **[https://full-stack-chat-app-ztvs.onrender.com/](https://full-stack-chat-app-ztvs.onrender.com/)**

---

### ## 📸 Application Preview

<img width="1919" height="905" alt="image" src="https://github.com/user-attachments/assets/1bd6e125-51e9-4e0d-8c07-6d5105b37662" />
<img width="1919" height="896" alt="image" src="https://github.com/user-attachments/assets/7d9dac45-39de-4b5c-9f67-86f307a8bf09" />
<img width="1892" height="910" alt="image" src="https://github.com/user-attachments/assets/cd5aef79-4abb-4d4c-b66f-10842911caa5" />
<img width="1896" height="883" alt="image" src="https://github.com/user-attachments/assets/2bda28a3-62a9-40d3-af05-4dcae4c438ff" />

---

### ## ✨ Key Features

-   **User Authentication:** Secure user registration and login system using JWT (JSON Web Tokens).
-   **Real-Time Messaging:** Instant message delivery and reception powered by WebSockets (Socket.IO).
-   **User Presence:** See which users are currently online or offline.
-   **Private Conversations:** Users can select any other registered user from a sidebar to start a private chat.
-   **Responsive Design:** A clean and intuitive user interface that works seamlessly on different screen sizes.
-    **Image Sharing:** Securely upload and share images within conversations, with storage managed via Cloudinary.

---

### ## 🛠️ Tech Stack

-   **Frontend:** React, Tailwind CSS, Zustand (for state management)
-   **Backend:** Node.js, Express.js
-   **Database:** MongoDB Atlas
-   **Real-Time Communication:** Socket.IO
-   **Authentication:** JWT & bcryptjs

---

### ## 🚀 How To Run Locally

To get a local copy up and running, follow these simple steps.

**Prerequisites:**
* Node.js installed
* npm or yarn installed
* MongoDB URI

**Installation:**

1.  Clone the repo
    ```sh
    git clone [https://github.com/SauravAgarwal6/Full-Stack-Chat-App.git](https://github.com/SauravAgarwal6/Full-Stack-Chat-App.git)
    ```
2.  Install NPM packages for the backend
    ```sh
    cd backend
    npm install
    ```
3.  Install NPM packages for the frontend
    ```sh
    cd ../frontend
    npm install
    ```
4.  Create a `.env` file in the `backend` folder and add your variables
    ```
    PORT=...
    MONGO_DB_URI=...
    JWT_SECRET=...
    CLOUDINARY_CLOUD_NAME=...
    CLOUDINARY_API_KEY=...
    CLOUDINARY_API_SECRET=...
    NODE_ENV=development
    ```
5.  Start the backend server
    ```sh
    // from the backend directory
    npm run dev
    ```
6.  Start the frontend client
    ```sh
    // from the frontend directory
    npm run dev
    ```
