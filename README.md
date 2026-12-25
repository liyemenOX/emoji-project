emoji-project

A small emoji search tool with a command-line version and a Tkinter GUI. It searches a local JSON emoji database and stores search history in SQLite.

Files
- emoji_project.py - core Emoji and Emoji_Database classes plus CLI search
- gui.py - Tkinter GUI wrapper
- emoji.json - emoji data
- emoji_history.db - SQLite database created at runtime
- skull.png - GUI image asset

Requirements
- Python 3.x
- Tkinter, usually included with Python

Run
- CLI: python emoji_project.py
- GUI: python gui.py

Notes
emoji_project.py currently runs the CLI prompt at module level. Because gui.py imports from it, the CLI prompt can run before the GUI opens. Moving the CLI block under if __name__ == "__main__": would clean that up.
