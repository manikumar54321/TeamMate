# MultiLLMWork · Godmode

Relay control panel jisme Claude, OpenAI, aur Gemini ek project pe
baari-baari kaam karte hain. Jis provider ka quota khatam ho jaaye,
agla provider baton pakad ke wahi se continue karta hai.

## Run

```bash
pip install -r requirements.txt
python app.py
```

Browser mein kholo: http://127.0.0.1:5000

## Kaise use kare

1. Left panel mein Claude / OpenAI / Gemini ki API keys daalo (jitni ho utni, kam se kam ek zaroori hai).
2. "Mission brief" mein apna project prompt likho.
3. "Initiate Relay" dabao aur center track pe live dekho kaun runner active hai.
4. Jab koi provider quota khatam kare, baton automatically agle provider ko pass ho jayega — kaam dobara se shuru nahi hota, wahi se continue hota hai.
5. Generated files neeche "Output" strip mein download ke liye aa jayengi.

## Files

- `app.py` -- Flask backend, SSE streaming
- `multi_llm_work.py` -- core relay/fallback logic (provider chain + resumable state)
- `templates/index.html`, `static/style.css`, `static/app.js` -- godmode UI
- `jobs/` -- runtime output per build (auto-created, gitignore this)

## Note

Keys sirf memory mein rehte hain jab tak process chal raha hai, kahin persist nahi hote is code mein. Production mein daalne se pehle HTTPS aur key handling ka dhyan rakhna.
