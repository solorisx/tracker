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

When the page is hosted, the message ends with a link back to it so your partner can check in too. On `localhost` or when opened as a file, there's no link. For a custom questionnaire (see below) the link only names it, like `…/#open=intimacy`, and opens that tab if your partner already has it. To send the questions themselves, tick **Include the questionnaire** on the summary screen (off by default). The message then ends with an encrypted link and a passphrase line (`🔑 Passphrase to add the questions: k7m2-x9qp-4hzt`). Your partner taps the link and types the passphrase, or pastes the whole message.

Each of you sets it up on your own phone with the *other's* Threema ID.

**Tip:** use "Add to Home Screen" (iOS Safari: Share → Add to Home Screen; Android Chrome: ⋮ → Install app). It then opens like an app and works offline.

## Privacy

Settings and the optional history (the "Recent" strip) are stored only in the browser's `localStorage` on your device. Nothing is sent anywhere unless you share it. In Settings you can turn history off, export it as JSON, or delete it.

## Deploy

All files are static: `index.html`, `manifest.webmanifest`, `sw.js`, icons. Nothing in `private/` is needed.

- **GitHub Pages:** Repo → Settings → Pages → *Deploy from a branch* → pick the branch and `/ (root)`. Pages on a private repo needs a paid GitHub plan; otherwise make the repo public or use one of the options below.
- **Netlify Drop / Cloudflare Pages:** drag the folder onto <https://app.netlify.com/drop>, or create a Cloudflare Pages project. You get an HTTPS URL in a minute.
- **Locally:** just open `index.html`. To test on a phone on the same Wi-Fi, run `python3 -m http.server 8000` and browse to `http://<your-computer-ip>:8000`. The offline cache only runs on HTTPS or localhost, and everything else works without it.

## Changing the questions

The built-in questions are a single `QUESTIONS` array at the top of the `<script>` in `index.html`. Each entry has an `id`, a `prompt`, a `label` (used in the message) and `options` as `[emoji, label]` pairs. Optional flags: `scale` (draws ●○○ in the message), `multi` (pick several) and `notes` (the optional 👍/👎 text fields on *Day*). Every question automatically offers the ✏️ own-words alternative. `QUICK` lists the questions used by the low-energy button.

## Custom questionnaires

Besides the built-in check-in you can add your own questionnaires without changing the code. Each one is a small JSON file (`*.checkin.json`). Once added, it gets its own tab in the navigation at the top of the home screen. It is filled in, summarised and sent exactly like the built-in one, and has its own *Recent* strip.

**Adding one:** tap **＋** in the top navigation, then **Choose file…** or paste the JSON and tap **Add from pasted text**. The questionnaire is stored only in that browser's `localStorage`. To add it on another phone, use one of these:

- copy the file over and import it there, or
- tap **Copy setup link** on the ＋ screen. It copies an encrypted link plus its passphrase. Opening the link on the other phone asks for the passphrase, then shows the questions before adding them.

**How the encryption works:** the questionnaire is compressed and encrypted with AES-256-GCM. The key is derived from a random 12-character passphrase (about 59 bits) with PBKDF2-SHA-256 and 250,000 rounds. All of this happens in the browser, and the part after `#` never reaches the server. A new passphrase is generated each time the app is opened. When link and passphrase travel in the same message, anyone who can read that message can open it. The encryption keeps the questions out of places where the link turns up without the message, such as browser history or link previews. It does not help with the Threema button: that puts the whole message, passphrase included, into a `threema.id` web address. On a phone with Threema installed the app usually catches it, but if a browser opens it instead, Threema's server receives the message. **Share…** and **Copy text** avoid that. For more privacy, send the passphrase another way.

From the ＋ screen you can also **Export** a questionnaire, **Remove** it (optionally with its saved check-ins), and **Download template**, which gives you the built-in questions as a file to start from.

**Format:**

```json
{
  "format": "checkin/1",
  "id": "evening",
  "title": "evening check-in",
  "icon": "🌙",
  "heading": "How was today?",
  "closing": "Your turn 🙂",
  "quick": ["mood"],
  "quickLabel": "⚡ Just the mood",
  "questions": [
    { "id": "mood", "prompt": "How do I feel?", "label": "Feeling",
      "options": [["😌", "calm"], ["😩", "drained"]] },
    { "id": "energy", "prompt": "Energy?", "label": "Energy", "scale": true,
      "options": [["🪫", "empty"], ["😐", "okay"], ["⚡", "full"]] },
    { "id": "limits", "prompt": "Anything to watch out for?", "label": "Watch out", "multi": true,
      "notes": [["🛑", "Anything else?"]],
      "options": [["😴", "tired"], ["🤕", "sore"]] },
    { "id": "wish", "prompt": "Something I want to tell you", "label": "Wish" }
  ]
}
```

- Required: `title`, and `questions`, each with `id` and `prompt`. `label` defaults to the prompt.
- `id` (letters, digits, `-`, `_`) identifies the questionnaire. If you leave it out, it is made from the title. Importing a file with the same `id` replaces the old version, and your saved check-ins stay.
- `title` appears in the tab and in the message ("Sam’s evening check-in"). `icon`, `heading` (home screen title), `closing` (last line of the message), `quick` and `quickLabel` (the low-energy button) are optional.
- Question flags work as for the built-in questions. `notes` can be `true` (👍/👎) or a list of 1–3 `[emoji, placeholder]` pairs. A question without `options` is text-only.
- If the file has a mistake, the import shows every problem it found.

### Keeping personal questionnaires private

`private/` and `*.private.checkin.json` are in `.gitignore`. Keep personal questionnaires there, for example the included `private/intimacy.checkin.json` (it exists only on your machine). Import them on your phone and never commit or deploy them.

⚠️ **Netlify Drop / dragging the folder** uploads everything in it, including `private/`, and makes it public. Deploy only the files listed under *Deploy*, or move `private/` out first. GitHub Pages is safe because ignored files never reach the repo.

If you change files and want installed home-screen apps to refresh their offline copy, bump `CACHE` in `sw.js`.
