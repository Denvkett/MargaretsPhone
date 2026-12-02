# MargaretsPhone

A simplified phone home screen for Margaret (82), who wants to reach her family "without worrying I'll press the wrong thing."

Open `index.html` in any browser. It's best viewed at phone width.

## What it does

| Task | How it's made easier |
|---|---|
| **Call family** | Big photo-style cards for Sarah, David, Emma and Tom. Each call asks "Call Sarah?" before dialling, and the call screen has one large **End call** button. |
| **See her calendar** | A banner shows "Today is…" in plain words, events are grouped as *Today / Tomorrow / weekday*, and a **Read today aloud** button reads the day's plan. |
| **Read messages** | New messages are marked with a red dot. A **Read it to me** button speaks the message, there are one-tap quick replies, and a **Call instead** shortcut. |
| **Share photos** | A large photo grid. Tap a photo, then tap a family member, then confirm. |
| **Easy to find** | Four colour-coded tiles with icons *and* words, a clear **⟵ Home** button on every screen, and an **A− / A+** text size control. |

## Design principles

- **No accidental actions.** Anything that reaches another person (a call, a message or a photo) asks for confirmation first. The safe choice, "No, go back", gets focus by default.
- **Large targets.** Every button is at least 56 px tall, and most are 72–104 px.
- **Words beside icons.** No icon appears without a label.
- **Large text by default.** Text starts at 22 px and can be adjusted.
- **One job per screen.** There are no menus, swipes, long-presses or hidden gestures.

## Notes

This is a clickable prototype. Calls, sends and contacts are simulated, and the real dialling hook (`tel:`) is marked in the code.
