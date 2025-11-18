<!--
README for python-calendar-app
This application is a simple desktop calendar built with Python and CustomTkinter.
-->

# Python Calendar App

>A simple desktop calendar application built with Python and CustomTkinter (a modern theming layer for Tkinter). It shows a month view, lets you add simple text events to dates, and navigate between months.

## Features

- Month calendar view with clickable dates
- Add and list text events per day
- Navigate previous/next month and jump to today
- Uses CustomTkinter for a modern dark-themed UI

## Requirements

- Python 3.10+ (you have 3.12 in the included virtualenv)
- customtkinter

The app was developed using a virtualenv located at `myenv/` in the repository. You can use that, or create a fresh virtual environment.

## Quick start (recommended)

1. Create and activate a virtual environment (if you don't want to use the included `myenv`):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install customtkinter
```

3. Run the app:

```bash
python app.py
```

If you prefer to use the included virtualenv, activate it first:

```bash
source myenv/bin/activate
python app.py
```

## Project layout

- `app.py` — main application file (defines `CalendarApp` and UI)
- `myenv/` — optional virtualenv used during development (contains python and site-packages)
- `README.md`, `LICENSE` — project metadata

## Troubleshooting

- AttributeError: "'_tkinter.tkapp' object has no attribute 'create_header'"
  - Cause: methods were defined at module scope instead of inside the `CalendarApp` class; ensure `create_header`, `create_calendar_grid`, `create_event_panel`, etc. are methods indented inside the class. This repository's `app.py` has been updated to define these as class methods.

- If you see CustomTkinter errors about widget names or parameters, your installed `customtkinter` version may differ. Try upgrading/downgrading:

```bash
pip install --upgrade customtkinter
```

- If the GUI does not appear or a display error occurs on Linux (headless server), you need an X server or use X forwarding. The app requires a graphical environment.

## Development notes

- Events are stored in memory in a dictionary (no persistence). Add a persistence layer (JSON or SQLite) if you want events to survive restarts.
- The code uses `customtkinter.CTk`, `CTkFrame`, `CTkButton`, `CTkLabel`, `CTkEntry`, and `CTkTextbox`. Check the CustomTkinter docs if any widget behaves differently.

## Contribution

Contributions are welcome. Open an issue or PR with a description of what you changed.

## License

This repository includes a `LICENSE` file. Review it for terms and attribution.
