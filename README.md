# CAIT-AI
 
## Setup (Windows)
 
1. **Create the environment** (named `venv` here)
 
```
python -m venv venv
```
 
2. **Allow scripts to run** (PowerShell only, once, before activating)
 
```
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
 
3. **Activate it**

   PowerShell:
 
```
venv\Scripts\Activate.ps1
```
 
4. **Install the requirements**
 
```
pip install -r requirements.txt
```
 
