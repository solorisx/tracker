# Check-in 🫶

A tiny emoji mood check-in for two people. You answer up to seven questions with one tap each and send the result to your partner in Threema. It has no backend, no build step and no dependencies.

## Using it

1. Open the page and tap **⚙️**. Enter your name (optional) and your **partner's Threema ID** (their Threema app → *My Profile*).
2. Tap **Check in**, or **⚡ Low energy** for just *mood + need* (3 taps total).
   Every question can be skipped. Instead of an emoji you can tap **✏️ In my own words instead** and type a short answer; it replaces the emoji for that question. "＋ add a word" on the *Day* question adds optional 👍/👎 notes.
3. On the summary, tap a line to change it, then:
   - **Send in Threema → ID** opens Threema with the message ready for your partner
   - **Open in Threema (choose chat)** opens Threema with the message and lets you pick any chat, **including a group**. Threema links can only pre-select a person, not a group.
   - **Share…** opens the phone's share sheet
   - **Copy text** copies the message to paste anywhere

Example message:

```
🫶 Sam’s check-in · Mon 30 Nov, 20:14
Feeling: ✏️ tired but ok
Energy: 🪫 ●○○○○ 1/5
Day: ⛅ mixed
   👍 walk at lunch
Highlights: 🤝 people, 🌳 outside
Need: 👂 to be heard
Us: ❤️ close

How about you? 🙂
https://your-host.example/
```

When the page is hosted, the message ends with a link back to it so your partner can check in too. On `localhost` or when opened as a file, there's no link.

Each of you sets it up on your own phone with the *other's* Threema ID.

**Tip:** use "Add to Home Screen" (iOS Safari: Share → Add to Home Screen; Android Chrome: ⋮ → Install app). It then opens like an app and works offline.

## Privacy

Settings and the optional history (the "Recent" strip) are stored only in the browser's `localStorage` on your device. Nothing is sent anywhere unless you share it. In Settings you can turn history off, export it as JSON, or delete it.

## Deploy

All files are static: `index.html`, `manifest.webmanifest`, `sw.js`, icons.

- **GitHub Pages:** Repo → Settings → Pages → *Deploy from a branch* → pick the branch and `/ (root)`. Pages on a private repo needs a paid GitHub plan; otherwise make the repo public or use one of the options below.
- **Netlify Drop / Cloudflare Pages:** drag the folder onto <https://app.netlify.com/drop>, or create a Cloudflare Pages project. You get an HTTPS URL in a minute.
- **Locally:** just open `index.html`. To test on a phone on the same Wi-Fi, run `python3 -m http.server 8000` and browse to `http://<your-computer-ip>:8000`. The offline cache only runs on HTTPS or localhost, and everything else works without it.

## Changing the questions

The questions are a single `QUESTIONS` array at the top of the `<script>` in `index.html`. Each entry has an `id`, a `prompt`, a `label` (used in the message) and `options` as `[emoji, label]` pairs. Optional flags: `scale` (draws ●○○ in the message), `multi` (pick several) and `notes` (the optional 👍/👎 text fields on *Day*). Every question automatically offers the ✏️ own-words alternative. `QUICK` lists the questions used by the low-energy button.

If you change files and want installed home-screen apps to refresh their offline copy, bump `CACHE` in `sw.js`.
