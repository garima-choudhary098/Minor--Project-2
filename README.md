Minor--Project-2<br>
#🌈 Kids Wonder World
Kids Wonder World is an interactive, full-stack educational game designed to make learning fun for children. It features multiple difficulty levels, progress tracking, and a playful UI. This project serves as a demonstration of a Modern Web Architecture<br> 
🚀 Features
Three Game Modes: Simple (😊), Moderate (😎), and Difficult (🧠) with 30 unique challenges.

User Persistence: Save your progress and "Junior Genius" badges.

Interactive UI: Responsive design with "squishy" buttons and vibrant animations.

Progress Dashboard: Track levels mastered and user status in real-time.<br>

🛠️ Tech Stack
Frontend
HTML5 & CSS3: Custom styles using Flexbox/Grid for a responsive layout.

JavaScript (Vanilla): Single Page Application (SPA) logic for smooth screen transitions.

Google Fonts: Utilizes 'Fredoka' and 'Comic Sans MS' for a child-friendly aesthetic.<br>
Backend
Python (Flask): A lightweight WSGI web application framework.

SQLite3: A serverless, zero-configuration SQL database engine used to store user credentials and scores.

Flask Session: Manages user state across different game screens.<br>
🏗️ Architecture & Data Handling
How Login Details are Saved
Request: When a user enters their name/password, the frontend sends a POST request to the /api/login endpoint.

Database Logic:

The backend checks the kids_game.db (SQLite) to see if the username exists.

If it's a new user, it automatically registers them into the users table.

If the user exists, it establishes a Session, allowing the user to stay logged in while they play.

Security: Uses app.secret_key to sign session cookies, preventing client-side tampering.

Score Tracking
Every time a child answers correctly, a request is sent to /api/update_score.

The backend identifies the user via their active session and increments their score in the database using an UPDATE SQL query.

🎮 How to Play
Welcome Screen: Click "Let's Play!" to begin.

Login: Enter a nickname and a secret password.

Choose Mode: Select a challenge level (Simple, Moderate, or Difficult).

Level Selection: Pick a level (1-10) to start a quiz.

Solve & Win: Answer correctly to see the "Fantastic!" popup and move to the next level.

Check Progress: Click the profile icon (👤) anytime to view your "Junior Genius" dashboard.<br>
💻 Installation (Local Setup)
Clone the repository:

Bash
git clone https://github.com/yourusername/kids-wonder-world.git
cd kids-wonder-world
Install dependencies:

Bash
pip install flask
Run the application:

Bash
python app.py
Open in Browser: Navigate to http://127.0.0.1:5000




<><br>
