# Handoff Desk

Messy shift notes in. A clear handoff out, in one click.

**Live demo:** https://johnnnmai.github.io/handoff-desk/
**Demo video (91 s):** [submission_assets/Handoff_Desk_Demo_v2.mp4](submission_assets/Handoff_Desk_Demo_v2.mp4)

![Handoff Desk building a handoff from a sample shift](screenshots/gallery/04.png)

## Inspiration

At shift change, the next person often gets a wall of notes, a chat thread and two minutes. In our sample shift the blocker sits on line 31 of 47. Handoffs fail quietly: actions get lost, blockers wait a whole shift, and risks show up too late. We wanted the next shift to see what to do first in seconds, without new software, sign-ups, or sending private notes to a server.

## What it does

Paste shift notes, chat logs or meeting scribbles and click **Build handoff**. Handoff Desk:

- sorts every line into open actions, blockers and risks
- detects owners written as @name and deadlines such as "before 10am" or "by Friday"
- ranks items with HIGH / MED / LOW badges
- writes a summary with "Do first" and "Unblock"
- copies the handoff for chat, or downloads a CSV for a tracker

It works on desktop and phones, and the notes never leave the page.

## How we built it

A single HTML file with CSS and plain JavaScript, hosted on GitHub Pages. Classification uses transparent keyword and pattern rules, so every item traces back to a line in the original notes. It was tested in headless Chrome at desktop and phone sizes, and the demo video was recorded from the live prototype.

## Challenges we ran into

- One line can be both an action and a risk, so items are ranked by urgency words and deadlines instead of being forced into one label.
- Owners and deadlines are written many ways ("@lee", "lee to...", "before 10am", "by Fri"). The rules stay readable instead of using a black-box model.
- Shift notes can hold sensitive details, so everything runs locally with no network calls.

## Accomplishments that we're proud of

- A working one-click prototype anyone can try now, with no install or account.
- Every output item can be traced to its source line.
- The same handoff works on a phone at the nurses' station, the loading dock or the help desk.

## What we learned

Teams do not need more dashboards at shift change. They need three things, in order: what to do first, what is blocked, and what could go wrong. Transparent rules earn trust faster than a summary nobody can verify.

## What's next

- Templates for each team (support, warehouse, clinic front desk)
- A shared handoff history so the next shift can see what changed
- Optional on-device AI summaries that still link back to source lines
- Pilots with small teams to measure time-to-first-action at shift change

## Gallery

| | |
|---|---|
| ![](screenshots/gallery/01.png) | ![](screenshots/gallery/03.png) |
| ![](screenshots/gallery/05.png) | ![](screenshots/gallery/06.png) |
| ![](screenshots/gallery/08.png) | ![](screenshots/gallery/09.png) |

## How to run

No build step or install is needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click the file, or serve the folder with `python3 -m http.server` and open http://localhost:8000/).
3. Click **Load sample shift**, or paste your own notes, then click **Build handoff**.
4. Use **Copy handoff** or **Download CSV** to share the result.

## Files

- `index.html`: the complete prototype (HTML, CSS, JavaScript in one file)
- `sample_handoff.csv`: CSV export from the built-in sample shift
- `screenshots/`: desktop, mobile, input, output, cover, and `gallery/` (10 images, 1280x720)
- `submission_assets/Handoff_Desk_Demo_v2.mp4`: 91-second captioned demo video
- `submission_assets/Handoff_Desk_Demo.mp4`: earlier 43-second demo
- `submission_assets/Handoff_Desk_Pitch_Deck.pdf`: 6-slide pitch deck

## Built with

HTML5, CSS3, JavaScript, GitHub Pages. Playwright for testing and demo capture, ffmpeg for the video. No server, no dependencies, no external API.

## AI assistance

The prototype, pitch deck, and demo videos were developed with AI assistance. All demonstration notes are fictional.

## License

MIT License. Copyright (c) 2026 LightCube Labs LLC. See [LICENSE](LICENSE).

---

Built for BeyondTomorrow Summit 2026.
