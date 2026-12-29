# Cloud Cost Observability & Optimization Hub (CCOH)

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://cloud-cost-optimization-hub.vercel.app/)
[![GitHub contributors](https://img.shields.io/github/contributors/github.com/Stergo-dev/Cloud-costimizor)](https://github.com/github.com/Stergo-dev/Cloud-costimizor/graphs/contributors)
[![First Contributions](https://img.shields.io/badge/first--contributions-welcome-brightgreen)](CONTRIBUTING.md)

**Stop cloud cost surprises. One dashboard for AWS, GCP, and Azure.**

## ✨ Features (v0.1)

- ✅ Multi-cloud ready architecture
- ✅ User authentication (register/login)
- ✅ Professional dashboard UI
- ✅ Mock cost data to demo the platform
- ✅ Docker Compose one-command setup
- ✅ Ready for real AWS/GCP/Azure integration

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/Stergo-dev/Cloud-costimizor.git
cd Cloud-costimizor

# Copy environment variables
cp .env.example .env

# Start everything (database, backend, frontend)
make up

# Wait 30 seconds for services to initialize
# Then open http://localhost:3000


Default credentials (first-time setup):

Go to /register and create an account

Log in at /login

View the dashboard with sample data

🏗️ Architecture
This is a full-stack application with:

Backend: Go 1.21+ with Gin framework

Database: PostgreSQL 15 + TimescaleDB for time-series

Queue: Redis (for background jobs)

Frontend: Next.js 14 + TypeScript + Tailwind CSS

Deployment: Docker Compose (dev) + Helm chart (prod)

📁 Project Structure
text
backend/     - Go API server
frontend/    - Next.js application
docker-compose.yml - Local development environment
Makefile     - Common development commands

🔧 Development Commands
Command	Description
make dev-deps	Start only Postgres & Redis
make up	Start all services
make down	Stop all services
make logs	View container logs
make test	Run all tests


📄 License
Apache 2.0
