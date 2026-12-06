 # Python Installation, Versions, Virtual Environments, and requirements.txt

## 1. Multiple Python Installations

Example installations:

-   **Python 3.15:** `C:\Users\Jakub\AppData\Local\Python\bin\`
-   **Python 3.9:** `C:\app\tools\Python39\`
-   **Project:**
    `C:\Users\Jakub\Desktop\MyProjects\CopyToDeliveryRepoGitHub\`

Multiple Python versions can coexist on the same machine.

## 2. `python` vs. `python3`

### Linux/macOS

-   `python` historically referred to Python 2.x.
-   `python3` refers to Python 3.x.

### Windows

-   `python` runs the version found first in `PATH` (for more
    information, search for Windows environment variables and `PATH`).
-   The `py` launcher can run specific versions:

``` bat
py -3.9 script.py
py -3.15 script.py
```

## 3. Check Installed Versions

### Windows

``` bat
py --list
py -0p
```

### Linux/macOS

``` bash
python3 --version
which python3
```

## 4. Create Virtual Environments

### Python 3.15

``` bat
C:\Users\Jakub\AppData\Local\Python\bin\python.exe -m venv venv315
```

### Python 3.9

``` bat
C:\app\tools\Python39\python.exe -m venv venv39
```

### Recommended project structure

``` text
CopyToDeliveryRepoGitHub
├── src
├── tests
├── requirements.txt
├── venv39
└── venv315
```

## 5. Activate a Virtual Environment

### Windows CMD

``` bat
venv39\Scripts\activate.bat
venv315\Scripts\activate.bat
```

### PowerShell

``` powershell
.\venv39\Scripts\Activate.ps1
.\venv315\Scripts\Activate.ps1
```

### Linux/macOS

``` bash
source venv39/bin/activate
```

## 6. Deactivate a Virtual Environment

All platforms:

``` bash
deactivate
```

## 7. Install Packages

After activating the virtual environment:

``` bash
pip install pytest
pip install requests
```

## 8. Create `requirements.txt`

Freeze exact package versions:

``` bash
pip freeze > requirements.txt
```

Example `requirements.txt`:

``` text
pytest==8.4.0
requests==2.32.3
```

## 9. Install Dependencies from `requirements.txt`

After activating the correct virtual environment:

``` bash
pip install -r requirements.txt
```

Force an upgrade to the required versions:

``` bash
pip install --upgrade -r requirements.txt
```

## 10. Run a Project with a Specific Python Version

### Without a virtual environment

``` bat
C:\app\tools\Python39\python.exe main.py
```

``` bat
C:\Users\Jakub\AppData\Local\Python\bin\python.exe main.py
```

### With a virtual environment activated

``` bash
python main.py
```

## 11. Can One Project Run on Python 3.9 and 3.15?

Yes.

Create separate virtual environments:

-   `venv39` for Python 3.9
-   `venv315` for Python 3.15

Test the project independently in each environment.

## 12. Can One Virtual Environment Be Used by Multiple Python Versions?

No.

A virtual environment is tied to the exact Python installation that
created it.

**Rule: One Python version = one virtual environment.**

Examples:

-   Python 3.9 → `venv39`
-   Python 3.15 → `venv315`

## 13. Verify the Active Python and `pip`

### Windows

``` bat
where python
where pip
```

Both paths should point inside the currently activated virtual
environment.

## 14. Typical Workflow

### Clone the project

``` bash
git clone <repository>
cd CopyToDeliveryRepoGitHub
```

### Create a virtual environment

``` bat
C:\app\tools\Python39\python.exe -m venv venv39
```

### Activate it

``` bat
venv39\Scripts\activate
```

### Install dependencies

``` bash
pip install -r requirements.txt
```

### Run the application

``` bash
python main.py
```

## 15. Git Best Practices

Add the following entries to `.gitignore`:

``` gitignore
venv39/
venv315/
__pycache__/
*.pyc
```

Do not commit virtual environments.

Commit only:

-   Source code
-   `requirements.txt`
-   Configuration files
-   Tests
