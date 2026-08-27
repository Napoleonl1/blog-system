# Blog System

A modern code-driven blog platform with Go backend and Next.js frontend.

## Features

- 📝 Article Management (Create, Read, Update, Delete)
- 💬 Comment System with nested replies
- 🔍 Full-text Search functionality
- 📂 Category Organization
- 🏷️ Tags support
- 📊 Analytics
- 🔐 Admin Dashboard

## Technology Stack

### Backend
- **Language**: Go 1.21+
- **Database**: PostgreSQL
- **API Framework**: Gin
- **Search**: Elasticsearch (optional)

### Frontend
- **Framework**: Next.js 14+
- **Styling**: Tailwind CSS
- **State Management**: React Context/Redux
- **UI Components**: shadcn/ui

## Project Structure

```
blog-system/
├── backend/          # Go backend API
├── frontend/         # Next.js frontend
├── docker-compose.yml
└── README.md
```

## Quick Start

### Prerequisites
- Go 1.21+
- Node.js 18+
- PostgreSQL 14+
- Docker & Docker Compose (optional)

### Development

1. **Clone and setup**
   ```bash
   git clone https://github.com/Napoleonl1/blog-system.git
   cd blog-system
   ```

2. **Backend Setup**
   ```bash
   cd backend
   go mod download
   cp .env.example .env
   go run main.go
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   cp .env.local.example .env.local
   npm run dev
   ```

## API Documentation

API docs available at `http://localhost:8080/swagger`

## License

MIT
