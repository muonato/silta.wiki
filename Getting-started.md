Getting started
### Linux
**a)** Install python using Linux package manager

`$ yum install python3`

**b)** Test sqlite3 module - version 2.6.0 supported

`$ python3 -c "import sqlite3; print(sqlite3.version)"`

**c)** Install sqlite3 module as required

`$ python3 -c pip install sqlite3`

**d)** Download SILTA from GitHub main branch

`$ wget https://github.com/muonato/silta/archive/refs/heads/main.zip`

**e)** Extract SILTA zip file

`$ unzip main.zip`

**f)** Change working directory

`$ cd silta-main`

**g)** Set file permissions to executable

`$ chmod u+x app.py`

**h)** Launch SILTA by running the application file
```
$ ./app.py
                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000
```

### Windows

**a)** Download and install python

https://www.python.org/downloads/windows/

**b)** Download SILTA from GitHub main branch

`PS> wget https://github.com/muonato/silta/archive/refs/heads/main.zip -Outfile main.zip`

**c)** Extract SILTA zip file

`PS> Expand-Archive -Path ".\main.zip" -DestinationPath ".\"`

**d)** Change working directory

`PS> cd silta-main`

**e)** Launch SILTA by running the application file

```
PS> python.exe app.py

                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

Socketserver 127.0.0.1:8000`
```

### Running SILTA

You are presented with the SILTA interface on your web browser at default URL `http://localhost:8000`

![silta-1](https://github.com/muonato/silta/assets/43796235/15cee5fb-7da1-4475-93f3-995136a0c97a)


## 2. Using SILTA
### 2.1 Tasklist
> [!NOTE]
> Tasks appear listed below the toolbar

**a)** Select 'New task' on the toolbar (+)

![silta-2](https://github.com/muonato/silta/assets/43796235/c7999dda-d342-4a1a-9823-b08f4fe4cde6)

**b)** Select the task to edit

![silta-3](https://github.com/muonato/silta/assets/43796235/e2bed23e-1c0e-4c74-b59c-163973f61366)

**c)** Maximize view to display the properties

![silta-4](https://github.com/muonato/silta/assets/43796235/29815bd7-7a86-4b76-8caa-4bd607e46b64)

**d)** Write down task name and select 'Save'

![silta-5](https://github.com/muonato/silta/assets/43796235/1d618a32-58d8-4beb-bf49-4fa62dfa70f3)

**e)** Select 'SILTA' to display your tasklist in the 'Home' view

![silta-6](https://github.com/muonato/silta/assets/43796235/785b3801-a35c-4efc-85db-f10674aad7c2)

**f)** Add more tasks by repeating steps a) to d) on the toolbar as required

![silta-7](https://github.com/muonato/silta/assets/43796235/e5a382d2-ae16-4247-8047-7494c412abc3)

### 2.2 Attributes
> [!NOTE]
> Tasks may be given specific attributes to describe each in more detail

**a)** Select task to edit and maximize view to display the properties as described in 2.1

**b)** Select 'New attribute' on the task toolbar

![silta-8](https://github.com/muonato/silta/assets/43796235/171432a3-9689-48b5-a056-62c83ac43346)

**c)** Write down name for the attribute and select 'Save'

![silta-9](https://github.com/muonato/silta/assets/43796235/5a972f35-8e71-44c0-8a98-c841786963a2)

**d)** Maximize view to display the properties, write down attribute details and select 'Save'

![silta-10](https://github.com/muonato/silta/assets/43796235/d85d4d52-3dff-4daf-90e1-65d22c8a05cb)

### 2.3 Status
> [!NOTE]
> Timestamp represents the moment task status was updated using slider button

Select slider 'Status update' to change

![silta-12](https://github.com/muonato/silta/assets/43796235/923d5d48-f354-4a90-a58c-aed60ef6cee9)

### 2.4 Templates
> [!NOTE]
> Templates may be used to define recurring tasks as processes

**a)** Select 'New template' on the toolbar

![silta-14](https://github.com/muonato/silta/assets/43796235/0e80f7f5-d0ee-4100-acf4-147e1144f47d)

**b)** Select the new template to edit, maximize view to display properties, edit Task name and select 'Save'

![silta-15](https://github.com/muonato/silta/assets/43796235/855df860-3958-43a9-bfec-d058e0a17dce)

**c)** Select 'New task' on the toolbar (+) to add tasks on template (see 2.1 Tasklist for details)

![silta-17](https://github.com/muonato/silta/assets/43796235/713a4728-e066-4cea-a1f7-bd812eaff2bc)

**d)** Select 'SILTA' to display the 'Home' view and (+) on toolbar to add new task

![silta-18](https://github.com/muonato/silta/assets/43796235/638c2db8-f53c-4424-af38-82dac8b306db)

**e)** Select 'Templates' on the task toolbar to list available templates and select to import 

![silta-19](https://github.com/muonato/silta/assets/43796235/1a75714e-f0d7-49dc-b850-85eacfd2ada7)

**f)** Tasks on template are now included in the main task defined in step d)

![silta-20](https://github.com/muonato/silta/assets/43796235/1733f10f-2303-430c-85d3-2f75ba9d1a66)


- "[Article title](article-URL)"