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

> SILTA Icons: **Miscellaneous**

| Name | Icon |
|-----:|------|
|cube.png|![cube](https://github.com/muonato/silta/assets/43796235/c0a723d7-d06f-459e-b361-e882b3abda82)|
|document.png|![document](https://github.com/muonato/silta/assets/43796235/341bc62d-6e40-4aff-a00e-58720d456290)|
|globe.png|![globe](https://github.com/muonato/silta/assets/43796235/d09ead77-57c4-4bf4-9f3e-28ca868fae88)|
|heart.png|![heart](https://github.com/muonato/silta/assets/43796235/725ed235-531e-4a33-ade5-0cbe8b768315)|
|mark.png|![mark](https://github.com/muonato/silta/assets/43796235/c2143694-ec66-4180-95f5-3f3eea40b1db)|
|star.png|![star](https://github.com/muonato/silta/assets/43796235/fc29bbba-f346-4fc0-9a5d-fe1101f15d07)|
|time.png|![time](https://github.com/muonato/silta/assets/43796235/6bff2b44-ab4f-4c19-89c3-7d37bce64a4c)|

> SILTA Icons: **Digital Forensics**

| Name | Icon |
|-----:|------|
|df_adapter.png|![df_adapter](https://github.com/muonato/silta/assets/43796235/27dedd4d-402b-490a-8428-71a08b51fa69)|
|df_airtag.png|![df_airtag](https://github.com/muonato/silta/assets/43796235/51c46142-340c-45b3-b267-fc213a9e3592)|
|df_android.png|![df_android](https://github.com/muonato/silta/assets/43796235/812dbfb2-f6bf-4905-a270-2b2d94e1ddf8)|
|df_appliance.png|![df_appliance](https://github.com/muonato/silta/assets/43796235/e473c77a-30a0-42be-9fbd-ac80b841d777)|
|df_approval.png|![df_approval](https://github.com/muonato/silta/assets/43796235/33216efc-e783-44b7-9f7a-7af8cbe4e8ed)|
|df_bitcoin.png|![df_bitcoin](https://github.com/muonato/silta/assets/43796235/04cf15be-7328-47c5-aa2e-b027c39df521)|
|df_bluetooth.png|![df_bluetooth](https://github.com/muonato/silta/assets/43796235/e41d4077-eaae-4d46-9c7b-d25f0b783993)|
|df_camera.png|![df_camera](https://github.com/muonato/silta/assets/43796235/d6d69c65-6fa0-494f-8e6b-dded982f678e)|
|df_case.png|![df_case](https://github.com/muonato/silta/assets/43796235/b438170c-b2fb-4a6b-b27e-68f88250912a)|
|df_cloud.png|![df_cloud](https://github.com/muonato/silta/assets/43796235/b78eb890-ed9b-49a1-a517-211f4cde0204)|
|df_database.png|![df_database](https://github.com/muonato/silta/assets/43796235/6086676b-46ff-452a-8891-fc4493cbf9d8)|
|df_deskmac.png|![df_deskmac](https://github.com/muonato/silta/assets/43796235/a4c58823-1635-4af2-b153-df111335d553)|
|df_desktop.png|![df_desktop](https://github.com/muonato/silta/assets/43796235/3eed202f-e2de-4024-a6cd-cf0371f9457c)
|df_disk.png|![df_disk](https://github.com/muonato/silta/assets/43796235/5e7da425-9878-4df8-9bbf-a389a5071616)|
|df_dongle.png|![df_dongle](https://github.com/muonato/silta/assets/43796235/847db7b3-6a8f-4278-8ccf-8145aaf7d4b2)|
|df_drives.png|![df_drives](https://github.com/muonato/silta/assets/43796235/c2538cf6-a425-4bbb-9be4-cfc9e6439ff1)|
|df_encrypted.png|![df_encrypted](https://github.com/muonato/silta/assets/43796235/6da4d3d2-217b-4f54-a69d-e5e96e559d54)|
|df_ext_hdd|![df_ext_hdd](https://github.com/muonato/silta/assets/43796235/30db01f4-02d7-45aa-80eb-62798603ce4c)|
|df_idcard.png|![df_idcard](https://github.com/muonato/silta/assets/43796235/f85400b7-1582-4c51-9cc3-b65f1a903fe4)|
|df_iface.png|![df_iface](https://github.com/muonato/silta/assets/43796235/ea341432-c798-433f-b7fa-60e5f9e3d04f)|
|df_image.png|![df_image](https://github.com/muonato/silta/assets/43796235/38005cd1-0836-4cbf-9cc8-02b490eea61f)|
|df_iphone.png|![df_iphone](https://github.com/muonato/silta/assets/43796235/85d5171f-62ab-4fd7-bf39-9f6e1d53753b)|
|df_laptop.png|![df_laptop](https://github.com/muonato/silta/assets/43796235/157965d3-60b6-4e6d-9e7c-ae1a3f9e7aae)|
|df_location.png|![df_location](https://github.com/muonato/silta/assets/43796235/fe840340-0df2-4930-94ae-7833bd887adb)|
|df_nas.png|![df_nas](https://github.com/muonato/silta/assets/43796235/5984e0aa-5ee5-4acb-82dd-44ed0d858011)|
|df_network.png|![df_network](https://github.com/muonato/silta/assets/43796235/9564ecff-aff2-4771-9c8b-134d12b65103)|
|df_passkey.png|![df_passkey](https://github.com/muonato/silta/assets/43796235/857faa83-3722-40e7-b828-9a3690d88ad5)|
|df_phonecall.png|![df_phonecall](https://github.com/muonato/silta/assets/43796235/a178270f-b6bf-465d-9959-1b5c9cb14d5a)|
|df_raspberry.png|![df_raspberry](https://github.com/muonato/silta/assets/43796235/e7ca1501-3484-49ef-9855-a1d7addb3d87)|
|df_router.png|![df_router](https://github.com/muonato/silta/assets/43796235/0c560fa5-b345-4436-95c6-13031f65d320)|
|df_sdcard.png|![df_sdcard](https://github.com/muonato/silta/assets/43796235/e176ee30-4eec-4928-b82f-b79e5f393351)|
|df_securitycam.png|![df_securitycam](https://github.com/muonato/silta/assets/43796235/37336a8a-f971-4076-98e9-f7f34f84b6a1)|
|df_server.png|![df_server](https://github.com/muonato/silta/assets/43796235/af9cfebe-7dc6-44f7-b0a5-6b25f234aaf8)|
|df_simcard.png|![df_simcard](https://github.com/muonato/silta/assets/43796235/44b4dd43-abd2-4fd4-b16a-32f7d06236a5)|
|df_smartphone.png|![df_smartphone](https://github.com/muonato/silta/assets/43796235/0d27443d-339a-4abb-86b2-6812a9146441)|
|df_tablet.png|![df_tablet](https://github.com/muonato/silta/assets/43796235/136e9284-2d62-4d58-856a-4f31c0ec4ec7)|
|df_towercase.png|![df_towercase](https://github.com/muonato/silta/assets/43796235/76d31a7e-ed09-4062-ae95-558f895cb003)|
|df_transmit.png|![df_transmit](https://github.com/muonato/silta/assets/43796235/9a93e028-6c8e-4815-a658-b6b87d68c6fb)|
|df_usbcon.png|![df_usbcon](https://github.com/muonato/silta/assets/43796235/31dc63c4-2aba-4eb3-aeff-125c52202d9c)|
|df_usbkey.png|![df_usbkey](https://github.com/muonato/silta/assets/43796235/b18756a4-1238-4716-b8d9-6a9ae63dfec7)|
|df_videocam.png|![df_videocam](https://github.com/muonato/silta/assets/43796235/c44e6451-16c1-4855-b16e-1a6afa0cb733)|
|df_video.png|![df_video](https://github.com/muonato/silta/assets/43796235/58a55593-746e-4e97-8df2-3373d04525b7)|
|df_watch.png|![df_watch](https://github.com/muonato/silta/assets/43796235/f4075bb7-d051-4d1e-b962-277fd0d1f85b)|
|df_wifi.png|![df_wifi](https://github.com/muonato/silta/assets/43796235/e3ba9406-3870-4df6-a9e8-37cdaa358419)|
|df_wireless.png|![df_wireless](https://github.com/muonato/silta/assets/43796235/87e22baa-13b3-45f4-9218-75e9b6978b46)|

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