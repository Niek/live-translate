# Live vertaalpagina met Gemini

Eén HTML-pagina die live vertaalt wat je in de microfoon zegt. Standaard van Engels naar Nederlands, met 39 talen in de lijst.

## Gebruik

1. Open `live-vertaler.html` in Chrome.
2. Tik op de microfoon (of druk op spatie) en vul de eerste keer je Gemini API-key in. Die maak je aan in [Google AI Studio](https://aistudio.google.com/apikey).
3. Praat. De vertaling loopt mee terwijl je spreekt.

De key staat niet in de code. De pagina bewaart hem in de `localStorage` van je browser en stuurt hem alleen naar Google.

Op een telefoon werkt de microfoon meestal alleen als de pagina via https wordt geopend.

## Hoe het werkt

- `gemini-transcribe-live-1` zet spraak live om in tekst (Live API, WebSocket).
- `gemini-3.5-flash-lite` vertaalt die tekst, ook al tijdens het praten.

De modelnamen staan bovenaan het script. Gebruik van de API kan kosten geven.
