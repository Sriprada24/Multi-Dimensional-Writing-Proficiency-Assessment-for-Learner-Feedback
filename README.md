# AI-Enhanced Language Accessibility for Global Communication

An end-to-end AI-powered web application for real-time speech-to-text, multi-language translation, speech synthesis (text-to-speech), live subtitle generation, translation history management, and administrative user controls.

---

## 🌟 Key Features

1. **User Authentication & Profiles**: Secure sign up, login, password encryption, and language preference controls.
2. **Speech-to-Text (STT)**: Transcribe live microphone audio recordings or uploaded media files using OpenAI Whisper and SpeechRecognition engines.
3. **Multi-Language Translation**: Real-time text & audio translation across 35+ global languages (English, Spanish, French, German, Hindi, Japanese, Chinese, Arabic, Russian, etc.).
4. **Text-to-Speech (TTS)**: Synthesize high-quality natural spoken audio from translated text using Google Text-to-Speech (`gTTS`).
5. **Live Subtitle Studio**: Real-time microphone audio subtitle generator with customizable fonts, colors, line size, and overlay positioning.
6. **Translation History**: Complete persistent SQLite record of all translations, with search, language filter, audio playback, and deletion.
7. **Admin Control Panel**: View user registrations, usage statistics, system audit logs, and manage user roles/accounts.
8. **Automated Windows & Chrome Launch**: Opens automatically at `http://127.0.0.1:5000` in Google Chrome upon launch.

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+), Bootstrap 5.3, FontAwesome 6, Custom Glassmorphic Dark UI.
- **Backend**: Python 3.10+ Flask framework, Flask-SQLAlchemy, Flask-Login, Flask-CORS.
- **Database**: SQLite3 (`database.db`).
- **AI Engines**:
  - Speech-to-Text: `openai-whisper` (tiny model) / `SpeechRecognition`.
  - Translation: `deep-translator` (Google Translate / MyMemory providers).
  - Text-to-Speech: `gTTS` (Google Text-to-Speech).

---

## 🚀 Quick Start Instructions

### Prerequisites
- Python 3.8+ installed on Windows.
- Google Chrome installed.

### Execution

Run the following command in terminal:

```bash
pip install -r requirements.txt
python app.py
```

Or double click **`run.bat`** in Windows Explorer.

---

## 🔐 Default Login Credentials

- **Admin Account**:
  - **Username/Email**: `admin` or `admin@accessibility.ai`
  - **Password**: `Admin123!`

- **Demo User Account**:
  - **Username/Email**: `demo` or `demo@accessibility.ai`
  - **Password**: `Demo123!`

---

## 📂 Project Structure

```
AI_Language_Accessibility/
├── app.py                  # Main Flask backend & Chrome launcher
├── config.py               # Database and app configuration
├── models.py               # SQLAlchemy SQLite database models
├── requirements.txt        # Python dependency manifest
├── run.bat                 # One-click Windows launcher
├── README.md               # Documentation
├── services/
│   ├── ai_stt.py           # Speech-to-Text engine wrapper
│   ├── ai_translator.py    # Deep-translator multi-language engine
│   └── ai_tts.py           # Text-to-Speech engine wrapper
├── static/
│   ├── css/style.css       # Custom Glassmorphism Dark CSS design system
│   ├── js/
│   │   ├── main.js         # Shared client-side scripts & toast alerts
│   │   ├── stt_translator.js # Audio recorder & translation engine
│   │   ├── subtitle_player.js # Live Subtitles overlay studio
│   │   └── history.js      # Searchable translation history logic
│   └── uploads/            # Temporary audio files storage
└── templates/
    ├── base.html           # Master layout template
    ├── index.html          # Public landing page & feature showcase
    ├── login.html          # User login page
    ├── register.html       # User registration page
    ├── dashboard.html      # Main User Workspace Dashboard
    ├── stt.html            # Speech-to-Text & Real-time Translation page
    ├── subtitles.html      # Live Subtitle Generator Studio
    ├── history.html        # History manager & audio exporter
    ├── profile.html        # User Profile settings
    └── admin.html          # Administrator Panel & System Audit Logs
```
"# Multi-Dimensional-Writing-Proficiency-Assessment-for-Learner-Feedback" 
"# Multi-Dimensional-Writing-Proficiency-Assessment-for-Learner-Feedback." 
