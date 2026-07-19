# EverAfter ✦

A private, single-file manifestation app — quiz-matched techniques, AI or built-in story generation, a 21-day journey, gratitude flashcards, affirmations, evidence journal, future-self letters, streaks, and soundscapes.

**No server. No accounts. No database.** Everything lives in your browser's storage on your own device.

## Host it (GitHub Pages, free)

1. Create a new **public** repo on github.com (e.g. `everafter`).
2. Upload `index.html` and `apple-touch-icon.png`.
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / root → Save.
4. After ~1 minute the app is live at `https://YOURNAME.github.io/everafter/`.

## Install on iPhone

1. Open your URL in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. It opens full-screen with its own icon, like a native app.

On a Mac, just bookmark the URL in any browser (or Safari → File → Add to Dock).

## Optional: AI-written stories

The free built-in writer works offline and varies every time. For fully personalized AI stories:

1. Get a key at [platform.claude.com](https://platform.claude.com) (a story is roughly $0.001–$0.004 with Claude Haiku, depending on length; pricing can change).
2. In the app: **More → Settings** → paste the key → Save.

The key is stored only on that device and calls Anthropic directly — no middleman server. If the API is unreachable, the app falls back to the built-in writer automatically.

## Voice quality (listen mode)

The default system voice is the robotic-sounding "compact" one. Two upgrades:

1. **Free — better device voice.** On iPhone: Settings → Accessibility → Spoken Content → Voices → English → download a **Premium** or **Enhanced** voice (Ava, Zoe, Evan…). The app marks the good ones with ★ in More → Settings and auto-uses the best one available.
2. **Studio quality — ElevenLabs.** Create a free account at [elevenlabs.io](https://elevenlabs.io), copy your API key from the profile menu, and paste it in **More → Settings → Realistic voice**. The free tier covers ~10 minutes of *new* audio per month; each story is synthesized once and replays free from the on-device cache. The key stays on your device, and the app falls back to the device voice if the service is unreachable.

## Important notes

- **Backups:** data lives in the browser's storage. Use **More → Backup → Export** occasionally (saves a JSON file). Clearing Safari website data erases the app's data. The API key is never included in backups.
- **Install first, then start:** on iOS, the Home-Screen app has *separate* storage from the Safari tab. If you already entered data in Safari before installing, use Export in Safari → Import in the installed app to carry it over.
- **iOS storage:** if you don't open the app for a long time (~7+ days as a Safari tab; less of an issue once added to the Home Screen), iOS may purge website data — another reason to export now and then.
- **Multiple people:** simplest is one URL, each person on their own phone. The in-app profile switcher (up to 5) is for sharing a single device.
- This is a wellness and visualization tool, not a substitute for mental health care.
