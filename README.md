# AI-Reception-Agent
Answer voice calls → convert to text →store in DB

Project File : https://drive.google.com/file/d/1IniDX4iFhYeGqF4nHF-PG6ZEBHqf_Jlg/view?usp=sharing

Project Details:
How to Run the Project (instructions to add in README)
Install dependencies
npm install

Create .env file
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key

Start the project
npm run dev

Open the site
http://localhost:5173

This project is a Call Reception System that records calls, saves caller name, number, duration, and live speech transcription into Supabase. It uses voice recording + speech-to-text + Supabase database integration.

Call Reception Agent – Project Overview
1. Overview of the Agent

The Call Reception Agent is a web-based system designed to simulate a real reception/helpline environment.
It allows an agent to:

Answer incoming calls

Record voice input

Convert speech to live transcription

Save caller details, call duration, and transcription to a Supabase database

This system is useful for building automated reception desks, IVR assistance, call summarization tools, and customer support workflows.

2. Features & Limitations
✅ Features

Start & End Call Simulation
UI simulates answering and ending a call.

Voice Recording
Records audio using browser's microphone API.

Live Speech-to-Text Transcription
Uses Web Speech Recognition API to generate transcription while the user speaks.

Supabase Database Integration
Stores:

Caller name

Phone number

Duration

Full transcription

Call status

Timestamp

Auto-Generated UUID IDs
Supabase uses gen_random_uuid() for primary keys.

Clean, Responsive UI
Built using React + TailwindCSS.

❌ Limitations

Browser Support
The Web Speech API is not fully supported in all browsers (works best in Chrome).

No backend server
Everything relies on the browser + Supabase.
No custom backend for audio file uploads or secure processing.

No actual audio file stored
Only duration + transcription are saved (voice recording is not uploaded).

Basic error handling
Database errors are shown via alerts.

3. Tech Stack & APIs Used
Frontend

React + TypeScript

Vite (fast dev environment)

Tailwind CSS for UI styling

Lucide-React icons

APIs / Libraries

Web Speech Recognition API
For live transcription during the call.

Web Audio / MediaRecorder
For recording voice and capturing duration.

Supabase JavaScript Client
For database operations (insert, read).

Database

Supabase PostgreSQL

Table: calls

UUID primary keys

Auto timestamp (created_at)

Potential Improvements

Here are recommended improvements if you want to enhance the project later:

🔹 1. Save actual audio file

Upload recorded voice as:

.webm or .mp3

stored in Supabase Storage

🔹 2. Add call summary using AI

Use OpenAI API to generate:

call summary

sentiment analysis

action items

🔹 3. Add agent dashboard

Show:

total calls today

average duration

detailed view for each call

🔹 4. Add authentication

Allow only logged-in agents to access the system.

🔹 5. Add error logging

Use tools like Sentry for production-level monitoring.

🔹 6. Improve UI

Add animations, status indicators, or dark mode.

Video Link: https://drive.google.com/file/d/1G8jYLk8LCOOtRXQIH4Qgp4-K_gZqTF8F/view?usp=sharing
