# FullStackApp: Code Challenge

A full-stack coding challenge generator built with React (frontend) and FastAPI (backend). Users can sign in, generate coding challenges of varying difficulty, and view their challenge history. Challenge generation is powered by OpenAI.

## Features

- User authentication via Clerk
- Generate coding challenges (Easy, Medium, Hard)
- Daily quota system for challenge generation
- View history of generated challenges
- Explanations for each challenge
- Responsive UI with React + Vite
- Backend powered by FastAPI, SQLAlchemy, and OpenAI

## Project Structure

```
FullStackApp/
│
├── backend/         # FastAPI backend
│   ├── src/
│   │   ├── ai_generator.py
│   │   ├── app.py
│   │   ├── database/
│   │   ├── routes/
│   │   └── utils.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── server.py
│
├── frontend/        # React frontend (Vite)
│   ├── src/
│   │   ├── App.jsx
│   │   ├── challenge/
│   │   ├── history/
│   │   ├── layout/
│   │   ├── auth/
│   │   └── utils/
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
│
├── docker-compose.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Docker & Docker Compose
- OpenAI API key
- Clerk API keys

### Environment Variables

Set the following in `backend/src/.env`:

```
OPENAI_API_KEY=your-openai-key
CLERK_SECRET_KEY=your-clerk-secret
JWT_KEY=your-jwt-public-key
CLERK_WEBHOOK_SECRET=your-clerk-webhook-secret
```

Set the following in `frontend/.env`:

```
VITE_CLERK_PUBLISHABLE_KEY=your-clerk-publishable-key
```

### Running Locally with Docker Compose

From the project root:

```sh
docker-compose up --build
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend API: [http://localhost:8000](http://localhost:8000)

### Development

#### Frontend

```sh
cd frontend
npm install
npm run dev
```

#### Backend

```sh
cd backend
pip install -r requirements.txt
python server.py
```

## License

MIT
