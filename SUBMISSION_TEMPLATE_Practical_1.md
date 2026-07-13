# Practical 1 Submission Template
## Machine Learning Course - 316316
## Installation of IDE with Necessary Libraries

---

## 📝 STUDENT DETAILS

**Name:** Samina Mahemood Shaikh
**Roll Number:** 2026CS014
**Date of Submission:** 13/07/2026
**Practical Number:** 1
**IDE Used:** ☑ Jupyter ☐ Anaconda ☑ VS Code ☐ Google Colab ☐ PyCharm ☐ Other: __________

---

## 📋 PRACTICAL OVERVIEW

**Practical Title:** Installation of IDE with Necessary Libraries
**Duration:** 2 Hours
**Course Code:** 316316 - Machine Learning
**Semester:** 6th

---

## ✅ LEARNING OUTCOMES VERIFICATION

Check off each learning outcome you have completed:

- ☑ **LO1:** Installed and configured Python 3.9+ on system
- ☑**LO2:** Created and activated virtual environment successfully
- ☑ **LO3:** Installed all required ML libraries (NumPy, Pandas, Matplotlib, Scikit-learn)
- ☑ **LO4:** Set up and tested Jupyter Notebook environment
- ☑ **LO5:** Verified all installations with import statements
- ☑ **LO6:** Created requirements.txt file with all dependencies
- ☑ **LO7:** Executed basic Python test programs
- ☑ **LO8:** Resolved any installation issues encountered

---

## 💻 SYSTEM INFORMATION

Operating System: Windows

OS Version: Windows 11 (Version 10.0.26200.8737)

System Architecture: 64-bit

RAM Available: 8 GB

Disk Space Available: 238 GB SSD

---

## 🐍 PYTHON INSTALLATION DETAILS

**Python Version:** 3.13.14
**Installation Path:** C:\Users\Admin\AppData\Local\Programs\Python\Python314
**Python Executable:** C:\Users\Admin\AppData\Local\Programs\Python\Python314\python.exe
**pip Version:** 26.1.2
---

## 📦 LIBRARY INSTALLATION VERIFICATION

### Required Libraries Status:

| Library     | Version  | Status                | Installation Command      |
|-------------|----------|-----------------------|---------------------------|
| numpy       |  2.5.1   | ☑ Installed ☐ Failed  | `pip install numpy`       |
| pandas      |  3.0.3   | ☑ Installed ☐ Failed | `pip install pandas`      |
| matplotlib  | 3.11.0   | ☑ Installed ☐ Failed | `pip install matplotlib ` |
| scikit-learn|   1.9.0  | ☑ Installed ☐ Failed | `pip install scikit-learn`|
| scipy       |  1.18.0  | ☑ Installed ☐ Failed | `pip install scipy`       |
| jupyter     |    1.1.1 | ☑ Installed ☐ Failed | `pip install jupyter`     |

**Total Libraries Successfully Installed:** 6 / 6

---

## 🏠 VIRTUAL ENVIRONMENT DETAILS

**Virtual Environment Name:** venv
**Virtual Environment Path:** D:\INTERNSHIP\ML_Practical_1\venv
**Activation Command:** d:\INTERNSHIP\ML_Practical_1\venv\Scripts\activate.bat OR venv\Scripts\activate
**Deactivation Command:** deactivate

---

## 📊 INSTALLATION EVALUATION LOG

### Step-by-Step Installation Process:

1. **Python Installation:**
   - Command used: Downloaded and installed Python 3.13.14 from python.org
   - Output: Python 3.13.14 installed successfully and added to PATH.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

2. **Virtual Environment Creation:**
   - Command used: python -m venv venv
   - Output: Virtual environment venv created successfully.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

3. **Library Installation (NumPy):**
   - Command used: pip install numpy
   - Output: Successfully installed NumPy 2.5.1.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

4. **Library Installation (Pandas):**
   - Command used: pip install pandas 
   - Output: Successfully installed Pandas 3.0.3.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

5. **Library Installation (Matplotlib):** 
   - Command used: pip install matplotlib
   - Output: pip install matplotlib
   - Status:  ☑ Success ☐ Failed ☐ Issues: None

6. **Library Installation (Scikit-learn):**
   - Command used: pip install scikit-learn
   - Output: Successfully installed Scikit-learn 1.9.0.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

7. **Jupyter Notebook Setup:**
   - Command used: pip install jupyter
   - Output: Jupyter installed successfully. Verified using jupyter notebook.
   - Status: ☑ Success ☐ Failed ☐ Issues: None

---

## 🧪 VERIFICATION TEST RESULTS

### Test 1: Python Version Check
**Command:** `python --version`
**Output:**
```
Python 3.13.14

```
**Result:** ☑ PASSED ☐ FAILED

### Test 2: Library Import Test
**Command:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
print("All imports successful")
```

**Output:**
```
   All imports successful
```
**Result:** c PASSED ☐ FAILED

### Test 3: Basic Functionality Test
**Command:**
```python
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print("NumPy array:", arr)
print("Mean:", np.mean(arr))
```

**Output:**
```
NumPy array: [1 2 3 4 5]
Mean: 3.0
```
**Result:** ☑ PASSED ☐ FAILED

### Test 4: Jupyter Notebook Test
**Command:** `jupyter notebook`
**Output:**
```
Jupyter Notebook server started successfully at http://localhost:8888/
```
**Result:** ☑ PASSED ☐ FAILED

---

## 📄 REQUIREMENTS.TXT CONTENT

Paste the contents of your `requirements.txt` file:

```
 anyio==4.14.1
argon2-cffi==25.1.0
argon2-cffi-bindings==25.1.0
arrow==1.4.0
asttokens==3.0.1
async-lru==2.3.0
attrs==26.1.0
babel==2.18.0
beautifulsoup4==4.15.0
bleach==6.4.0
certifi==2026.6.17
cffi==2.0.0
charset-normalizer==3.4.8
colorama==0.4.6
comm==0.2.3
contourpy==1.3.3
cycler==0.12.1
debugpy==1.8.21
decorator==5.3.1
defusedxml==0.7.1
executing==2.2.1
fastjsonschema==2.21.2
fonttools==4.63.0
fqdn==1.5.1
h11==0.16.0
httpcore==1.0.9
httpx==0.28.1
idna==3.18
ipykernel==7.3.0
ipython==9.15.0
ipython_pygments_lexers==1.1.1
ipywidgets==8.1.8
isoduration==20.11.0
jedi==0.20.0
Jinja2==3.1.6
joblib==1.5.3
json5==0.15.0
jsonpointer==3.1.1
jsonschema==4.26.0
jsonschema-specifications==2025.9.1
jupyter==1.1.1
jupyter-console==6.6.3
jupyter-events==0.12.1
jupyter-lsp==2.3.1
jupyter_builder==1.0.2
jupyter_client==8.9.1
jupyter_core==5.9.1
jupyter_server==2.20.0
jupyter_server_terminals==0.5.4
jupyterlab==4.6.1
jupyterlab_pygments==0.3.0
jupyterlab_server==2.28.0
jupyterlab_widgets==3.0.16
kiwisolver==1.5.0
lark==1.3.1
MarkupSafe==3.0.3
matplotlib==3.11.0
matplotlib-inline==0.2.2
mistune==3.3.2
narwhals==2.23.0
nbclient==0.11.0
nbconvert==7.17.1
nbformat==5.10.4
nest-asyncio2==1.7.2
notebook==7.6.0
notebook_shim==0.2.4
numpy==2.5.1
packaging==26.2
pandas==3.0.3
pandocfilters==1.5.1
parso==0.8.7
pillow==12.3.0
platformdirs==4.10.0
prometheus_client==0.25.0
prompt_toolkit==3.0.52
psutil==7.2.2
pure_eval==0.2.3
pycparser==3.0
Pygments==2.20.0
pyparsing==3.3.2
python-dateutil==2.9.0.post0
python-json-logger==4.1.0
pywinpty==3.0.5
PyYAML==6.0.3
pyzmq==27.1.0
referencing==0.37.0
requests==2.34.2
rfc3339-validator==0.1.4
rfc3986-validator==0.1.1
rfc3987-syntax==1.1.0
rpds-py==2026.6.3
scikit-learn==1.9.0
scipy==1.18.0
seaborn==0.13.2
Send2Trash==2.1.0
six==1.17.0
soupsieve==2.8.4
stack-data==0.6.3
terminado==0.18.1
threadpoolctl==3.6.0
tinycss2==1.5.1
tornado==6.5.7
traitlets==5.15.1
typing_extensions==4.16.0
tzdata==2026.2
uri-template==1.3.0
urllib3==2.7.0
wcwidth==0.8.2
webcolors==25.10.0
webencodings==0.5.1
websocket-client==1.9.0
widgetsnbextension==4.0.15
```

---

## 🚨 ISSUES ENCOUNTERED & SOLUTIONS

**Issue 1:**
- Description: Scikit-learn was not detected during the environment verification (No module named 'sklearn').
- Solution: Activated the virtual environment and installed Scikit-learn using:pip install scikit-learn
            After installation, reran python scripts\test_installation.py and the verification passed successfully.

**Issue 2:**
- Description: The virtual environment initially did not contain the required Python libraries (NumPy, Pandas, Matplotlib, Scikit-learn, and Jupyter), causing import errors.

- Solution: Activated the virtual environment and installed all required libraries using: pip install numpy pandas matplotlib scipy scikit-learn jupyter
Verified the installation successfully using the provided test script.
---
FINAL EVALUATION

## 📈 FINAL EVALUATION

**Overall Installation Status:** ☑ Complete Success ☐ Partial Success ☐ Failed

**Time Taken:** 2 hours

**Difficulty Level:** ☑ Medium ☐ Easy ☐ Hard ☐ Very Hard

**Additional Comments:**
Successfully installed Python 3.13.14, created and activated a virtual environment, installed all required machine learning libraries (NumPy, Pandas, Matplotlib, Scikit-learn, SciPy, and Jupyter), verified the installation using the provided test scripts, and resolved the initial Scikit-learn installation issue. The machine learning environment is fully configured and ready for future practicals.
## 📈 

---

## ✍️ DECLARATION

I have completed this practical independently and understand the concepts covered.

**Student Signature:** _________________________
**Date:** 13/07/2026
**Faculty Signature:** _________________________
**Date:** ______________________________