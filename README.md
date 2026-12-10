# 🇩🇪 LinguaTrack: German Study Workspace

LinguaTrack turns German TV episodes, anime and podcasts into study material. Paste or upload a transcript, sync it to the audio, highlight and save vocabulary in context, then review it with spaced repetition.

I built it for my own German practice. It is a single HTML file with no backend, no account and no build step, and your data stays in your browser.

---

## ✨ Features

### 📄 Transcripts
- Organise **Shows → Seasons → Episodes** in the sidebar
- Upload a `.txt` file or paste a transcript; each speaker gets their own colour
- Line numbers, timestamps, edit mode and **colour highlighting**
- Search across words and speakers

### 🎵 Audio Sync
- Load an audio file plus a TSV of `start / end / text` and the active line follows playback
- Study modes: **pause after each line**, **pause every 5 lines**, **shadowing** and **dictation**
- Repeat the current line and skip line by line

### 📚 Vocabulary
- Save words with meaning (Arabic / English), synonym, grammar note, personal note and **CEFR level (A1–C2)**
- Filter by status (new / learning / mastered), level or word type
- Collections: difficult words, grammar patterns (e.g. separable verbs), favourites, flashcards

### 🔁 Review
- Spaced repetition: each word's interval grows when you know it (×1.5 or ×2.5) and resets to 1 day when you don't. A word counts as *mastered* once its interval reaches 14 days.

### 📊 Stats
- Vocabulary totals, episodes completed, **study streak** (consecutive days), a 4-week activity heatmap and a CEFR breakdown
- **Export / import backup** as a JSON file, so your data is never stuck in one browser

---

## ⌨️ Keyboard Shortcuts (Audio Sync)

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Seek −5 s / +5 s |
| `↑` / `↓` | Previous / next line |
| `R` | Repeat current line |

---

## 📝 Input formats

**Transcript (`.txt` or paste):**
```
Dabi / Touya: [00:00.000] Augen.
Shoto: [00:24.000] Du darfst mich nicht falsch verstehen.
```

**Audio sync (TSV, times in milliseconds):**
```
start	end	text
0	6000	Er war durch die Erziehung seiner Eltern…
6000	10000	Nicht einmal der Mann…
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/hossam43/LinguaTrack.git
```

Open `index.html` in any modern browser. That's it.

> Everything is stored in `localStorage`. Use **Stats → Export backup** regularly, especially before clearing browser data or switching computers.

---

## 🛠️ Tech

HTML, CSS (custom properties, grid) and vanilla JavaScript. It uses the Web Audio element with `requestAnimationFrame` for line sync, plus the FileReader and Blob APIs, `localStorage`, and the DM Mono, Syne and Inter fonts.

---

## 👤 Author

**Hossam Ayman** · [Portfolio](https://master--hossam-ayman.netlify.app/) · [GitHub](https://github.com/hossam43)
