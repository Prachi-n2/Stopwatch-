# Stopwatch
A short README.md for the PyQt5 stopwatch application.
# PyQt5 Stopwatch

Simple stopwatch GUI built with PyQt5. Displays elapsed time with controls to start, stop, and reset.

## Requirements

- Python 3.8+
- `PyQt5`

Install (PowerShell / Windows):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate
pip install PyQt5
Run
From the project folder (PowerShell):
.\.venv\Scripts\Activate
python `stopwatch%20program.py`
Or run stopwatch%20program.py from PyCharm.
Usage
Click Start to begin timing.
Click Stop to pause.
Click Reset to set time back to 00:00:00.00.
Notes & Quick Fixes
Layout duplication: currently buttons are added both directly to the main QVBoxLayout and again in a QHBoxLayout. Remove the individual vbox.addWidget calls for the buttons and keep only the hbox added to vbox.
Stylesheet units: use px (lowercase) for font-size (e.g., font-size: 100px;).
Font: specify a common system font (e.g., Calibri) or fallbacks for Windows.
Timer precision: the timer runs every 10 ms and displays hundredths using msec() // 10.
Troubleshooting
If the GUI doesn't start, ensure PyQt5 is installed and you run the script with the correct Python interpreter.
If time does not advance, verify the QTimer is started (timer.start(10)) and timeout is connected.
