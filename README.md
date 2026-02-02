# WorkLog Payment Dashboard

A fullstack admin dashboard for managing freelancer worklogs and processing payments. Built with FastAPI, Next.js, and PostgreSQL.

## 🚀 Quick Start

To start development, simply run:

```bash
docker compose up
```

This will start all required services including:
- **Frontend**: http://localhost:5173
- **API Documentation**: http://localhost:8000/docs
- **Backend API**: http://localhost:8000

## 📋 Features

- **Worklog Dashboard**: View all worklogs with earnings per task
- **Time Entry Details**: Drill down into individual time entries for each worklog
- **Date Range Filtering**: Filter worklogs eligible for payment by date range
- **Payment Review**: Review selection before confirming payment
- **Exclusion Controls**: Exclude specific worklogs or freelancers from payment batches
- **Payment Processing**: Process payments with full audit trail

## 🛠 Technology Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3.11, FastAPI, SQLModel, Pydantic |
| Database | PostgreSQL 15 |
| Frontend | Next.js 14, React, TypeScript |
| Infrastructure | Docker, Docker Compose |

## 📁 Project Structure

```
├── backend/                 # FastAPI application
│   ├── app/
│   │   ├── main.py         # Application entry point
│   │   ├── config.py       # Configuration
│   │   ├── database.py     # Database connection
│   │   ├── models/         # SQLModel models
│   │   └── routers/        # API endpoints
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/               # Next.js application
│   ├── src/
│   │   ├── app/           # App router pages
│   │   ├── components/    # React components
│   │   ├── lib/           # Utilities and API client
│   │   └── types/         # TypeScript types
│   ├── package.json
│   └── Dockerfile
├── screenshots/           # UI screenshots for submission
├── docker-compose.yml     # Container orchestration
├── init.sql              # Database initialization
└── README.md
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/worklogs` | List all worklogs with earnings |
| GET | `/api/worklogs/{id}` | Get worklog with time entries |
| GET | `/api/freelancers` | List all freelancers |
| POST | `/api/payments/preview` | Preview payment batch |
| POST | `/api/payments/process` | Process payment batch |
| GET | `/api/payments/batches` | List payment batches |
| GET | `/api/payments/batches/{id}` | Get payment batch details |

## 🧪 Testing

### API Testing
Navigate to http://localhost:8000/docs to access the Swagger UI and test API endpoints.

### Frontend Testing
The frontend runs at http://localhost:5173 with hot-reload enabled.

## 📸 Screenshots

Screenshots of all relevant screens are available in the `screenshots/` folder.

## 👤 Author

Built as part of the genieX Fullstack Assessment.
