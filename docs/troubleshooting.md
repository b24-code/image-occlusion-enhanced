# Troubleshooting

## "ModuleNotFoundError: No module named 'PyQt5'" on modern Anki

Recent Anki releases (23+ including 25.09.x) ship with **Qt 6 / PyQt6**. Older copies of Image Occlusion Enhanced (or conflicting add-ons) might still import `PyQt5`, which is no longer bundled and triggers a startup error like:

```
ModuleNotFoundError: No module named 'PyQt5'
```

Try the following steps in order:

1. **Update the add-on** to the latest release from [AnkiWeb](https://ankiweb.net/shared/info/1374772155) or this repository. Current builds already use Anki’s compatibility layer (`aqt.qt`) and work with PyQt6.
2. **Remove or update conflicting add-ons** that hard-code `PyQt5` imports. Disable other add-ons, restart Anki, then re-enable them one by one to find the offender.
3. **Temporary workaround (advanced):** Install `PyQt5` into Anki’s bundled Python environment if you cannot update the offending add-on. Locate Anki’s `python.exe` and run:
   ```powershell
   & "<path-to-anki-python>" -m pip install "PyQt5>=5.15,<5.16"
   ```
   Restart Anki afterward. This adds PyQt5 back but is best used only until the add-on is updated for PyQt6.

If problems persist, please open an issue with your Anki version, the full traceback, and a list of enabled add-ons.
