## Startup parameters
> [!NOTE]
> _Define startup parameters on the command line_
>
```
$ ./app.py --help

                SILTA v1.0 Copyright 2022 -muonato-
Released under the terms of the GNU General Public License GPLv3

usage: app.py [options]

Simple Localized Tasks

optional arguments:
  -h, --help            show this help message and exit
  -a ADDRESS, --address ADDRESS
                        server ip address, default: 127.0.0.1
  -p PORT, --port PORT  server HTTP service port, default: 8000
  -d DATABASE, --database DATABASE
                        sqlite database file
  -t THEME, --theme THEME
                        frontend theme name, default: 'suomi'
```
## Task icons
> [!NOTE]
> _Icons provide a quick visual clue to tasks_
>
> Save icons to folder `ui/icons/` in PNG format

Select 'New attribute' on the task toolbar

![icons-1](https://github.com/muonato/silta/assets/43796235/fcffc89b-0255-49fe-8800-92064e3b30e7)

Select attribute type 'Icon' from the pull-down menu

![icons-2](https://github.com/muonato/silta/assets/43796235/37a4807e-a529-46c1-9f43-230fb06f3872)

Input attribute name and select 'Save'

![icons-3](https://github.com/muonato/silta/assets/43796235/d6e1ad34-cdea-4fe3-9832-1be704145a46)

Input filename to attribute content and select 'Save'

![icons-4](https://github.com/muonato/silta/assets/43796235/85fdfb26-0630-4b87-987d-163fd16fd3d5)

Task icon is displayed in the list view

![icons-5](https://github.com/muonato/silta/assets/43796235/3dea7073-5c4d-4bda-bb42-1ddc50729cdd)

> SILTA Icons

![icons-6](https://github.com/muonato/silta/assets/43796235/810b7e2b-4dbe-4696-9006-1cbf55228389)

## Themes
> [!NOTE]
> _Apply theme with startup parameter '-t' or '--theme'_

**Suomi (default)** `--theme suomi`

![themes-1](https://github.com/muonato/silta/assets/43796235/2ff26f63-8855-44cb-90dc-de36112a8681)

**Dark** `--theme dark`

![themes-2](https://github.com/muonato/silta/assets/43796235/b458e79e-5302-4d08-a538-3b802420afab)

**d4n6** `--theme d4n6`

![themes-3](https://github.com/muonato/silta/assets/43796235/a0658e9a-12f0-407b-a34d-6fa52a16ed25)

SILTA Wiki | [Home](.) |