# AI Gym Trainer

A Streamlit app that tracks exercises through a webcam, counts repetitions and gives spoken coaching feedback.

**Live app:** https://ai-gym-trainer-gjaafwhwskdixjyerzhpnm.streamlit.app/  
**Landing page:** https://ai-gym-trainer-landingpage.vercel.app/

## Features

- Real-time pose detection with MediaPipe
- Squats, push-ups, biceps curls, shoulder press and lunges
- Workout plan with target sets and reps
- Live joint angles, form status and rep counts
- Workout history grouped by exercise and date
- Coaching text from the Groq API, spoken with gTTS
- Workout records stored in SQLite

## How It Works

MediaPipe finds body landmarks in each frame. Each exercise has a detector that calculates joint angles and counts a repetition when the angle crosses its thresholds, for example a squat below 100° followed by standing at 160° or more. Form issues are sent to the coach at most once every 5 seconds.

## Tech Stack

Python, Streamlit, streamlit-webrtc, MediaPipe, OpenCV, Groq API, gTTS, SQLite

## Project Structure

```text
LandingPage/    # static landing page
Main_App/
├── core/       # base exercise logic
├── detectors/  # one detector per exercise
├── ml_models/  # MediaPipe pose model
├── services/   # auth, coaching, vision, storage, UI
└── main.py
```

## Setup

```bash
git clone https://github.com/sravanbudde/AI-Gym-Trainer.git
cd AI-Gym-Trainer/Main_App
python3.11 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `Main_App/.env`:

```env
GROQ_API_KEY=your_groq_api_key
```

### Run

```bash
streamlit run main.py
```

## My Work

Built as a learning project. My work includes:

- Setting up the development environment and resolving dependency conflicts
- Configuring MediaPipe and computer vision dependencies
- Integrating and configuring Groq API access
- Testing locally and preparing for deployment

## Author

**Sravan Kumar Budde** – [@sravanbudde](https://github.com/sravanbudde)
