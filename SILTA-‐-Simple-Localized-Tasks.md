## 1. Prerequisites
### 1.1 Python 3
Install Python3

`$ yum install python3`

### 1.2 SQLite3 module

`$ python3 -c pip install sqlite3`

b) Verify sqlite3 module (Version 2.6.0 tested)

`$ python3 -c "import sqlite3; print(sqlite3.version)"`

a) Download from GitHub and extract ZIP file

`$ wget https://github.com/muonato/silta/archive/refs/heads/main.zip`

`$ unzip main.zip`

b) Change working directory and set file permission to SILTA executable

`$ cd silta-main`

`$ chmod u+x app.py`

c) Launch the application

`$ ./app.py`

The background color is `#ffffff` for light mode and `#000000` for dark mode.

## 2. Managing tasks


- "[Article title](article-URL)"