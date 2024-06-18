## Introduction

We keep tabs on daily tasks in various ways. Some write notepad memos while others update checklists in a spreadsheet. Regardless of the tools, our goal is simply to define a task and report it’s progress for the most part. SILTA is aimed to managing tasks and reporting with a simple interface that can be easily adapted for multiple usecase scenarios.

**SILTA** application allows you to 

* Track tasks dynamically with desired level of detail
* Group series of tasks to reusable process templates
* Set status of individual tasks or a process as a whole
* Query for tasks with matching attributes

## Linux setup

**1. Install python using Linux package manager**
   - `$ yum install python3`

   - SQLite module for Python
     - `$ python3 -c pip install sqlite3`

     - `$ python3 -c "import sqlite3; print(sqlite3.version)"`


**4. Download SILTA from GitHub main branch**

   - `$ wget https://github.com/muonato/silta/archive/refs/heads/main.zip`

**5. Extract SILTA zip file**

   - `$ unzip main.zip`

**6. Change working directory**

   - `$ cd silta-main`

**7. Set file permissions to executable**

   - `$ chmod u+x app.py`

**8. Launch SILTA application file**
```
$ ./app.py
                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000
```
## Windows setup

**1. Download and install python**

   - https://www.python.org/downloads/windows/

**2. Download SILTA from GitHub main branch**

   - `PS> wget https://github.com/muonato/silta/archive/refs/heads/main.zip -Outfile main.zip`

**3. Extract SILTA zip file**

   - `PS> Expand-Archive -Path ".\main.zip" -DestinationPath ".\"`

**4. Change working directory**

   - `PS> cd silta-main`

**5. Launch SILTA application file**

```
PS> python.exe app.py

                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000`
```

## Running SILTA

Open SILTA on your web browser at default URL `http://localhost:8000`

![silta](https://github.com/muonato/silta/assets/43796235/145d4eff-b69f-402f-96ea-00b050120ce4)