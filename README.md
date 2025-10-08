# Farm Management System

A full-stack farm management application built with FastAPI, Next.js, Tailwind CSS, and MongoDB.

## Project Structure

```
farm/
├── backend/              # FastAPI backend
│   ├── app/
│   │   ├── api/         # API routes
│   │   │   └── v1/
│   │   │       └── endpoints/
│   │   ├── core/        # Core configurations
│   │   ├── db/          # Database connections
│   │   ├── models/      # Database models
│   │   ├── schemas/     # Pydantic schemas
│   │   └── main.py      # FastAPI application
│   ├── tests/           # Backend tests
│   └── requirements.txt # Python dependencies
│
└── frontend/            # Next.js frontend
    ├── src/
    │   ├── app/        # Next.js app directory
    │   ├── components/ # React components
    │   ├── lib/        # Utilities and API client
    │   └── types/      # TypeScript types
    └── public/         # Static files
```

## Setup Instructions

### Backend Setup

1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Create virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create .env file from example:
   ```bash
   cp .env.example .env
   ```

5. Update .env with your MongoDB connection string

6. Run the server:
   ```bash
   uvicorn app.main:app --reload
   ```

Backend will be available at: http://localhost:8000

### Frontend Setup

1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create .env.local file from example:
   ```bash
   cp .env.example .env.local
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

Frontend will be available at: http://localhost:3000

## Tech Stack

- **Backend**: FastAPI, Motor (MongoDB async driver), Pydantic
- **Frontend**: Next.js 14, React 18, TypeScript, Tailwind CSS
- **Database**: MongoDB
- **API Communication**: Axios

## Development

- Backend API documentation: http://localhost:8000/docs
- Frontend development: http://localhost:3000
