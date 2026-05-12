<<<<<<< HEAD
# 🌱 KrishiAI — Smart Farming AI Assistant
### Complete Setup Guide (Step by Step)

---

## 📁 Project Structure

```
KrishiAI/
├── index.html       ← Frontend (map + all panels)
├── app.py           ← Backend (Flask API server)
├── requirements.txt ← Python dependencies
└── README.md        ← This file
```

---

## ⚡ STEP 1 — Get Free API Keys

### A. OpenWeatherMap (Weather Data) — FREE
1. Go to https://openweathermap.org/api
2. Click "Sign Up" → create free account
3. Go to "API Keys" tab → copy your key
4. Free tier: 1000 calls/day ✅

### B. OpenRouter (AI Chat + Image Scan)
1. Go to https://openrouter.ai
2. Create account → go to "API Keys"
3. Click "Create Key" → copy it
4. Note: Supports various models including Claude and GPT-4

---

## ⚡ STEP 2 — Install Python & Dependencies

```bash
# Make sure Python 3.9+ is installed
python --version

# Install all required packages
pip install flask flask-cors requests Pillow python-dotenv
```

Create `requirements.txt`:
```
flask==3.0.0
flask-cors==4.0.0
requests==2.31.0
Pillow==10.2.0
python-dotenv==1.0.0
```

---

## ⚡ STEP 3 — Set Environment Variables

### On Windows (Command Prompt):
```cmd
set OWM_API_KEY=your_openweathermap_key_here
set OPENROUTER_API_KEY=sk-or-v1-your_key_here
set OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
```

### On Mac/Linux (Terminal):
```bash
export OWM_API_KEY="your_openweathermap_key_here"
export OPENROUTER_API_KEY="sk-or-v1-your_key_here"
export OPENROUTER_BASE_URL="https://openrouter.ai/api/v1"
```

### OR create a `.env` file (recommended):
```
OWM_API_KEY=your_openweathermap_key_here
OPENROUTER_API_KEY=sk-or-v1-your_key_here
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
```
Then add `python-dotenv` to requirements and add `from dotenv import load_dotenv; load_dotenv()` at top of app.py.

---

## ⚡ STEP 4 — Connect Frontend to Backend

Open `index.html` and find the `sendVoiceMessage()` function.
Replace the demo AI call with real backend:

```javascript
async function sendVoiceMessage() {
  const input = document.getElementById('voice-input');
  const text = input.value.trim();
  if (!text) return;
  addMsg('user', text);
  input.value = '';
  addLoading();

  try {
    const resp = await fetch('http://localhost:5000/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        message: text,
        language: currentLanguage,  // 'en', 'kn', 'hi', etc.
        crop: currentCrop,          // 'tomato', 'rice', etc.
        lat: map.getCenter().lat,
        lon: map.getCenter().lng
      })
    });
    const data = await resp.json();
    removeLoading();
    addMsg('ai', data.reply);
    speak(data.reply);  // Text-to-speech
  } catch(e) {
    removeLoading();
    addMsg('ai', 'Connection error. Is the backend running?');
  }
}
```

Similarly for crop scanner (`/api/scan`), alerts (`/api/alerts`), etc.

---

## ⚡ STEP 5 — Run the App

```bash
# Navigate to project folder
cd KrishiAI

# Start the backend
python app.py
```

You should see:
```
🌱 KrishiAI Backend running → http://localhost:5000
```

Open browser → go to `http://localhost:5000`

---

## ⚡ STEP 6 — Enable Live Weather Map Tiles

In `index.html`, find the `setLayer()` function and replace the OWM API key:

```javascript
const owmKey = 'YOUR_OPENWEATHERMAP_KEY';  // Replace this
```

Now the Rain, Wind, Temperature, Cloud layers will show real live data.

---

## 📡 API Endpoints Reference

| Endpoint | Method | Description |
|---|---|---|
| `GET /api/weather?lat=&lon=` | GET | Current weather + 5-day forecast |
| `POST /api/chat` | POST | AI farming assistant (multilingual) |
| `POST /api/scan` | POST | Crop disease detection from image |
| `GET /api/alerts?lat=&lon=&crop=` | GET | Smart weather-based alerts |
| `GET /api/calendar?crop=` | GET | AI farming calendar |
| `GET /api/disease?crop=&temp=&humidity=` | GET | Disease prediction |
| `GET /api/market?crop=` | GET | Market price trends |

---

## 🏆 Features Overview

| Feature | Status | API Key Needed |
|---|---|---|
| Live Satellite Map | ✅ Works now | None (OpenStreetMap) |
| Weather Overlay Tiles | ✅ Works | OpenWeatherMap |
| Voice Assistant (text) | ✅ Works | Anthropic |
| Voice Recognition | ✅ Works | Browser built-in |
| Text-to-Speech | ✅ Works | Browser built-in |
| Crop Advisory | ✅ Works | None (rule-based) |
| Crop Scanner (AI) | ✅ Works | OpenRouter |
| Farming Calendar | ✅ Works | None |
| Disease Prediction | ✅ Works | None (rule-based) |
| Market Prices | ✅ Works | None (demo) |
| Multilingual (5 langs) | ✅ Works | OpenRouter |

---

## 🚀 Deployment (Production)

### Option A — Free: Render.com
1. Push code to GitHub
2. Go to render.com → New Web Service
3. Connect GitHub repo
4. Set environment variables in Render dashboard
5. Deploy → get public URL

### Option B — Free: Railway.app
1. `railway login` in terminal
2. `railway init` → `railway up`
3. Set env vars in Railway dashboard

### Option C — Free: Vercel (frontend only) + Railway (backend)
- Deploy index.html to Vercel
- Deploy app.py to Railway
- Update API URLs in frontend

---

## 💡 Judge-Winning Tips

1. **Demo offline mode**: Show the app working without internet (cached weather)
2. **Show voice in Kannada**: Switch language → speak Kannada query → get Kannada response
3. **Live disease scan**: Upload a tomato leaf photo → show AI detection
4. **Show alert system**: Demonstrate the red alert strip with real weather data
5. **Map interaction**: Show clicking different districts → different weather data

---

*Built with ❤ for Indian farmers | KrishiAI v1.0*
=======
# kRISHIAI1
>>>>>>> c629d9d20ee7f939788bdbe89aa40e43eb0a784a
