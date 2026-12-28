# TaskMate AI

A web-based task management app with an AI assistant. A manager assigns tasks, and employees track and update them.

**Live app:** https://vinitha.pythonanywhere.com

## Screenshots

### Main page
![Main page](screenshots/home.png)

### Manager login
![Manager login](screenshots/manager-login.png)

### Employee login
![Employee login](screenshots/employee-login.png)

### AI chatbot
![AI chatbot](screenshots/chatbot.png)

## Features
## Demo login

| Role | Username | Password |
|---|---|---|
| Manager | manager | YOUR_PASSWORD |
| Employee | priya | YOUR_PASSWORD |
| Employee | arun | YOUR_PASSWORD |

**Manager**
- Assign tasks with title, details, employee and deadline
- Speak a task in Tamil, Tanglish or English and let AI fill the form
- View all tasks, their status and overdue items

**Employee**
- View own tasks sorted by deadline
- Mark tasks as Completed or Pending
- Chat with an AI assistant about tasks and general questions
- Download an AI reply as a PDF

## Technology

| Part | Used |
|---|---|
| Language | Python |
| Framework | Flask |
| Database | SQLite (`taskmate.db`) |
| AI | Google Gemini API |
| Voice input | Browser speech recognition (Chrome) |
| Hosting | PythonAnywhere |

## Run locally

1. Install the requirements: `pip install -r requirements.txt`
2. Set the environment variable `GEMINI_API_KEY` to your own key
3. Start the app: `python app.py`
4. Open http://127.0.0.1:5000

The database is created automatically on the first run.

## Work flow

Manager assigns a task → status is **Pending** → employee clicks **Mark complete** → status is **Completed** → manager sees the update. **Mark pending** reopens a task.
