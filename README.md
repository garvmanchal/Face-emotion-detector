# AI Face Recognition, Emotion Detection & Attendance System

A full-stack app that recognizes a person from a webcam frame, detects their emotion, greets them by name and logs attendance automatically. React frontend, FastAPI backend.

<!-- Add a screenshot or demo GIF here:
![Demo](docs/demo.gif)
-->

## Features

- Face recognition using stored face encodings (`face_recognition`)
- Emotion detection with DeepFace
- Personalized spoken greeting in the browser (Web Speech API)
- Automatic attendance logging to a dated CSV file
- FastAPI endpoints with CORS enabled for the React frontend

## How It Works

```text
React UI → FastAPI /recognize → webcam frame (OpenCV) → face detection
        → encoding match (identity) → DeepFace (emotion) → CSV log → JSON response → spoken greeting
```

**Emotion logic:** instead of using the raw model output, the backend considers only Happy, Sad and Neutral and returns the one with the highest probability, which makes results more stable.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| AI / ML | DeepFace, face_recognition |
| Computer vision | OpenCV |
| Data | NumPy, CSV |

## Project Structure

```text
Face-emotion-detector/
├── backend/
│   ├── main.py          # FastAPI server
│   └── images/          # Known faces (one photo per person)
├── frontend/            # React UI
├── face_reco/           # Recognition logic
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/garvmanchal/Face-emotion-detector.git
cd Face-emotion-detector
pip install -r requirements.txt
```

Add one clear photo per person to `backend/images/`.

**Run the backend**

```bash
cd backend
uvicorn main:app --reload
```

Server: http://127.0.0.1:8000

**Run the frontend**

```bash
cd frontend
npm install
npm run dev
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/` | Check that the backend is running |
| GET | `/recognize` | Capture a frame, recognize the person, detect emotion, log attendance |
| GET | `/test-emotion` | Debug endpoint for the emotion model |

Example response from `/recognize`:

```json
{ "user": "Garv", "emotion": "happy", "timestamp": "14:32:10" }
```

## Attendance Log

A file `attendance_YYYY-MM-DD.csv` is created automatically, with the columns Name, Emotion and Time.

## Limitations and Roadmap

- The webcam is captured on the server, so the backend must run on the same machine as the camera. Planned: capture in the browser and send frames to the API so it can be deployed.
- [ ] Store attendance in a database (MongoDB / MySQL)
- [ ] Deploy the backend
- [ ] Analytics dashboard

## Author

**Garv Manchal** — B.Tech CSE (2023–2027)
[LinkedIn](https://linkedin.com/in/garvmanchal) · [GitHub](https://github.com/garvmanchal)
