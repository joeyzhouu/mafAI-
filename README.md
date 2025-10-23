# MafAI

Big Red Hacks Hackathon Project

# Authors

Frank Xie & Joey Zhou

# Instructions

CD into backend folder to set up the server then cd into frontend to run the app.

Backend (first time use):
Copy .env.example to .env
Sign up for a Gemini API key and put it in .env
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install flask flask-cors flask-socketio <- do this too if needed
python app.py

In the future, just do
.\venv\Scripts\Activate.ps1
python app.py

Frontend:
npm install
npm run dev
