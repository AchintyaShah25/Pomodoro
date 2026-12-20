# Pomodoro

## TL;DR
A Tkinter Pomodoro timer: 25-minute work sessions, 5-minute short breaks and a 20-minute long break, with a check mark for each completed work session.

## What
A window with a tomato image, a countdown, and Start and Reset buttons. Sessions follow the classic cycle: work → short break, repeated, with a long break as every 8th session. The label shows the current phase, and a ✓ is added after each finished work session.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise Tkinter GUIs and event-driven timing with `after()`.

## How

### Data
None. The only asset is `tomato.png`.

### Approach
- Durations are constants at the top of `main.py`: `WORK_MIN = 25`, `SHORT_BREAK_MIN = 5`, `LONG_BREAK_MIN = 20`.
- `timer_start()` uses a repetition counter to pick the phase. Odd sessions are work, every 8th is a long break, other even sessions are short breaks.
- `counter()` counts down once per second with `root.after`, and starts the next phase when it reaches 0.
- `reset()` cancels the pending `after` callback and clears the counter and check marks.

### Tech stack
Python 3.11 (from the PyCharm project config), Tkinter. `main.spec` is a PyInstaller build spec.

## Results
No metrics. This is an interactive app. The screenshot shows the timer just after Start is pressed:

<img src="screenshots/app.png" alt="Pomodoro timer in a work session" width="420">

## How to run
No third-party dependencies are needed (Tkinter ships with most Python installs).

```bash
python main.py   # run from the repo root so tomato.png is found
```

To build a standalone executable with PyInstaller:

```bash
pip install pyinstaller
pyinstaller main.spec
```

Note: `main.spec` has `datas=[]`, so `tomato.png` isn't bundled into the build. The executable needs the image in its working directory.

## Links
- Repo: https://github.com/AchintyaShah25/Pomodoro
