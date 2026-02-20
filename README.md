Bouncing Window Manager

A fun desktop application where you can create multiple bouncing windows that behave like a classic DVD screensaver. Each window can have a custom title, size, and speed.

This .exe includes your custom icon and runs independently of Python.

Features

Static Manager Window for controlling everything

Add Window button: create new bouncing windows

Set title

Set width & height

Set speed

Quit All button: closes all windows cleanly

Standalone executable: runs without Python installed

Custom .ico as the application icon

Requirements (for development)

Python 3.11+

pygame for window graphics

Install pygame if running from source:

pip install pygame
How to Run
From Python
python bouncethewindow!.py
As a standalone executable

Run bouncethewindow!.exe

Use Add Window to create new bouncing windows

Use Quit All to close everything

Compilation Instructions (optional)

To create your own .exe with a custom icon:

Make sure bouncethewindow!.py and myicon.ico are in the same folder

Install PyInstaller:

pip install pyinstaller

Compile:

pyinstaller --onefile --windowed --icon=myicon.ico bouncethewindow!.py

The executable will be in the dist/ folder

Notes

Bouncing windows run independently using threads

You can create multiple windows simultaneously

Windows bounce like DVD screensavers, changing direction when hitting screen edges

License

Free to use, modify, and distribute 🎉
