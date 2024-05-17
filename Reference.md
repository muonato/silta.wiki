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
                        browser theme path, default: 'ui/silta'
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

**Predefined icons**

| Name | Icon |
|-----:|---------------|
|cube.png|![cube](https://github.com/muonato/silta/assets/43796235/c0a723d7-d06f-459e-b361-e882b3abda82)|
|cube_w.png| |
|document.png|![document](https://github.com/muonato/silta/assets/43796235/341bc62d-6e40-4aff-a00e-58720d456290)|
|document_w.png| |
|globe.png|![globe](https://github.com/muonato/silta/assets/43796235/d09ead77-57c4-4bf4-9f3e-28ca868fae88)|
|globe_w.png| |
|heart.png|![heart](https://github.com/muonato/silta/assets/43796235/725ed235-531e-4a33-ade5-0cbe8b768315)|
|heart_w.png| |
|star.png|![star](https://github.com/muonato/silta/assets/43796235/fc29bbba-f346-4fc0-9a5d-fe1101f15d07)|
|star_w.png| |
|time.png|![time](https://github.com/muonato/silta/assets/43796235/6bff2b44-ab4f-4c19-89c3-7d37bce64a4c)|
|time_w.png| |

## Themes
> [!NOTE]
> _Apply theme with '--theme' startup parameter_

**Silta (default)** `--theme ui/silta`

![themes-1](https://github.com/muonato/silta/assets/43796235/2ff26f63-8855-44cb-90dc-de36112a8681)

**Dark** `--theme ui/dark`

![themes-2](https://github.com/muonato/silta/assets/43796235/525bafc1-bab5-466d-ab22-97454ca38aee)

SILTA Wiki | [Home](.) |