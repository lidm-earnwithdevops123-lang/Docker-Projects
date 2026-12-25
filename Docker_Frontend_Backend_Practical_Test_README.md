# Docker Practical Mock Test -- Frontend & Backend Containerization

**Company:** TechNova Solutions\
**Duration:** 30--40 minutes\
**Total Marks:** 50 (+5 bonus)\
**Difficulty:** Beginner--Intermediate\
**Mode:** Individual practical examination

**Concepts:** Docker, Dockerfile, Images, Containers, Ports,
`.dockerignore`, Environment Variables, Logs, Container Networking and
Troubleshooting.

------------------------------------------------------------------------

## 1. Company Scenario

TechNova Solutions has an Employee Management application with two
parts:

-   **Frontend:** React + Vite application supplied by the trainer.
-   **Backend:** Node.js + Express API supplied by the trainer.

The application currently runs directly on a developer's computer. The
company wants both applications to run inside separate Docker
containers.

You are assigned as a Junior DevOps Engineer. Your job is to
containerize the existing source code. **Do not rewrite the
application.**

### Your responsibilities

1.  Inspect the supplied frontend and backend code.
2.  Create a separate `Dockerfile` for each application.
3.  Build two Docker images.
4.  Run two containers.
5.  Verify that both applications work.

## 2. Time and Marks

  Section                                               Time    Marks
  --------------------------------------------- ------------ --------
  Inspect project and identify ports/commands          5 min        5
  Backend Dockerfile and container                    10 min       15
  Frontend Dockerfile and container                   10 min       15
  Testing and troubleshooting                         10 min       10
  Explanation and cleanup                              5 min        5
  **Total**                                       **40 min**   **50**

For a 30-minute examination, the trainer may make the bonus task and
oral evaluation optional.

## 3. Starter Project

The trainer will provide the frontend and backend source code in this
structure:

``` text
employee-management/
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── src/
│   ├── public/
│   └── ...
└── backend/
    ├── package.json
    ├── package-lock.json
    ├── server.js
    └── ...
```

Before starting, inspect:

-   `frontend/package.json` -- identify the framework and start command.
-   `backend/package.json` -- identify the start command.
-   The port used by each application.
-   Any environment variables required by the application.

**Trainer preparation:** Provide working source code and dependency lock
files. The frontend development server and backend server must listen on
`0.0.0.0` inside their containers. Tell students the expected ports. If
the frontend calls the backend, provide the expected API URL
configuration method.

------------------------------------------------------------------------

## 4. Task 1 -- Project Inspection (5 Marks)

**Scenario:** Before containerizing an application, a DevOps Engineer
must understand how it runs.

### Requirements

1.  Open the frontend directory.
2.  Identify the frontend framework.
3.  Find the frontend start command in `package.json`.
4.  Open the backend directory.
5.  Identify the backend start command.
6.  Identify both application ports.

**Expected Result:** Explain how to start both applications without
Docker.

## 5. Task 2 -- Backend Dockerfile (15 Marks)

**Scenario:** The company wants to run its backend API inside a Docker
container.

### Requirements

1.  Navigate to the `backend` directory.
2.  Create a file named `Dockerfile`.
3.  Select an appropriate Node.js base image.
4.  Set a working directory inside the container.
5.  Copy dependency files.
6.  Install the required dependencies.
7.  Copy the remaining backend source code.
8.  Configure the application to listen on `0.0.0.0` and its required
    port.
9.  Configure the correct startup command.
10. Build an image named `technova-backend`.
11. Run a container named `technova-backend-container`.
12. Map the backend container port to an available host port.

**Expected Result:** The backend container starts successfully, and its
API responds on the mapped host port.

### Verification

-   Check whether the container is running.
-   View the container logs.
-   Access the API using a browser, API client or `curl`.

## 6. Task 3 -- Frontend Dockerfile (15 Marks)

**Scenario:** The company wants to run its frontend application inside a
separate Docker container.

### Requirements

1.  Navigate to the `frontend` directory.
2.  Create a file named `Dockerfile`.
3.  Select an appropriate Node.js base image.
4.  Set a working directory.
5.  Copy dependency files.
6.  Install the required dependencies.
7.  Copy the frontend source code.
8.  Configure the frontend server to listen on `0.0.0.0`.
9.  Configure the correct startup command for the supplied project.
10. Build an image named `technova-frontend`.
11. Run a container named `technova-frontend-container`.
12. Map the frontend container port to an available host port.

**Expected Result:** The frontend application is accessible from the
host browser.

## 7. Task 4 -- Testing and Troubleshooting (10 Marks)

**Scenario:** The Team Lead wants to verify that both containers are
running correctly.

### Requirements

1.  Display all running containers.
2.  Display all containers, including stopped containers.
3.  Verify the frontend in a browser.
4.  Verify the backend API.
5.  View the backend container logs.
6.  View the frontend container logs.
7.  Inspect the port mappings.
8.  If a container fails, identify and correct the error.
9.  Restart a stopped container.
10. Confirm that both applications are running.

**Expected Result:** Both frontend and backend containers run
successfully.

## 8. Bonus Task -- Docker Network (5 Marks)

**Scenario:** The company wants both containers connected to a custom
Docker network.

### Requirements

1.  Create a Docker network named `technova-network`.
2.  Connect the backend container to this network.
3.  Connect the frontend container to this network.
4.  Inspect the network.
5.  Explain how containers on the same user-defined bridge network
    communicate.

**Expected Result:** Both containers are connected to the same custom
network.

**Important:** Container-to-container communication uses the backend
container name and its internal listening port. A browser on the host
cannot automatically resolve a Docker container name. Configure the
frontend's browser-side API URL appropriately for the test environment.

------------------------------------------------------------------------

## 9. Docker Commands Within the Examination Scope

Students should know when and why to use these commands.

  Command                    Purpose
  -------------------------- ----------------------------------------------
  `docker --version`         Check Docker version
  `docker images`            List images
  `docker ps`                List running containers
  `docker ps -a`             List all containers
  `docker build`             Build an image
  `docker run`               Create and start a container
  `docker logs`              View container logs
  `docker exec`              Execute a command inside a running container
  `docker stop`              Stop a container
  `docker start`             Start a stopped container
  `docker restart`           Restart a container
  `docker rm`                Remove a container
  `docker rmi`               Remove an image
  `docker inspect`           Inspect container or image details
  `docker port`              Display container port mappings
  `docker network create`    Create a Docker network
  `docker network connect`   Connect a container to a network
  `docker network inspect`   Inspect a Docker network

## 10. Concepts Students Must Understand

Be prepared to explain:

1.  What is Docker?
2.  What is a Docker image?
3.  What is a Docker container?
4.  What is the difference between an image and a container?
5.  What is a Dockerfile?
6.  What is the purpose of `FROM`?
7.  What is the purpose of `WORKDIR`?
8.  What is the difference between `COPY` and `ADD`?
9.  What is the purpose of `RUN`?
10. What is the purpose of `CMD`?
11. What is the difference between `RUN` and `CMD`?
12. What is the purpose of `EXPOSE`?
13. What is port mapping?
14. Why should an application listen on `0.0.0.0` inside a container?
15. What is `.dockerignore` and why is it useful?

## 11. Submission Requirements

Students must submit:

-   Frontend `Dockerfile`.
-   Backend `Dockerfile`.
-   Frontend image build evidence.
-   Backend image build evidence.
-   Running containers screenshot.
-   Frontend browser screenshot.
-   Backend API response screenshot.
-   Container logs screenshot.
-   Docker network screenshot, if the bonus task is attempted.

## 12. Evaluation

  Evaluation Criteria                Marks
  ------------------------------- --------
  Project inspection                     5
  Backend Dockerfile and image          10
  Backend container execution            5
  Frontend Dockerfile and image         10
  Frontend container execution           5
  Testing and troubleshooting           10
  Explanation and cleanup                5
  **Practical Total**               **50**
  Bonus: Docker network              **5**
  **Maximum**                       **55**

## 13. Examination Rules

1.  Use the frontend and backend source code supplied by the trainer.
2.  Do not modify application business logic unless required to make the
    server listen on the container interface.
3.  Create separate Dockerfiles for frontend and backend.
4.  Use meaningful image and container names.
5.  Do not use an existing prebuilt application image instead of
    building your own.
6.  Explain the important Dockerfile instructions.
7.  Verify both applications before submitting.
8.  Clean up containers and images after the trainer has evaluated the
    work.

------------------------------------------------------------------------

## Trainer Notes

-   Recommended stack: **React + Vite frontend** and **Node.js + Express
    backend**.
-   Provide working source code, dependency lock files and the expected
    ports.
-   Ensure the backend has a simple health endpoint, such as `/health`,
    so students can verify it.
-   If the frontend calls the backend, provide the expected API URL
    configuration method. Do not assume `localhost` inside one container
    refers to another container.
-   For a 30-minute test, make the Docker network bonus optional and
    shorten the oral evaluation.
-   Do not distribute completed Dockerfiles or solutions before the
    examination.

**End of Practical Examination**
