# Kam Recorder

Kam Recorder is a local recording studio for creators. It combines camera capture, screen recording, hybrid recording, media playback, and an AI-assisted teleprompter in one browser-based interface.

## Features

- Record from a camera, screen, or both
- Choose from 720p, 1080p, 1440p, and 2160p resolutions
- Pause, resume, and stop recordings
- Save recordings in named folders
- Play, rename, open, and delete recordings from the media library
- Write scripts manually or generate them with Groq
- Adjust teleprompter speed and font size
- Store and manage multiple Groq API keys locally

## Requirements

### Standalone Windows application

- Windows
- Camera and/or screen access
- A Groq API key if you want to generate scripts

### Run from source

- Python 3
- Python added to the system `PATH`
- A modern browser such as Chrome, Edge, or Firefox

## Installation

### Option 1: Use the Windows executable

1. Double-click `Kam Recorder.exe`.
2. Wait for the application to open in your browser.
3. Keep the application running while using it.

The standalone executable includes the app dependencies and does not require Python to be installed.

### Option 2: Run the source code

From the project directory, create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependency:

```powershell
python -m pip install -r requirements.txt
```

Start the app:

```powershell
python app.py
```

Open `http://127.0.0.1:5000` in a modern browser. Keep the terminal running while using Kam Recorder.

## Usage

1. Enter a unique storage folder name.
2. Select the recording resolution.
3. Choose camera only, screen only, or hybrid mode.
4. Click **Start** and grant the requested camera or screen permissions.
5. Use **Pause** and **Resume** while recording.
6. Click **Stop** to save the recording.

Your recordings are stored in the `recordings` directory. Recording metadata is stored in `database.db`, using a local SQLite database.

## Teleprompter

The teleprompter supports manual scripts and AI-generated scripts.

1. Open **API Key** and connect Groq.
2. Add a Groq API key from the [Groq Console](https://console.groq.com/keys).
3. Select the saved key in the teleprompter panel.
4. Enter a prompt and click **Generate**.
5. Adjust scroll speed and font size.
6. Click **Run Script** to start the teleprompter.

AI generation uses `openai/gpt-oss-20b` through the Groq API. Camera and screen recording work without a Groq API key.

## Project structure

```text
Kam Recorder.exe        Standalone Windows application
app.py                  Flask application and API routes
requirements.txt        Python dependency manifest
templates/index.html    Recording studio interface
templates/groq.html     Groq API key management
templates/creator.html  Creator profile page
readme.html             In-app documentation page
recordings/             Saved camera and screen recordings
database.db             Local SQLite database
```

## API keys and privacy

Groq API keys are stored in the local `database.db` file. They are not encrypted by the application.

- Do not share `database.db`.
- Do not publish API keys in screenshots, source code, issues, or commits.
- Review third-party API terms before using Groq.
- Protect the local app if it runs on a shared computer.

## Customization

The Flask routes and recording workflow are implemented in `app.py`. The interface is in the HTML templates. The current Groq model is configured in the `generate_groq_text()` route in `app.py`.

You may customize the interface, recording behavior, startup process, model, or provider. If you change providers or models, update the request format and validate API credentials before sharing your build.

## Browser permissions

Kam Recorder needs browser permission to use the camera and capture a screen or window. Permission prompts depend on the browser and operating system. If recording fails:

- Check browser camera and screen permissions
- Close programs that already control the camera
- Try a supported browser
- Use `127.0.0.1` or `localhost` rather than a remote address

## Creator

Created by **Krushna Jawale**, Founder of KTECH and creator of Kam Recorder.

- [Portfolio](https://krushnajawale.vercel.app)
- [LinkedIn](https://www.linkedin.com/in/krushna-jawale-7a408a377/)

## Usage and redistribution

This project is provided for learning, personal use, and modification. You may edit the source code and create private versions for your own workflow.

**Paid redistribution or resale is prohibited.** Do not sell the original project, a lightly modified copy, packaged access to it, or a service whose primary purpose is reselling this tool.

Respect the terms of Python, Flask, Groq, `openai/gpt-oss-20b`, browser APIs, and any third-party services used in modified versions.

## Disclaimer

Kam Recorder is provided as-is. You are responsible for API credentials, recordings, saved content, configuration, privacy settings, and compliance with the terms of third-party services.
