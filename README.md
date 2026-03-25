# 🔐 AI Secure Data Intelligence Platform

> AI-powered security platform that detects sensitive data, API keys, passwords, and security risks from multiple input sources.

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js + Tailwind CSS |
| Backend | Node.js + Express |
| AI Engine | Flask + Gemini AI |
| Database | MongoDB |
| Auth | JWT |

---

## 📁 Project Structure
ai-secure-platform/
├── frontend/          # Next.js
├── backend/           # Node.js + Express
├── ai-engine/         # Flask + Gemini AI
└── README.md
---


---

## ⚙️ Installation & Setup

### 1️⃣ Clone Project
git clone https://github.com/Gowtham12eu/Ai-Detect-Security-Platform.git
cd Ai-Detect-Security-Platform


2️⃣ Setup AI Engine (Flask)
cd ai-engine
pip install -r requirements.txt
Create .env file:
GEMINI_API_KEY=your_gemini_api_key_here   # !!!!!!!!!!!!! Without your gemini API key it will not Work !!!!!!!!!!!!!!#
Run:
python app.py

3️⃣ Setup Backend (Node.js)
cd backend
npm install
Create .env file:
JWT_SECRET=your_jwt_secret_key
MONGO_URI=mongodb://localhost:27017/ai_secure_db
PORT=4000
Run:
npm start



4️⃣ Setup Frontend (Next.js)
cd frontend
npm install
npm run dev
🌐 Running All Servers
Terminal
Command
Port
Terminal 1
python app.py
5000
Terminal 2
npm start
4000
Terminal 3
npm run dev
3000
Open browser → http://localhost:3000

#---------Dev Launcher------------#
DevLauncher command -> PS C:\Users\ELCOT\Desktop\AiDetect> ./start-all.bat
it will run all the server

#------------Key Features-------------#
Key Features
Multi-input support: Text, File, Log, SQL, Chat
Password strength detection
API key exposure detection
JWT token detection
Stack trace leak detection
Brute force pattern detection
AI-powered insights (Google Gemini)
Risk scoring system (Low / Medium / High / Critical)
Auto masking and blocking of sensitive data
User authentication using JWT
MongoDB-based result storage
Fully responsive UI (Mobile & Desktop)

#----------Supported Input Types------#
Text → Paste any raw text directly
File Upload → Supports PDF, DOC, TXT
Log Files → Analyze .log or .txt files
SQL Queries → Paste database queries for detection
Chat Mode → Real-time message analysis

#--------Risk Levels-----------#
🟢 Low (0–3) → Allowed
🟡 Medium (4–7) → Mask sensitive data
🔴 High (8–12) → Block request
🚨 Critical (13+) → Block + Trigger alert


#---------Detection Patterns----#
Passwords → 🚨 Critical
Hardcoded secrets → 🚨 Critical
API Keys → 🔴 High
JWT Tokens → 🔴 High
OpenAI Keys → 🔴 High
AWS Keys → 🔴 High
Stack Traces → 🟡 Medium
IP Addresses → 🟡 Medium
Debug Mode flags → 🟡 Medium
Emails → 🟢 Low
Phone numbers → 🟢 Low


#--------API Endpoints-------#
Authentication
POST /api/auth/register → Register user
POST /api/auth/login → Login user
Analysis
POST /api/analyze/text → Analyze text input
POST /api/analyze/file → Analyze uploaded file
GET /api/analyze/history → Fetch analysis history


💡 Example Use Case
Input:
email=admin@company.com
password=admin123
api_key=sk-prod-xyz789
ERROR: NullPointerException at service.java:45
Output:
{
  "risk_score": 15,
  "risk_level": "critical",
  "action": "block",
  "findings": [
    { "type": "password", "risk": "critical", "line": 2 },
    { "type": "api_key", "risk": "high", "line": 3 },
    { "type": "stack_trace", "risk": "medium", "line": 4 },
    { "type": "email", "risk": "low", "line": 1 }
  ],
  "summary": "Critical credentials exposed. Immediate action required."
}
