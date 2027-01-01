Use 64-bit Python 3.13. The standalone ZIP requires a separate Python installation. Extract Death2BI.zip to a permanent writable folder. Power BI Desktop and Node.js are optional.

Open PowerShell in the folder containing server.py and requirements.txt. Run these commands in order.

py -3.13 --version
py -3.13 -m venv .venv
& '.\.venv\Scripts\python.exe' -m pip install -r requirements.txt

If setup fails, check the first pip error, Internet or proxy access and folder permissions. Finish installing the dependencies before starting the server.
