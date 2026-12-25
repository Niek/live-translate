# Live Translate

One HTML page that translates what you say into the microphone, live. It detects the spoken language and translates to Dutch by default, with 39 languages to choose from.

## Use

1. Open https://niek.github.io/live-translate/ in Chrome, or download `index.html` and open it.
2. Press **Start listening** (or Space) and enter your Gemini API key the first time. You can create one in [Google AI Studio](https://aistudio.google.com/apikey).
3. Speak. The translation appears as you talk.

**One way** translates everything into one language. **Conversation** is for two people who each speak their own language: pick both, and every sentence is translated into the other one.

The key is not in the code. The page keeps it in your browser's `localStorage` and only sends it to Google.

On a phone the microphone usually only works over https, so use the online version there.

## How it works

- `gemini-transcribe-live-1` turns speech into text live (Live API, WebSocket).
- `gemini-3.5-flash-lite` translates that text while you are still talking, roughly one to one and a half requests per second during speech.

Google ends a transcription session after about 10 minutes. The page opens a second session after 8 minutes and moves the audio over in a pause, so listening continues without a gap.

The model names are at the top of the script. Using the API can cost money.
