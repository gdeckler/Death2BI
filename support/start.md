In PowerShell, open the application folder containing the configured .venv and run the following command.

& '.\.venv\Scripts\python.exe' server.py

Open the local application on port 8765 in your browser. Use the same command on subsequent launches. The start.cmd launcher uses the default Python launcher interpreter and installs requirements each time, so it can behave differently from the explicit environment command.
