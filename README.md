# Flight Study Challenge ✈️📚

A fun, interactive study app that turns long study sessions into a simulated flight journey.  
Users can pick a destination, customize a travel character, study during the “flight,” interact with passengers, receive flight-attendant-style break prompts, and unlock rewards after completing the journey.

---

## Features

- **Destination spin wheel** to randomly select a flight route
- **Study timer** with pause, resume, and completion flow
- **Realistic airplane cabin experience**
  - seat layout
  - passengers
  - overhead cabin feel
  - immersive flight environment
- **Character customization**
  - multiple characters
  - outfit selection
  - accessories
  - outfit colors
- **Pause actions**
  - eating
  - phone
  - resting
  - stretching
- **Passenger interaction**
  - chat bubbles
  - random dialogue
- **Flight attendant break prompts**
  - snack requests
  - water break
  - stretch break
  - accept or reject break
- **Travel facts**
  - historical facts
  - modern facts
  - fun facts
  - destination-based announcements
- **Flight progress announcements**
  - “Now flying over…” style updates
- **Streak tracking**
  - saved in localStorage
- **Reward screen**
  - celebrates completed study flights
- **Dark mode**

---

## Tech Stack

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**
- **LocalStorage** for saving streaks, history, and flight stats
- **SVG / Canvas / DOM animations** for character and cabin visuals

---

## How It Works

1. Select your departure country
2. Spin the wheel to choose a destination
3. Customize your travel character
4. Board the plane and start the study timer
5. Study while the flight environment runs
6. Interact with passengers and respond to break prompts
7. Complete the flight and collect your reward

---

## Setup

### Option 1: Open locally
Just open the `flight.html` file in your browser.

### Option 2: Run on a local server
If you want a smoother experience, use a local server:

```bash
python -m http.server 8000