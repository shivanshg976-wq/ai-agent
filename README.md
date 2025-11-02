# ai-agent
# AI Talking Agent – Free Stack
A fully-local *voice↔voice* assistant in 60 lines of Python.  
No fees, no GPU, no cloud speech services.

## What it does
1. Listens to you (**microphone**)  
2. Transcribes with **OpenAI-Whisper** (local)  
3. Answers via **Groq Cloud** (OpenAI-compatible, free tier)  
4. Speaks back with **Microsoft Edge-TTS** (local, 300+ voices)

## 3-minute setup (team-mate copy)
1. **Extract zip** anywhere  
2. Open folder in **VS Code** (or any terminal)  
3. Create / activate virtual-env:  
   ```bash
   python -m venv venv
   venv\Scripts\activate          # mac/linux: source venv/bin/activate


   pip install -r requirements.txt
   Replace gsk_YOUR_GROQ_KEY_HERE with your real key (get one free at https://console.groq.com/keys)
python main.py
