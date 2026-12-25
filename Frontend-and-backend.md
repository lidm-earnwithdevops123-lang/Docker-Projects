# TechNova Employee Management – Docker Practical

## Project Overview

Build an Employee Management application using React and Node.js. The application will be used for Docker containerization practice.

**Technologies:**
- Frontend: React + Vite
- Backend: Node.js + Express
- Frontend Port: `5173`
- Backend Port: `2004`

---

# PART 1 – FRONTEND (React + Vite)

## 1. Frontend Setup

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
```

## 2. Frontend Folder Structure

```text
frontend/
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
└── package.json
```

## 3. Frontend – App.jsx

```jsx
import { useEffect, useState } from "react";
import "./App.css";

const API_URL = import.meta.env.VITE_API_URL || "http://localhost:2004";

function App() {
  const [employees, setEmployees] = useState([]);
  const [name, setName] = useState("");
  const [role, setRole] = useState("");
  const [message, setMessage] = useState("Connecting to backend...");

  const fetchEmployees = async () => {
    try {
      const response = await fetch(`${API_URL}/api/employees`);
      if (!response.ok) throw new Error("Backend request failed");

      const data = await response.json();
      setEmployees(data);
      setMessage("Backend connected successfully");
    } catch (error) {
      setMessage("Backend connection failed. Check your API URL.");
    }
  };

  useEffect(() => {
    fetchEmployees();
  }, []);

  const addEmployee = async (e) => {
    e.preventDefault();

    if (!name.trim() || !role.trim()) {
      alert("Please enter employee name and role");
      return;
    }

    try {
      const response = await fetch(`${API_URL}/api/employees`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ name, role })
      });

      if (!response.ok) throw new Error("Unable to add employee");

      setName("");
      setRole("");
      fetchEmployees();
    } catch (error) {
      alert("Could not add employee. Check backend connection.");
    }
  };

  return (
    <div className="container">
      <header>
        <h1>TechNova Employee Management</h1>
        <p>Docker Practical Application</p>
      </header>

      <div className="status">{message}</div>

      <form onSubmit={addEmployee}>
        <h2>Add Employee</h2>

        <input
          type="text"
          placeholder="Employee name"
          value={name}
          onChange={(e) => setName(e.target.value)}
        />

        <input
          type="text"
          placeholder="Employee role"
          value={role}
          onChange={(e) => setRole(e.target.value)}
        />

        <button type="submit">Add Employee</button>
      </form>

      <section>
        <h2>Employee List</h2>

        {employees.length === 0 ? (
          <p>No employees found.</p>
        ) : (
          employees.map((employee) => (
            <div className="employee" key={employee.id}>
              <strong>{employee.name}</strong>
              <span>{employee.role}</span>
            </div>
          ))
        )}
      </section>
    </div>
  );
}

export default App;
```

## 4. Frontend – App.css

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f1f5f9;
}

.container {
  width: 90%;
  max-width: 700px;
  margin: 40px auto;
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px #00000015;
}

header {
  text-align: center;
  margin-bottom: 25px;
}

header h1 {
  color: #1d4ed8;
}

.status {
  background: #dbeafe;
  padding: 12px;
  border-radius: 6px;
  margin-bottom: 20px;
}

form {
  display: grid;
  gap: 12px;
  margin-bottom: 30px;
}

input {
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
}

button {
  padding: 12px;
  border: none;
  border-radius: 6px;
  color: white;
  background: #2563eb;
  cursor: pointer;
}

.employee {
  display: flex;
  justify-content: space-between;
  padding: 14px;
  margin: 10px 0;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
}
```

## 5. Frontend – main.jsx

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 6. Frontend – index.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>TechNova Employee Management</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

# PART 2 – BACKEND (Node.js + Express)

## 1. Backend Setup

```bash
mkdir backend
cd backend
npm init -y
npm install express cors
```

## 2. Backend Folder Structure

```text
backend/
├── server.js
└── package.json
```

## 3. Backend – package.json

```json
{
  "name": "employee-backend",
  "version": "1.0.0",
  "description": "TechNova Employee Management API",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^5.1.0"
  }
}
```

Install dependencies:

```bash
npm install
```

## 4. Backend – server.js

```javascript
const express = require("express");
const cors = require("cors");

const app = express();
const PORT = 2004;

app.use(cors());
app.use(express.json());

let employees = [
  { id: 1, name: "Arun", role: "Frontend Developer" },
  { id: 2, name: "Priya", role: "Backend Developer" }
];

app.get("/", (req, res) => {
  res.send("TechNova Employee Management API is running");
});

app.get("/health", (req, res) => {
  res.json({
    status: "OK",
    message: "Backend is healthy"
  });
});

app.get("/api/employees", (req, res) => {
  res.json(employees);
});

app.post("/api/employees", (req, res) => {
  const { name, role } = req.body;

  if (!name || !role) {
    return res.status(400).json({
      message: "Employee name and role are required"
    });
  }

  const newEmployee = {
    id: Date.now(),
    name,
    role
  };

  employees.push(newEmployee);

  res.status(201).json({
    message: "Employee added successfully",
    employee: newEmployee
  });
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Backend running on port ${PORT}`);
});
```

---

# PART 3 – RUN AND TEST THE APPLICATION

## 1. Start Backend

```bash
cd backend
npm install
npm start
```

## 2. Start Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## 3. Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:2004 |
| Health Check | http://localhost:2004/health |
| Employee API | http://localhost:2004/api/employees |

Verify that:
- The frontend loads successfully.
- Employee details are displayed.
- A new employee can be added.
- The backend API responds successfully.

Stop both servers using `Ctrl + C` before beginning the Docker practical.

---

# PART 4 – DOCKER PRACTICAL REQUIREMENTS

**Company:** TechNova Solutions  
**Application:** Employee Management System  
**Duration:** 30–40 Minutes  
**Total Marks:** 50 + 5 Bonus

Students must use the supplied frontend and backend source code to complete the following tasks.

| Task | Marks |
|---|---:|
| Understand the project structure | 5 |
| Create backend Dockerfile and build image | 15 |
| Create frontend Dockerfile and build image | 15 |
| Run and test both containers | 10 |
| Explain Docker commands and concepts | 5 |
| Docker network (Bonus) | +5 |

## Student Tasks

1. Create a Dockerfile for the backend.
2. Build the backend Docker image.
3. Create a Dockerfile for the frontend.
4. Build the frontend Docker image.
5. Run both containers independently.
6. Configure appropriate port mapping.
7. Verify that both containers are running.
8. Test frontend-to-backend communication.
9. Check container logs.
10. Create a Docker network (bonus).

## Submission Requirements

- Backend Dockerfile.
- Frontend Dockerfile.
- Backend image name.
- Frontend image name.
- Screenshot of running containers.
- Screenshot of the frontend application.
- Backend health-check output.
- Demonstration of adding an employee.

## Concepts Students Must Know

1. What is Docker?
2. What is a Docker image?
3. What is a Docker container?
4. What is a Dockerfile?
5. Difference between `RUN` and `CMD`.
6. Difference between `COPY` and `ADD`.
7. What is `WORKDIR`?
8. What is `EXPOSE`?
9. What is port mapping?
10. Why does the backend listen on `0.0.0.0`?
11. What is a Docker network?
12. How do containers communicate?

---

## Trainer Note

Provide the frontend and backend source code to students before the practical. Students must independently create Dockerfiles, build images, run containers, and troubleshoot errors.

**Note:** The backend stores employee details temporarily in memory. Newly added employees disappear when the backend restarts. A database is not required for this practical.
