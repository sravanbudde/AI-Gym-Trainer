# AI Gym Trainer 🏋️

An AI-powered fitness application designed to help users perform exercises with real-time pose detection, workout tracking, and intelligent coaching.

## About the Project

I worked on customizing, configuring, testing, and preparing this AI Gym Trainer application for deployment. The project combines computer vision, artificial intelligence, and web technologies to provide an interactive workout experience.

## Features

- **Real-Time Pose Detection:** Detects human body movements using a webcam.
- **Exercise Recognition:** Tracks multiple workout exercises.
- **Repetition Counting:** Monitors exercise repetitions.
- **Workout Tracking:** Records workout metrics and exercise progress.
- **AI Fitness Coaching:** Provides intelligent workout guidance using the Groq API.
- **Voice Feedback:** Provides audio feedback using text-to-speech.
- **User Authentication:** Includes a login interface.
- **Database Integration:** Stores workout-related information using SQLite.

## Supported Exercises

- Bicep Curls
- Lunges
- Push-ups
- Shoulder Press
- Squats

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | Web application interface |
| MediaPipe | Pose detection |
| OpenCV | Computer vision |
| Streamlit WebRTC | Webcam integration |
| Groq API | AI-powered coaching |
| gTTS | Voice feedback |
| SQLite | Database management |
| HTML & CSS | Landing page and styling |

## Project Structure

```text
AI Gym Trainer/
│
├── LandingPage/
│   ├── index.html
│   ├── style.css
│   └── fonts/
│
├── Main App/
│   ├── core/
│   ├── detectors/
│   ├── ml_models/
│   ├── pages/
│   ├── services/
│   │   ├── auth/
│   │   ├── coaching/
│   │   ├── config/
│   │   ├── persistence/
│   │   ├── state/
│   │   ├── tracking/
│   │   ├── ui/
│   │   └── vision/
│   ├── static/
│   ├── main.py
│   ├── requirements.txt
│   └── packages.txt
│
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd "AI Gym Trainer"
```

### 2. Create a Virtual Environment

```bash
python3.11 -m venv .venv
```

Activate it:

**macOS/Linux**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
cd "Main App"
pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file inside the `Main App` directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Keep API keys private. Never upload `.env` to GitHub.

### 5. Run the Application

```bash
python -m streamlit run main.py
```

The application will open in your browser.

## Deployment

The application is prepared for deployment using Streamlit Community Cloud.

Required configuration:
- Python dependencies from `requirements.txt`
- System dependencies from `packages.txt`
- Groq API key configured through Streamlit Secrets

## My Work

My work on this project includes:
- Setting up the Python development environment.
- Resolving dependency compatibility issues.
- Configuring MediaPipe and computer vision dependencies.
- Integrating and configuring Groq API access.
- Testing the application locally.
- Preparing the project for GitHub and cloud deployment.

## Future Improvements

- Add more exercise categories.
- Improve pose detection accuracy.
- Introduce personalized workout recommendations.
- Add workout history and progress visualizations.
- Improve mobile responsiveness.
