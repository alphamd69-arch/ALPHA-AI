# ALPHA AI — Shahid Gurgaje

Yeh project ALPHA AI ka ready web-app starter hai. Is mein:
- Cyber dark UI aur aapki branding
- Text chat with AI
- Browser support ho to microphone input
- Browser text-to-speech se jawab bolna
- Gemini API key server-side secret ke taur par rakhi jati hai (public HTML mein nahi)

## Zaroori sach
AI replies chalane aur public internet par deploy karne ke liye hosting account aur AI provider key ki zaroorat hai. Main aapki taraf se account mein login, key banana, ya publish button press nahi kar sakta. API key kabhi chat, public HTML, ya kisi ko share na karein.

## Deployment
Is project ko Cloudflare Workers par deploy karna hoga:
1. Project files upload/deploy karein (public folder, worker.js, wrangler.jsonc).
2. Worker settings mein secret `GEMINI_API_KEY` add karein.
3. Apni Gemini API key provider ke official dashboard se khud/parent ya guardian ki madad se hasil karein. Free tier limited hai; quota khatam ho sakta hai.
4. Deploy ke baad milne wala `workers.dev` URL ALPHA AI ka public link hoga.

## Notes
- AI free quota unlimited nahi hota.
- Gemini free tier ki availability, limits aur terms badal sakti hain.
- Browser speech recognition har phone/browser mein available nahi hoti; text chat phir bhi kaam karegi.
- Public app ko launch karne se pehle abuse/rate limiting aur privacy notice add karna behtar hai.
