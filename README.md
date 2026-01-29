# Cinema Review Platform — Fullstack DevOps Project

## Project Overview

This project is a cinema review platform that allows users to explore movies, share opinions, manage watchlists, and interact with film-related content.

It is a full-stack web application built with:

React (Frontend)
Flask (Backend)
SQLite / SQLAlchemy (Database)
TMDB API (Movie data)
Swagger (Flasgger) (API documentation)
Cypress (Frontend testing)
GitHub Actions (CI pipeline)

## Frontend Setup (React)
### 1. Install dependencies
cd client
npm install

### 2. Install extra packages (Optional)
npm install react-toastify react-icons swagger-ui-react react-big-calendar

### 3. Start the frontend
npm start


## Backend Setup (Flask)
### 1. Check Python version
python3 --version

### 2. Go to backend folder
cd back-end

### 3. Create & activate a virtual environment
python3 -m venv mon_env
source mon_env/bin/activate   # macOS / Linux
mon_env\Scripts\activate # Windows:

### 4. Install backend dependencies
pip install -r requirements.txt

### 5. Install & run Redis (if required)
#macbook
brew install redis
brew services start redis

### 6. Run the backend server
python3 app.py

## Frontend Testing (Cypress)
We use Cypress for unit and end-to-end tests.
Run Cypress:
cd client
./node_modules/.bin/cypress open****






