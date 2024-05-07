Getting started
### Linux
**a) Install python using Linux package manager**

`$ yum install python3`

**b) Test sqlite3 module - version 2.6.0 supported**

`$ python3 -c "import sqlite3; print(sqlite3.version)"`

**c) Install sqlite3 module as required**

`$ python3 -c pip install sqlite3`

**d) Download SILTA from GitHub main branch**

`$ wget https://github.com/muonato/silta/archive/refs/heads/main.zip`

**e) Extract SILTA zip file**

`$ unzip main.zip`

**f) Change working directory**

`$ cd silta-main`

**g) Set file permissions to executable**

`$ chmod u+x app.py`

**h) Launch SILTA application file**
```
$ ./app.py
                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000
```

### Windows

**a) Download and install python**

https://www.python.org/downloads/windows/

**b) Download SILTA from GitHub main branch**

`PS> wget https://github.com/muonato/silta/archive/refs/heads/main.zip -Outfile main.zip`

**c) Extract SILTA zip file**

`PS> Expand-Archive -Path ".\main.zip" -DestinationPath ".\"`

**d) Change working directory**

`PS> cd silta-main`

**e) Launch SILTA application file**

```
PS> python.exe app.py

                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000`
```

### Running SILTA

You are presented with the SILTA interface on your web browser at default URL `http://localhost:8000`

![silta-1](https://github.com/muonato/silta/assets/43796235/15cee5fb-7da1-4475-93f3-995136a0c97a)

- "[Using SILTA](https://github.com/muonato/silta/wiki/Using-SILTA)"