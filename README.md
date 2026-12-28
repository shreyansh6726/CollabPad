# CollabPad 🚀

CollabPad is a modern, real-time, infinite digital whiteboard designed for distributed teams to visually brainstorm, map workflows, and collaborate instantly. Say goodbye to fragmented feedback and static screenshots.

---

## 🛠️ Tech Stack

### Frontend
- **React (v19)**: Built with dynamic page routing and interactive states.
- **Vanilla CSS**: Styled with a vibrant, modern dark-mode aesthetic utilizing glassmorphism and subtle micro-animations.

### Backend
- **Spring Boot (v3.3.x)** & **Java 21/24**: Restful API backend architecture.
- **Spring Security 6 & BCrypt**: Robust authentication flow with secure password hashing.
- **MongoDB**: Used for persistence of user details and workspaces.
- **spring-dotenv**: Loads database credentials and connection strings from the backend `.env` file.

---

## 📁 Project Structure

```text
CollabPad/
├── frontend/               # React client application
│   ├── src/
│   │   ├── App.js          # Core routing, Auth, & Canvas views
│   │   ├── App.css         # Component & custom canvas styling
│   │   └── index.css       # Core design system tokens and fonts
│   └── package.json
└── backend/                # Spring Boot REST API
    ├── src/main/java/com/collabpad/backend/
    │   ├── config/         # Security Config (CORS & OPTIONS routes)
    │   ├── controller/     # AuthController & GlobalExceptionHandler
    │   ├── dto/            # Request/Response Transfer Objects
    │   ├── model/          # MongoDB User Document
    │   └── repository/     # MongoRepository interface
    ├── src/main/resources/ # application.properties
    ├── .env                # MongoDB Connection URI properties
    └── pom.xml
```

Both `frontend/` and `backend/` include an `.env.example` template for their local configuration.

---

## 🚀 Getting Started

### 1. Prerequisites
- **Java Development Kit (JDK) 17 or higher** (JDK 21/24 recommended)
- **Node.js** (v18+)
- **MongoDB** running locally or an Atlas connection URI

---

### 2. Running the Backend

1. Navigate to the `backend` folder:
   ```bash
   cd backend
   ```
2. Create the backend `.env` file from the example in the `backend/` directory:
   - **Windows (PowerShell)**:
     ```powershell
     Copy-Item .env.example .env
     ```
   - **Linux / macOS**:
     ```bash
     cp .env.example .env
     ```
   Update `MONGODB_URI` in `.env` if you use a different MongoDB instance:
   ```env
   MONGODB_URI=mongodb://localhost:27017/collabpad
   ```
3. Run the Spring Boot application using the provided Maven wrapper:
   - **Windows (PowerShell)**:
     ```powershell
     .\maven\bin\mvn spring-boot:run
     ```
   - **Linux / macOS**:
     ```bash
     mvn spring-boot:run
     ```

The server will start on `http://localhost:8080`.

---

### 3. Running the Frontend

1. Navigate to the `frontend` folder:
   ```bash
   cd ../frontend
   ```
2. Create the frontend `.env` file from the example in the `frontend/` directory:
   - **Windows (PowerShell)**:
     ```powershell
     Copy-Item .env.example .env
     ```
   - **Linux / macOS**:
     ```bash
     cp .env.example .env
     ```
   Set `REACT_APP_API_BASE_URL` to your backend authentication API URL if it differs from `http://localhost:8080/api/auth`.
3. Install the node modules:
   ```bash
   npm install
   ```
4. Launch the development server:
   ```bash
   npm start
   ```

Open `http://localhost:3000` in your browser to view the application.
