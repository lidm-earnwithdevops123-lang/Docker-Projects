Okay bro! Save the following content as `README.md` inside your `employee-management` project folder.

# TechNova Employee Management – React + Node.js Docker Practical

## Project Overview

Build and containerize a full-stack Employee Management application using Docker.

**Technologies:**

- Frontend: React + Vite
- Backend: Node.js + Express
- Frontend Port: `5173`
- Backend Port: `2004`
- Database: Not required

## 1. Project Structure

```
employee-management/
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── Dockerfile
│
└── backend/
    ├── server.js
    ├── package.json
    └── Dockerfile
```

## 2. Create the Project

```
mkdir employee-management
cd employee-management

npm create vite@latest frontend -- --template react

mkdir backend
```

### Frontend Setup

```
cd frontend
npm install
cd ..
```

### Backend Setup

```
cd backend
npm init -y
npm install express cors
cd ..
```

## 3. Frontend Source Code

### frontend/package.json

```
{
  "name": "employee-frontend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0",
    "build": "vite",
    "preview": "vite preview --host 0.0.0.0"
  },
  "dependencies": {
    "@vitejs/plugin-react": "latest",
    "vite": "latest",
    "react": "latest",
    "react-dom": "latest"
  },
  "devDependencies": {}
}
```

After replacing the package file:

```
cd frontend
npm install
```

### frontend/src/App.jsx

```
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

### frontend/src/App.css

```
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

### frontend/src/main.jsx

```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### frontend/index.html

```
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

## 4. Backend Source Code

### backend/package.json

```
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

```
cd backend
npm install
```

### backend/server.js

```
const express = require("express");
const cors = require("cors");

const app = express();
const PORT = 2004;

app.use(cors());
app.use(express.json());

// Temporary employee data
let employees = [
  { id: 1, name: "Arun", role: "Frontend Developer" },
  { id: 2, name: "Priya", role: "Backend Developer" }
];

// Home route
app.get("/", (req, res) => {
  res.send("TechNova Employee Management API is running");
});

// Health check
app.get("/health", (req, res) => {
  res.json({
    status: "OK",
    message: "Backend is healthy"
  });
});

// Get all employees
app.get("/api/employees", (req, res) => {
  res.json(employees);
});

// Add employee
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

// Listen on all network interfaces
app.listen(PORT, "0.0.0.0", () => {
  console.log(`Backend running on port ${PORT}`);
});
```

## 5. Test Without Docker

Start backend in Terminal 1:

```
cd employee-management/backend
npm install
npm start
```

Start frontend in Terminal 2:

```
cd employee-management/frontend
npm install
npm run dev
```

Open:

| Service      | URL                                                                        |
| ------------ | -------------------------------------------------------------------------- |
| Frontend     | [http://localhost:5173](http://localhost:5173)                             |
| Backend      | [http://localhost:2004](http://localhost:2004)                             |
| Health Check | [http://localhost:2004/health](http://localhost:2004/health)               |
| Employee API | [http://localhost:2004/api/employees](http://localhost:2004/api/employees) |

Verify that the application loads employees and allows you to add a new employee.

Stop both servers with `Ctrl + C`.

## 6. Backend Dockerfile

Create `backend/Dockerfile`:

```
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 2004

CMD ["npm", "start"]
```

Create `backend/.dockerignore`:

```
node_modules
npm-debug.log
Dockerfile
.dockerignore
```

## 7. Build and Run Backend Container

```
cd employee-management/backend

docker build -t technova-backend:v1 .

docker run -d \
  --name technova-backend \
  -p 2004:2004 \
  technova-backend:v1
```

Verify:

```
docker ps
docker logs technova-backend
curl http://localhost:2004/health
curl http://localhost:2004/api/employees
```

## 8. Frontend Dockerfile

Create `frontend/Dockerfile`:

```
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

Create `frontend/.dockerignore`:

```
node_modules
dist
npm-debug.log
Dockerfile
.dockerignore
```

## 9. Build and Run Frontend Container

```
cd employee-management/frontend

docker build -t technova-frontend:v1 .

docker run -d \
  --name technova-frontend \
  -p 5173:5173 \
  technova-frontend:v1
```

Open the browser:

```
http://localhost:5173
```

## 10. Verify Both Containers

```
docker ps
```

Expected:

| Container         | Host Port | Container Port |
| ----------------- | --------- | -------------- |
| technova-frontend | 5173      | 5173           |
| technova-backend  | 2004      | 2004           |

Check logs:

```
docker logs technova-frontend
docker logs technova-backend
```

Test API:

```
curl http://localhost:2004/health
curl http://localhost:2004/api/employees
```

Add an employee using curl:

```
curl -X POST http://localhost:2004/api/employees \
  -H "Content-Type: application/json" \
  -d '{"name":"Afril","role":"DevOps Engineer"}'
```

Refresh the frontend and verify the new employee.

## 11. Bonus – Docker Network

Create a network:

```
docker network create technova-network
```

Connect both containers:

```
docker network connect technova-network technova-backend
docker network connect technova-network technova-frontend
```

Inspect:

```
docker network inspect technova-network
```

### Important Networking Concept

- The React application runs in the user's browser.
- The browser accesses the backend through `http://localhost:2004`.
- Containers can communicate directly using the backend container name `technova-backend` and internal port `2004`.
- The host browser cannot normally resolve Docker container names.
- Therefore, keep the browser API URL as `http://localhost:2004` for this practical.

## 12. Troubleshooting

### Backend connection failed

```
docker ps
docker logs technova-backend
curl http://localhost:2004/health
```

### Port already allocated

Check which containers are running:

```
docker ps
```

Stop the container or process using the port, or select another host port.

### Container stopped

```
docker ps -a
docker logs technova-backend
```

Restart:

```
docker start technova-backend
```

### Frontend not loading

```
docker ps
docker logs technova-frontend
```

Confirm that port `5173` is published and Vite is running with `--host 0.0.0.0`.

## 13. Cleanup

Stop containers:

```
docker stop technova-frontend technova-backend
```

Remove containers:

```
docker rm technova-frontend technova-backend
```

Remove images:

```
docker rmi technova-frontend:v1 technova-backend:v1
```

Remove network:

```
docker network rm technova-network
```

## 14. Student Practical Examination

**Company:** TechNova Solutions\
**Application:** Employee Management System\
**Duration:** 30–40 Minutes\
**Total Marks:** 50 + 5 Bonus

| Task                                 | Marks |
| ------------------------------------ | ----- |
| Understand project structure         | 5     |
| Create backend Dockerfile and image  | 15    |
| Create frontend Dockerfile and image | 15    |
| Run and test both containers         | 10    |
| Explain Docker commands and concepts | 5     |
| Docker network (Bonus)               | +5    |

### Submission Requirements

1. Backend Dockerfile.
2. Frontend Dockerfile.
3. Backend and frontend image names.
4. Screenshot showing both running containers.
5. Screenshot of the frontend application.
6. Backend health-check output.
7. Demonstration of adding an employee.

### Concepts Students Must Know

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

Provide the React and Node.js source code to students before the practical. During the exam, ask students to create Dockerfiles, build images, run containers, test the application, and troubleshoot errors.

**Important:** The backend stores employee records in temporary memory. New records disappear when the backend restarts. This is intentional because database persistence is outside the scope of this introductory Docker practical.

Bro, copy this content into a file named `README.md` in your project root. Then run:

```bash
cd employee-management
code README.md
```

Save the file and commit it to GitHub along with your project.
