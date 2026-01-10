# YouTube Video German Dubbing with Avatar Removal

## Workflow-Übersicht

Dieser N8N-Workflow automatisiert die komplette Pipeline zur Übersetzung und Synchronisation von YouTube-Videos ins Deutsche, inklusive Avatar-Entfernung.

### Was dieser Workflow macht:

1. **YouTube Video Download** - Lädt das Originalvideo herunter
2. **Transkription** - Extrahiert den gesprochenen Text
3. **Übersetzung** - Übersetzt den Text ins Deutsche (GPT-4)
4. **Sprachsynthese** - Generiert deutsche Sprachausgabe (ElevenLabs)
5. **Avatar-Entfernung** - Entfernt das Avatar-Overlay aus dem Video
6. **Audio-Video-Synchronisation** - Passt das Audio an die Videolänge an
7. **YouTube Upload** - Lädt das fertige Video auf YouTube hoch

---

## Benötigte API-Keys

### Essentiell:

| Service | Zweck | Kosten | Link |
|---------|-------|--------|------|
| **Supadata** | YouTube-Transkription | Free Tier verfügbar | [supadata.ai](https://supadata.ai) |
| **OpenAI** | GPT-4 Übersetzung | Pay-per-use | [platform.openai.com](https://platform.openai.com) |
| **ElevenLabs** | Deutsche Sprachsynthese | Free Tier (10k chars/Monat) | [elevenlabs.io](https://elevenlabs.io) |
| **YouTube Data API** | Video-Upload | Kostenlos mit Quota | [console.cloud.google.com](https://console.cloud.google.com) |

### Für Avatar-Entfernung (wähle eine Option):

| Service | Qualität | Kosten | Link |
|---------|----------|--------|------|
| **Runway ML** | Beste Qualität | Ab $12/Monat | [runwayml.com](https://runwayml.com) |
| **Replicate** | Sehr gut | Pay-per-use | [replicate.com](https://replicate.com) |
| **FFmpeg (Blur)** | Einfache Unschärfe | Kostenlos | Lokal installiert |

### Optional:

| Service | Zweck | Link |
|---------|-------|------|
| **DeepL** | Alternative Übersetzung | [deepl.com/pro](https://deepl.com/pro) |
| **Google Drive** | Alternative Speicherung | Google Cloud Console |

---

## Installation & Setup

### Schritt 1: Voraussetzungen auf dem N8N-Server

```bash
# yt-dlp für YouTube-Downloads
pip install yt-dlp

# FFmpeg für Video-/Audio-Verarbeitung
apt-get install ffmpeg

# bc für Berechnungen (meist vorinstalliert)
apt-get install bc
```

### Schritt 2: Workflow importieren

1. Öffne N8N
2. Klicke auf **Workflows** → **Import from File**
3. Wähle `YouTube_Video_German_Dubbing_with_Avatar_Removal.json`

### Schritt 3: Credentials einrichten

Ersetze in den Nodes die Platzhalter:

```
YOUR_SUPADATA_API_KEY → Dein Supadata API Key
YOUR_OPENAI_CREDENTIAL_ID → OpenAI Credential in N8N
YOUR_ELEVENLABS_API_KEY → ElevenLabs API Key
YOUR_RUNWAY_API_KEY → Runway ML API Key (optional)
YOUR_YOUTUBE_ACCESS_TOKEN → YouTube OAuth Token
```

### Schritt 4: ElevenLabs Voice ID

Standard-Voice: `pNInz6obpgDQGcFmaJgB` (Adam - Männlich, Deutsch)

Für andere Stimmen:
1. Gehe zu [ElevenLabs Voices](https://elevenlabs.io/voice-library)
2. Wähle eine deutsche Stimme
3. Kopiere die Voice ID
4. Ersetze im Node "Set YouTube URL"

---

## Verwendung

### Option 1: Webhook (Automatisiert)

```bash
curl -X POST https://your-n8n-instance.com/webhook/youtube-german-dubbing \
  -H "Content-Type: application/json" \
  -d '{
    "youtubeUrl": "https://www.youtube.com/watch?v=VIDEO_ID",
    "voiceId": "pNInz6obpgDQGcFmaJgB",
    "avatarPosition": "bottom-right",
    "avatarSize": 200
  }'
```

### Option 2: Manuell (Test)

1. Öffne den Workflow in N8N
2. Klicke auf "Set YouTube URL" Node
3. Gib die YouTube-URL ein
4. Klicke auf **Execute Workflow**

---

## Avatar-Position konfigurieren

Der Avatar (kreisförmiges Overlay) kann sich an verschiedenen Positionen befinden:

| Position | Wert |
|----------|------|
| Unten rechts | `bottom-right` (Standard) |
| Unten links | `bottom-left` |
| Oben rechts | `top-right` |
| Oben links | `top-left` |

### Avatar-Größe

Standard: `200` Pixel (Durchmesser)

Passe den Wert an die tatsächliche Größe des Avatars an.

---

## Avatar-Entfernung: Optionen

### Option A: Runway ML (Empfohlen)

Runway ML bietet die beste Qualität für Video-Inpainting:

```json
{
  "mask": {
    "type": "circle",
    "x": 1720,
    "y": 880,
    "radius": 100
  },
  "prompt": "Remove avatar, fill with surrounding content"
}
```

### Option B: FFmpeg Blur (Fallback)

Wenn keine AI-API verfügbar ist, nutzt der Workflow eine Unschärfe:

```bash
ffmpeg -i input.mp4 \
  -filter_complex "[0:v]split=2[base][blur];[blur]boxblur=20:20[blurred];[base][blurred]overlay=x=1520:y=680" \
  -c:a copy output.mp4
```

### Option C: Replicate ProPainter

Aktiviere den Node "Alternative: Replicate Video Inpainting" für ProPainter-basiertes Inpainting.

---

## Audio-Video Synchronisation

Der Workflow passt die Geschwindigkeit des deutschen Audios automatisch an:

```bash
# Berechnung des Speed-Faktors
SPEED_FACTOR = VIDEO_DURATION / AUDIO_DURATION

# FFmpeg atempo Filter (Bereich: 0.5 - 2.0)
ffmpeg -i video.mp4 -i audio.mp3 \
  -filter_complex "[1:a]atempo=$SPEED_FACTOR[adjusted]" \
  -map 0:v -map "[adjusted]" output.mp4
```

**Hinweis:** Bei sehr unterschiedlichen Längen wird das Audio in mehreren Schritten angepasst (atempo akzeptiert nur 0.5-2.0).

---

## Troubleshooting

### Problem: Transkription fehlgeschlagen

**Lösung 1:** Prüfe den Supadata API Key
**Lösung 2:** Aktiviere den alternativen RapidAPI Node

### Problem: Avatar-Position falsch

**Lösung:** Öffne das Video und bestimme die genaue Position:
- X-Position (von links)
- Y-Position (von oben)
- Durchmesser des Kreises

### Problem: Audio zu schnell/langsam

**Lösung:** Der FFmpeg atempo-Filter hat Grenzen (0.5-2.0). Bei extremen Unterschieden muss das Audio in mehreren Durchgängen angepasst werden.

### Problem: YouTube Upload schlägt fehl

**Lösung 1:** Prüfe die YouTube API Quota
**Lösung 2:** Aktualisiere den OAuth Token
**Lösung 3:** Nutze den Google Drive Upload als Alternative

---

## Kosten-Schätzung

Für ein 10-Minuten-Video:

| Service | Geschätzte Kosten |
|---------|-------------------|
| Supadata | ~$0.01 |
| OpenAI GPT-4 | ~$0.50 |
| ElevenLabs | ~$0.50 (5000 Zeichen) |
| Runway ML | ~$2-5 (Video-Inpainting) |
| **Gesamt** | **~$3-6 pro Video** |

---

## Workflow-Erweiterungen

### Mehrere Sprachen

Dupliziere den Workflow und ändere:
- `outputLanguage` im Set-Node
- `elevenLabsVoiceId` für die jeweilige Sprache

### Batch-Verarbeitung

Füge einen Loop-Node hinzu, um mehrere Videos nacheinander zu verarbeiten.

### Telegram-Benachrichtigung

Füge am Ende einen Telegram-Node hinzu, um Benachrichtigungen zu erhalten.

---

## Support & Lizenz

Dieser Workflow ist Teil der N8N Workflow Templates Collection.

Bei Fragen oder Problemen: Erstelle ein Issue im Repository.
