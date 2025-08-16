# Attendance Project

A Flask-based web application for managing attendance tracking.

## How to Create a Flask Server

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Step 1: Set Up Your Environment

1. **Create a virtual environment** (recommended):
   ```bash
   # Create a virtual environment
   python -m venv venv
   
   # Activate the virtual environment
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

2. **Install Flask**:
   ```bash
   pip install flask
   ```

### Step 2: Create Your Flask Application

1. **Create a basic Flask app** (`app.py`):
   ```python
   from flask import Flask, render_template, request, jsonify
   
   app = Flask(__name__)
   
   @app.route('/')
   def home():
       return "Welcome to Attendance Project!"
   
   @app.route('/api/attendance', methods=['GET'])
   def get_attendance():
       # Your attendance logic here
       return jsonify({"message": "Attendance data"})
   
   @app.route('/api/attendance', methods=['POST'])
   def mark_attendance():
       # Your attendance marking logic here
       data = request.get_json()
       return jsonify({"message": "Attendance marked", "data": data})
   
   if __name__ == '__main__':
       app.run(debug=True, host='0.0.0.0', port=5000)
   ```

### Step 3: Create Project Structure

```
attendance-project/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── templates/            # HTML templates
│   ├── base.html
│   └── index.html
├── static/              # CSS, JS, images
│   ├── css/
│   └── js/
├── models/              # Database models
├── routes/              # Route handlers
└── config.py           # Configuration settings
```

### Step 4: Create Requirements File

Create `requirements.txt`:
```
Flask==2.3.3
Flask-SQLAlchemy==3.0.5
Flask-Migrate==4.0.5
Flask-CORS==4.0.0
python-dotenv==1.0.0
```

### Step 5: Run Your Flask Server

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the server**:
   ```bash
   python app.py
   ```

3. **Access your application**:
   - Open your browser and go to: `http://localhost:5000`
   - The server will be running on `http://127.0.0.1:5000`

### Step 6: Development Best Practices

1. **Environment Variables**:
   Create a `.env` file:
   ```
   FLASK_APP=app.py
   FLASK_ENV=development
   SECRET_KEY=your-secret-key-here
   DATABASE_URL=sqlite:///attendance.db
   ```

2. **Configuration** (`config.py`):
   ```python
   import os
   from dotenv import load_dotenv
   
   load_dotenv()
   
   class Config:
       SECRET_KEY = os.environ.get('SECRET_KEY') or 'dev-secret-key'
       SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or 'sqlite:///attendance.db'
       SQLALCHEMY_TRACK_MODIFICATIONS = False
   ```

3. **Production Deployment**:
   ```bash
   # Install Gunicorn for production
   pip install gunicorn
   
   # Run with Gunicorn
   gunicorn -w 4 -b 0.0.0.0:5000 app:app
   ```

### Step 7: Database Setup (Optional)

If you want to add database functionality:

```python
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate

db = SQLAlchemy()
migrate = Migrate()

# Initialize in your app
db.init_app(app)
migrate.init_app(app, db)

# Create database models
class Attendance(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    student_id = db.Column(db.String(50), nullable=False)
    date = db.Column(db.Date, nullable=False)
    status = db.Column(db.String(20), nullable=False)  # present, absent, late
    timestamp = db.Column(db.DateTime, default=datetime.utcnow)
```

### Step 8: API Endpoints Example

```python
# Get all attendance records
@app.route('/api/attendance', methods=['GET'])
def get_attendance():
    records = Attendance.query.all()
    return jsonify([{
        'id': record.id,
        'student_id': record.student_id,
        'date': record.date.strftime('%Y-%m-%d'),
        'status': record.status,
        'timestamp': record.timestamp.isoformat()
    } for record in records])

# Mark attendance
@app.route('/api/attendance', methods=['POST'])
def mark_attendance():
    data = request.get_json()
    new_attendance = Attendance(
        student_id=data['student_id'],
        date=datetime.strptime(data['date'], '%Y-%m-%d').date(),
        status=data['status']
    )
    db.session.add(new_attendance)
    db.session.commit()
    return jsonify({'message': 'Attendance marked successfully'})
```

### Troubleshooting

1. **Port already in use**: Change the port in `app.run(port=5001)`
2. **Module not found**: Make sure you're in the virtual environment
3. **Permission denied**: Run with appropriate permissions

### Next Steps

- Add authentication and authorization
- Implement frontend with HTML/CSS/JavaScript
- Add data validation and error handling
- Set up automated testing
- Configure logging
- Add API documentation

For more information, visit the [Flask documentation](https://flask.palletsprojects.com/).