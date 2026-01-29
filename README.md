# Project Setup Playbook (macOS + VS Code + Jupyter)

This repo uses one venv per project stored at:
```
<project>/.venv
```
## 0) One-time VS Code settings (do this once)

Install/enable these VS Code extensions:
	•	Python (Microsoft)
	•	Jupyter (Microsoft)

## 1) Create a new project from template

Run these commands in a terminal (system terminal is fine). Make sure to change the name of the project, so it's not called `new_project`:
```
cd ~/Code
cp -R template new_project
cd new_project
```
**Important: remove the copied venv (never reuse template’s venv)**
```
rm -rf .venv
```

**Create a fresh venv (this creates ./.venv)**
```
python3 -m venv .venv
```

**Confirm .venv exists (must show a .venv folder)**
```
ls -la
```

you must see a line like:
```
drwxr-xr-x  ...  .venv
```

**Confirm you're using the project Python**
```
which python
```

It must print something like:
```
/Users/<you>/Code/new_project/.venv/bin/python
```

## 2) Open the project correctly in VS Code (critical)

Open the project folder, not a parent folder.

From terminal, type `code .`, or in VS Code: **File → Open Folder… → select ~/Code/new_project**

## 3) Tell VS Code which Python to use (do this once per project)

In VS Code:
	1.	Press Cmd + Shift + P
	2.	Run: Python: Select Interpreter
	3.	Choose the interpreter from path, located at: `<project>/.venv/bin/python`. If you can't see `.venv` in the file explorer, then press **Cmd + Shift + .** (reveals hidden folders)

## 4) Make VS Code remember the venv automatically (recommended)

Create this file (though probably it was already copied from the template):
```
<project>/.vscode/settings.json
```

and paste this inside the json file:
```
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "jupyter.kernelPicker.type": "pythonEnvironment"
}
```
Now VS Code will auto-use the project venv.

## 5) Jupyter notebook sanity check

Open a notebook and run in a cell:
```
import sys
print(sys.executable)
```

it must print `.../<project>/.venv/bin/python`

Then run 
```
import pandas as pd
print(pd.__version__)
```

## 6) Installing new libraries (the right way)

Install into the active venv

In terminal (make sure venv is activated):
```
source .venv/bin/activate
python -m pip install <package>
```

**Add it to requirements.txt manually**

Append the top-level dependency you just installed. Do not do `pip freeze > requirements.txt` as a default habit.


## 7) If something goes weird: the “nuke & rebuild” fix

From project root:
```
rm -rf .venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

## Common mistakes checklist
	•	✅ Open the project folder in VS Code (not ~/Code)
	•	✅ .venv exists in the project root
	•	✅ which python points to <project>/.venv/bin/python
	•	✅ Notebook prints sys.executable inside the .venv


## 🧠 Mental model to keep forever
	•	One folder = one venv
	•	VS Code opened at project root
	•	Interpreter path > Python version
	•	Never share .venv
	•	Never install Python libs with brew

If something breaks in the future, 99% of the time the fix is:
```
rm -rf .venv
python -m venv .venv
```
