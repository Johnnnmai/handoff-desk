# Handoff Desk

Turn messy shift notes into a clear handoff in one click.

**Live demo:** https://johnnnmai.github.io/handoff-desk/

Handoff Desk takes pasted shift notes, chat logs, or meeting scribbles and turns them into a structured handoff. It sorts each line into open actions, blockers, and risks, detects owners written as @name and deadlines such as "before 10am" or "by Friday", ranks each item as high, medium, or low priority, and writes a short summary with "Do first" and "Unblock" sections. The result can be copied as text or downloaded as CSV.

It runs entirely in the browser. There is no sign-up, no server, and no external API, and the notes never leave the page. Classification uses transparent keyword rules, so every item can be traced back to a line in the original notes.

## Features

- One-click handoff from raw notes
- Open actions, blockers, and risks separated
- Owner and deadline detection
- Priority ranking with clear badges
- Summary with "Do first" and "Unblock"
- Copy handoff and CSV export
- Works on desktop and mobile browsers

## How to run

No build step or install is needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click the file, or serve the folder with `python3 -m http.server` and open http://localhost:8000/).
3. Click **Load sample shift**, or paste your own notes, then click **Build handoff**.
4. Use **Copy handoff** or **Download CSV** to share the result.

You can also try it online at https://johnnnmai.github.io/handoff-desk/

`sample_handoff.csv` is the CSV export produced from the built-in sample shift.

## Files

- `index.html`: the complete prototype (HTML, CSS, JavaScript in one file)
- `sample_handoff.csv`: CSV export from the sample shift
- `screenshots/`: desktop, mobile, input, output, and cover images
- `submission_assets/Handoff_Desk_Pitch_Deck.pdf`: 6-slide pitch deck
- `submission_assets/Handoff_Desk_Demo.mp4`: captioned demo video (43 seconds, no audio)

## Tech stack

HTML, CSS, JavaScript. No server, no dependencies, no external API.

## AI assistance

The prototype, pitch deck, and demo video were developed with AI assistance. All demonstration notes are fictional.

## License

MIT License. Copyright (c) 2026 LightCube Labs LLC. See [LICENSE](LICENSE).

---

Built for BeyondTomorrow Summit 2026.
