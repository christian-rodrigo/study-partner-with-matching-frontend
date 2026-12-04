# Study Partner Frontend

A React + TypeScript + Vite frontend connected to a Spring Boot backend.

## Features

- Login and registration
- Discover learning partners
- Real-time chat using WebSocket and STOMP
- Automatic conversation list updates
- Browse learning places
- User profile
- Support for different matching strategies

## Local development

```bash
npm install
npm run dev
```

The Vite development server runs on `http://localhost:5173`.

Start the Spring Boot backend on port `8080`.

## Running with Docker

### Prerequisites

- Docker
- Running backend and PostgreSQL containers

### Build the frontend image

```bash
docker build -f dockerfile -t lernpartner-frontend .
```

### Create and start the container

```bash
docker run -d --name lernpartner-frontend -p 5173:80 lernpartner-frontend
```

### Access the application

http://127.0.0.1:5173

### Stop the container

```bash
docker stop lernpartner-frontend
```

### Restart the container

```bash
docker start lernpartner-frontend
```

### Rebuild after code changes

```bash
docker rm -f lernpartner-frontend
docker build -f dockerfile -t lernpartner-frontend .
docker run -d --name lernpartner-frontend -p 5173:80 lernpartner-frontend
```

## Backend communication

- REST API: `http://127.0.0.1:8080`
- WebSocket endpoint: `ws://127.0.0.1:8080/ws`
- Authentication: JWT

REST is used for loading and managing application data. WebSocket is used for real-time messaging and conversation list notifications.