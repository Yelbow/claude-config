# Plan: Nieuw realtime dictation project

## Context
soupawhisper werkt als push-to-hold tool: ingedrukt houden → loslaten → batch transcriptie. De gebruiker wil:
- **Realtime streaming**: tekst verschijnt terwijl je praat (direct in de actieve app getypt via xdotool)
- **Toggle mode**: eenmaal drukken = start, nogmaals of lange stilte = stop
- **Auto-stop op stilte**: configureerbare timeout
- **Auto-detect taal**

Nieuw project zodat soupawhisper intact blijft.

---

## Projectnaam & locatie
`/home/jelle/whisperlive/` (naam te bevestigen door gebruiker, maar dit is het plan)

---

## Gekozen aanpak: RealtimeSTT

RealtimeSTT is een Python library die faster-whisper omhult met:
- Silero VAD voor silence detection
- PyAudio voor audio capture (al geïnstalleerd: PyAudio 0.2.13)
- Twee callbacks: `on_realtime_transcription_update` (interim) en finale callback na stilte

### Streaming → direct typen strategie
1. **Interim callback**: verwijder eerder getypte interim-tekst (xdotool backspace × N), typ nieuwe interim-tekst
2. **Finale callback**: verwijder interim-tekst, typ definitieve tekst, kopieer naar clipboard
3. Track `self.intermediate_len` (aantal getypte chars) voor backspace-count

Bekende beperking: sommige apps (bijv. terminals, rich text editors) behandelen backspaces anders. Dit is inherent aan xdotool-gebaseerde auto-type.

---

## Projectstructuur

```
whisperlive/
├── pyproject.toml
├── config.example.ini
├── dictate.py
└── README.md
```

---

## Dependencies (pyproject.toml)

```toml
[tool.poetry.dependencies]
python = "^3.10"
RealtimeSTT = "*"
pynput = "^1.7.6"
```

RealtimeSTT trekt faster-whisper, torch en silero-vad automatisch mee.

---

## Config (config.example.ini)

```ini
[whisper]
model = large-v3
device = cuda
compute_type = float16
language =          # leeg = auto-detect

[hotkey]
key = scroll_lock

[behavior]
auto_type = true
notifications = true
silence_timeout = 2.5   # seconden stilte voor auto-stop

[recording]
audio_device = pulse    # optioneel ALSA device
```

---

## Architectuur: dictate.py

### Klasse: `Dictation`

```python
class Dictation:
    def __init__(self):
        self.active = False
        self.intermediate_len = 0   # chars van interim-tekst die al getypt zijn
        
        self.recorder = AudioToTextRecorder(
            model=MODEL,
            language=LANGUAGE or None,   # None = auto-detect
            device=DEVICE,
            compute_type=COMPUTE_TYPE,
            on_realtime_transcription_update=self._on_interim,
            post_speech_silence_duration=SILENCE_TIMEOUT,
            spinner=False,
        )
    
    def _on_interim(self, text: str):
        """Verwijder vorige interim-tekst, typ nieuwe."""
        if self.intermediate_len > 0:
            subprocess.run(["xdotool", "key", "--clearmodifiers",
                           " ".join(["BackSpace"] * self.intermediate_len)])
        subprocess.run(["xdotool", "type", "--clearmodifiers", text])
        self.intermediate_len = len(text)
    
    def _on_final(self, text: str):
        """Verwijder interim, typ definitief, kopieer naar clipboard."""
        if self.intermediate_len > 0:
            subprocess.run(["xdotool", "key", "--clearmodifiers",
                           " ".join(["BackSpace"] * self.intermediate_len)])
        if text:
            subprocess.run(["xdotool", "type", "--clearmodifiers", text])
            # clipboard
            p = subprocess.Popen(["xclip", "-selection", "clipboard"], stdin=subprocess.PIPE)
            p.communicate(input=text.encode())
            self.notify("Klaar", text[:100])
        self.intermediate_len = 0
        self.active = False
        self.notify_idle()
    
    def toggle(self):
        """Eerste druk = start, tweede druk = stop."""
        if not self.active:
            self.active = True
            self.intermediate_len = 0
            # Start recorder; geef finale callback mee
            threading.Thread(
                target=lambda: self.recorder.text(self._on_final),
                daemon=True
            ).start()
            self.notify("Opnemen...", "Druk nogmaals om te stoppen")
        else:
            self.recorder.stop()   # triggert _on_final via de thread
    
    def on_press(self, key):
        if key == HOTKEY:
            self.toggle()
    
    def on_release(self, key):
        pass   # toggle: release doet niks
```

### Startup
- Model laden in achtergrondthread (zelfde patroon als soupawhisper)
- `keyboard.Listener(on_press=self.on_press)` — alleen press, geen release
- Notificatie bij klaar: "Klaar voor dictatie"

---

## Afwijkingen t.o.v. soupawhisper
| Aspect | soupawhisper | whisperlive |
|---|---|---|
| Opname trigger | Hold key | Toggle (press/press) |
| Auto-stop | Nee | Ja, na N sec stilte |
| Streaming | Nee | Ja, interim tekst direct getypt |
| Audio capture | arecord subprocess | RealtimeSTT (PyAudio intern) |
| VAD | faster-whisper vad_filter (post) | Silero VAD (realtime) |

---

## Valkuilen & mitigaties

| Valkuil | Impact | Mitigatie |
|---|---|---|
| Backspace-strategie fragiel bij cursorbewegingen | Tekst op verkeerde plek | Fallback: als `auto_type = false`, alleen clipboard + geen interim typing |
| RealtimeSTT gebruikt 2 modellen (interim + final) | Dubbel VRAM | Configureerbaar `realtime_model_type = tiny` of interim typen uitschakelen |
| torch versie mismatch bij installatie | Installatie faalt | Eerst `pip show torch` checken vóór install; plan B: CPU-only torch |
| Silero VAD kapt te vroeg af | Zin wordt afgekapt | `post_speech_silence_duration` configurabel maken; default 2.5s |
| Thread-conflict interim-callback vs pynput | Dubbele xdotool calls | Lock om `intermediate_len` en xdotool-aanroepen wrappen |

## Oud systeem blijft intact
soupawhisper draait in eigen Poetry venv (`~/.cache/pypoetry/virtualenvs/soupawhisper-*/`).
whisperlive krijgt eigen venv. Geen gedeelde dependencies.
Als whisperlive faalt: `cd ~/soupawhisper && poetry run python dictate.py` werkt gewoon.
Zorg dat de scroll_lock config in soupawhisper niet gewijzigd wordt.

## Verificatie
1. `cd whisperlive && poetry install`
2. `poetry run python dictate.py` → ziet "Model loaded. Klaar voor dictatie."
3. Druk scroll_lock → notificatie "Opnemen..."
4. Spreek → tekst verschijnt live in terminal/actieve app
5. Stop na stilte → definitieve tekst getypt + clipboard gevuld
6. Druk nogmaals scroll_lock tijdens opname → stopt direct
7. soupawhisper nog steeds intact: `cd ~/soupawhisper && poetry run python dictate.py` werkt gewoon
