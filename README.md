# automation-python

A beginner-friendly Python automation project that lists all `.txt` files present in the current working directory.

---

## Project Description
This project demonstrates basic file system automation using Python. It scans a directory and prints the names of all text files using the `os` module.

---

## Repository Structure
automation-python/
│
├── python_automation.py
└── README.md


---

## 🧑‍💻 Script Code
```python
import os

for file in os.listdir():
    if file.endswith(".txt"):
        print("Text File:", file)

