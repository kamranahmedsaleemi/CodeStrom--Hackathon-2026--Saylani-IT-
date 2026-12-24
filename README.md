# CodeStrom--Hackathon-2026--Saylani-IT-

# 🛡️ Mehfooz

**A public safety and emergency response prototype for Karachi.**

Mehfooz (محفوظ, “safe”) helps people choose an emergency type, set their area and reach the right service quickly. It is a single-page web app with no build step or backend.

> [!WARNING]
> **This is a prototype, not an emergency service.** The SOS button, alerts, ETA and “LIVE” indicator are simulated and contact no one. In a real emergency, call one of the numbers below.

## Features

- **Three-step SOS (simulated):** choose the emergency, set the location, then trigger with a 3-second cancellable countdown.
- **Karachi area picker:** main areas grouped by district, plus a free-text field for a street or landmark.
- **Call screens:** a dial link for each service, a suggested line to say and a clearly labelled practice mode.
- **WhatsApp sharing:** opens a pre-written help message with your emergency type and area.
- **Incident reporting:** log an alert with category, severity, location and notes.
- **Alerts feed:** search, filter, escalate, resolve and reopen incidents.
- **Local persistence:** alerts are saved in your browser with `localStorage`.

## Emergency numbers

| Service | Number |
|---|---|
| Police | 15 |
| Rescue | 1122 |
| Fire Brigade | 16 |
| Edhi Ambulance | 115 |
| Chhipa Ambulance | 1020 |

## Getting started

```bash
git clone https://github.com/<your-username>/mehfooz.git
cd mehfooz
```

Open `mehfooz.html` in a modern browser. You can also serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/mehfooz.html
```

An internet connection is needed for Google Fonts and WhatsApp sharing. Dial links need a device that can place calls.

## Built with

HTML, CSS and vanilla JavaScript.

## Project structure

```text
mehfooz
├── mehfooz.html   # The whole application
└── README.md
```

## Limitations

- No real dispatch, GPS tracking or server.
- Alerts stay in one browser and are not shared between users.
- Sample incidents are fictional, and their times do not update.

## Roadmap

- [ ] Device GPS location
- [ ] Urdu interface
- [ ] Backend for shared, real-time alerts
- [ ] Offline support

## Contributing

Issues and pull requests are welcome.
