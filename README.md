# Todo Application

A simple Todo list app built with Flask and SQLAlchemy, made as a learning project.

## Features

- Add new tasks
- View all tasks in a table, sorted by date created
- Update a task's content
- Delete a task
- Styled with Bootstrap 5

## Tech Stack

- [Flask](https://flask.palletsprojects.com/) — web framework
- [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/) — ORM for the database
- SQLite — database
- Bootstrap 5 — front-end styling

## Project Structure

```
Todo application/
├── app.py                 # Main Flask app: routes and database model
├── requirements.txt        # Python dependencies
├── instance/
│   └── test.db             # SQLite database (auto-created, not tracked in git)
├── static/
│   └── css/
│       └── main.css        # Custom styles
└── templates/
    ├── base.html            # Base layout (Bootstrap, shared head/scripts)
    ├── index.html           # Home page: task list + add-task form
    └── update.html          # Edit-task form
```

## Setup

1. **Clone the repository** and move into the project folder:
   ```bash
   git clone <your-repo-url>
   cd "Todo application"
   ```

2. **Create and activate a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate       # macOS/Linux
   venv\Scripts\activate          # Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app**:
   ```bash
   python app.py
   ```
   The database (`instance/test.db`) will be created automatically the first time the app runs.

5. Open your browser at `http://127.0.0.1:5000`.

## Notes / Roadmap

Things I'm planning to improve as I keep learning:

- [ ] Add a "mark as complete" checkbox (there's already a `complete` field on the model, just not wired up yet)
- [ ] Switch task deletion from a `GET` link to a `POST` form for safety
- [ ] Add basic input validation (e.g. no empty tasks)
- [ ] Add flash messages for add/update/delete confirmations
- [ ] Replace bare `except:` blocks with proper exception handling/logging

## License

This project is for learning purposes.