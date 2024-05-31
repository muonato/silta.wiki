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
## Icons
> [!NOTE]
> _Icon attribute provides a quick visual clue to the task_
>
> _Task icons are located in application folder_ `ui/icons`
>
![icons](https://github.com/muonato/silta/assets/43796235/c7ae93a8-fb5f-44c5-ab1c-8c9ba2edee62)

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