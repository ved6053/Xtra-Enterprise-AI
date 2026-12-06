# Setup

Create and activate the virtual environment in PowerShell:

```powershell
uv venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
uv pip install --link-mode copy -r requirements.txt
```
