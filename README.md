# Autonomous Driving Assistant

Voice-enabled AI co-pilot for navigation, weather, traffic, and nearby places — built with Flask, Google Gemini, and LangChain.

![Autonomous Driving Assistant — nearby restaurant search in Loos, France](docs/app-screenshot.png)

## Features

- **Conversational AI** powered by Google Gemini with multi-turn memory
- **Voice interaction** — speech-to-text input and text-to-speech replies
- **GPS-aware responses** — uses device location for context (weather, traffic, nearby search)
- **Real-time tools** — Google Maps directions, Places search, and OpenWeatherMap
- **Light / dark mode** and selectable voice options in the UI

## Tech Stack

- Python · Flask · LangChain (ReAct agent)
- Google Gemini · Google Maps / Places / Geocoding APIs
- gTTS · SpeechRecognition · HTML / JavaScript frontend

## Run Locally

1. Clone the repository:

```bash
git clone https://github.com/AmaniNajlaoui/flask-chatbot.git
cd flask-chatbot
```

2. Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Set your API keys:

```bash
export GEMINI_API_KEY="your_gemini_api_key"
export GOOGLE_MAPS_API_KEY="your_google_maps_api_key"
export WEATHER_API_KEY="your_openweathermap_api_key"
export DEFAULT_LOCATION="Lille"
```

4. Start the server:

```bash
python server.py
```

5. Open in your browser:

```text
http://127.0.0.1:8000
```

For a fixed demo location (e.g. Lille), add coordinates to the URL:

```text
http://127.0.0.1:8000/?lat=50.6292&lon=3.0573
```

## Example Prompts

- "Hi, I'm hungry" → finds nearby restaurants based on your GPS
- "How is the weather?"
- "What's the traffic like?"
- "Take me to the nearest hospital"

## License

Research project — PhD work.
