# Task App - Simple Docker Compose Application

## Project Structure

```
TaskApp/
├── backend/                          # Java Spring Boot Backend
│   ├── src/
│   │   └── main/
│   │       ├── java/com/task/
│   │       │   ├── TaskAppApplication.java
│   │       │   ├── model/Task.java
│   │       │   ├── repository/TaskRepository.java
│   │       │   └── controller/TaskController.java
│   │       └── resources/
│   │           └── application.properties
│   ├── pom.xml
│   └── Dockerfile
├── frontend/                         # Nginx Frontend
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── Dockerfile
├── mysql/                            # MySQL Database
│   └── init.sql
└── docker-compose.yaml

```

## Architecture

- **Frontend Layer**: Nginx serving HTML/CSS/JS (Port 80)
- **Backend Layer**: Java Spring Boot REST API (Port 8080)
- **Database Layer**: MySQL (Port 3306)

## Quick Start

### Prerequisites
- Docker
- Docker Compose

### Run the Application

```bash
# Navigate to TaskApp directory
cd /home/labuser/TaskApp

# Build and start all services
docker-compose up --build

# Or run in detached mode
docker-compose up -d --build
```

### Access the Application

- **Frontend**: http://localhost
- **Backend API**: http://localhost:8080/api/tasks
- **MySQL**: localhost:3306

## API Endpoints

- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/{id}` - Get task by ID
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task

## Features

- ✅ Simple and clean UI
- ✅ Add new tasks with title and description
- ✅ Mark tasks as complete
- ✅ Delete tasks
- ✅ Persistent database storage
- ✅ REST API backend
- ✅ Docker containerization

## Stopping the Application

```bash
# Stop containers
docker-compose down

# Stop and remove all data
docker-compose down -v
```

## Troubleshooting

### Backend can't connect to MySQL
```bash
# Check MySQL is running
docker-compose ps

# Check logs
docker-compose logs mysql
docker-compose logs backend
```

### Frontend can't reach backend
- Ensure backend is running: `docker-compose logs backend`
- Check backend health: `curl http://localhost:8080/api/tasks/health/check`

### Rebuild and restart
```bash
docker-compose down
docker-compose up --build
```
