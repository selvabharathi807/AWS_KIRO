# Internal Developer Guide: End-to-End Implementation
**Access Code: 4321**

This document explains exactly how the code works and how to build it during the hackathon.

## 1. The Core Idea
We are building a "Digital Middleman" that doesn't steal profit. It talks to the farmer in their language and tells them what to do.

## 2. The Tech Flow (Step-by-Step)

### A. Hearing the User
- **What happens:** The user presses a button and says "Prices?" in Hindi or Swahili.
- **The Code:** We use an API like **OpenAI Whisper** or **Google Speech-to-Text**. 
- **Format:** The audio file is sent to the server. The server turns it into a string of text.

### B. Understanding the "Intent"
- **What happens:** The computer needs to know if the user wants prices, weather, or a buyer.
- **The Code:** We send that text to an LLM (like GPT-4o or Gemini). We tell the LLM: "Extract the crop name and the location from this sentence." 
- **Format:** The LLM gives us a JSON object like `{ "crop": "Tomato", "action": "price_query" }`.

### C. Predicting the Future (The Brain)
- **What happens:** We look at old prices and current weather.
- **The Code:** We use a Python library called `Prophet` or `scikit-learn`. 
- **Logic:** `If rain is coming AND last year prices went up in Feb -> Predict Price Increase.`

### D. Finding a Buyer (The Matchmaker)
- **What happens:** We have a list of buyers in our database.
- **The Code:** We use a "Vector Search" (Supabase/PostgreSQL). 
- **Logic:** It looks for the closest buyer (GPS) who wants the crop the farmer just mentioned.

### E. Talking Back
- **What happens:** The app speaks the answer.
- **The Code:** We use **ElevenLabs** or **Google Text-to-Speech**. We translate the English answer back to the local language first.

## 3. How to Build It (Hackathon Strategy)
1. **Day 1 (Morning):** Set up the frontend (Next.js) with a big microphone button.
2. **Day 1 (Afternoon):** Build the FastAPI backend that takes an audio file and returns text using Whisper.
3. **Day 1 (Night):** Connect the LLM to understand the JSON intent.
4. **Day 2 (Morning):** Hardcode some "Fake" price data if the real API is too hard to reach. Focus on the UI/UX.
5. **Day 2 (Afternoon):** Add the voice-back feature.

## 4. Simple Code Structure (Python/FastAPI)
```python
@app.post("/ask")
async def handle_voice(audio_file):
    # 1. Audio -> Text
    text = speech_to_text(audio_file)
    
    # 2. Text -> Intent (JSON)
    intent = get_llm_intent(text)
    
    # 3. Intent -> Database Query
    if intent['action'] == 'price':
        data = get_forecast(intent['crop'])
        
    # 4. Result -> Voice
    response_audio = text_to_speech(f"The price for {intent['crop']} is {data}")
    return response_audio
```

## 5. Why this wins?
Because you aren't just building a website; you are building a **Voice Companion**. Judges love "Low-Literacy" solutions.
