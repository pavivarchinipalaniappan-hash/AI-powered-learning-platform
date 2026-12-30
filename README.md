# AI-Powered Multilingual and Interactive Learning Platform

Type a topic or upload a page, pick a language, and get an explanation,
a talking avatar, a 3D concept map and a quiz.

## Run
1. Get an API key from Google AI Studio.
2. `pip install -r requirements.txt`
3. Set the key:
   - Windows PowerShell: `$env:GEMINI_API_KEY="your-key"`
   - macOS/Linux: `export GEMINI_API_KEY="your-key"`
4. `python app.py` and open http://127.0.0.1:5000

## Stack
Flask, Gemini API, Three.js, browser speech synthesis.

## Notes
- Read aloud needs a voice for that language installed in your browser or system.
- Set `GEMINI_MODEL` to use a different model.
- Never commit your API key to GitHub.

## Features added
Ask a doubt, voice input (supported browsers, such as Chrome) and difficulty levels.

## Deploy on Render
1. Push this folder to a GitHub repository.
2. In Render choose New > Blueprint and select the repository.
3. Enter `GEMINI_API_KEY` when asked.
