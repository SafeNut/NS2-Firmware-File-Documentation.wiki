Welcome to the NS2-Firmware-File-Documentation wiki!

Here you will find information about the Firmware file layout for the switch 2 version 23.0.1

See also:[Switchbrew docs](https://switchbrew.org/wiki/Switch_2:_Title_list). this currently contains some additional information not listed here, I have added the title ids for exefs here

The following is a list of the IDs of firmware modules. As well as if they contain `exefs` and/or `romfs` directories, and some information about what it is, or could be

0400000000000006 - `exefs` - `usb.gen2`

0400000000000008 - `exefs` - `boot2.ProdBoot`

0400000000000009 - `exefs` - `settings`

040000000000000a - `exefs` - `Bus`

040000000000000b - `exefs` - `bluetooth.gen2`

040000000000000c - `exefs` - `bcat`

040000000000000e - `exefs` - `friends`

040000000000000f - `exefs` - `nifm`

0400000000000010 - `exefs` - `ptm.prod`

0400000000000012 - `exefs` - `bsdsocket`

0400000000000013 - `exefs` - `hid`

0400000000000014 - `exefs` - `audio`

0400000000000015 - `exefs` - `LogManager.Prod`

0400000000000016 - `exefs` - `wlan.autogen`

0400000000000018 - `exefs` - `ldn`

0400000000000019 - `exefs` - `nvservices`

040000000000001a - `exefs` - `pcv`

040000000000001b - `exefs` - `capmtp`

040000000000001d - `exefs` - `pcie`

040000000000001e - `exefs` - `account`

040000000000001f - `exefs` - `ns`

0400000000000020 - `exefs` and `romfs` - `nfc` Likely amiibo related data

0400000000000021 - `exefs` - `psc`

0400000000000022 - `exefs` - `capsrv`

0400000000000023 - `exefs` - `am`

0400000000000024 - `exefs` - `ssl`

0400000000000025 - `exefs` - `nim`

040000000000002b - `exefs` - `erpt`

040000000000002e - `exefs` - `pctl`

040000000000002f - `exefs` - `npns`

0400000000000030 - `exefs` - `eupld`

0400000000000031 - `exefs` - `glue`

0400000000000032 - `exefs` - `eclct`

0400000000000033 - `exefs` - `es`

0400000000000034 - `exefs` - `fatal`

0400000000000035 - `exefs` - `grc`

0400000000000036 - `exefs` - `creport`

0400000000000037 - `exefs` - `ro`

0400000000000039 - `exefs` - `sdb`

040000000000003a - `exefs` - `migration`

040000000000003c - `exefs` - `jpegdec`

040000000000003e - `exefs` - `olsc`

0400000000000042 - `exefs` - `pgl`

0400000000000045 - `exefs` - `omm`

0400000000000046 - `exefs` - `eth`

0400000000000047 - `exefs` - `imf`

040000000000004a - `exefs` - `chat`

040000000000004d - `exefs` - `lrp`

040000000000004f - `exefs` - `nvkernel`

0400000000000050 - `exefs` - `ngc`

0400000000000052 - `exefs` - `cmptldr`

0400000000000062 - `exefs` - `gc`

0400000000000063 - `exefs` - `vi2.autogen`

0400000000000065 - `exefs` - `host1x`

0400000000000070 - `exefs` - `camera.autogen`

0400000000000071 - `exefs` - `capsrv2`

0400000000000072 - `exefs` - `adraw`

0400000000000080 - `exefs` - `gsvm`

0400000000000081 - `exefs` - `gsv1`

0400000000000083 - `exefs` - `gsv3`

0400000000000084 - `exefs` - `gsv4`

0400000000000088 - `exefs` - `speech`

0400000000000089 - `exefs` - `sdcard`

040000000000008d - `exefs` - `tsec.autogen`

0400000000000800 - `romfs` - SSL Certificate information

0400000000000802 - `romfs` - SRGB .dat files

0400000000000803 - `romfs` - Browser Applet
> buildinfo.dat dating this build at `2026-08-21 11:00` 

0400000000000804 - `romfs` - Legal + Health and Safety

0400000000000806 - `romfs` - blacklisted words

0400000000000807 - `romfs` - SSID List - 51 entries

0400000000000812 - `romfs` - `nintendo_udsg-r_ko_003.bfttf` - unknown

0400000000000813 - `romfs` - `nintendo_udjxh-db_zh-tw_003.bfttf` - unknown

0400000000000814 - `romfs` - `nintendo_udsg-r_ext_zh-cn_003.bfttf` & `nintendo_udsg-r_org_zh-cn_003.bfttf` - unknown

0400000000000818 - `romfs` - Variable table file called "file"
> Some interesting variables here like "redirected_rom_storage_id_for_debug" and "debug_console_mode" perhaps with FS you could do some fun stuff

040000000000081d - `romfs` - Error message templates. leftover message `A system error has occurred.
Please inform a staff member.` - Maybe this shows up in debug mode?

040000000000081e - `romfs` - Contains the controller icons that appear in the bottom left of the home menu and in applets

0400000000000822 - `romfs` - Controller & touchscreen drivers & information

0400000000000823 - `romfs` - unknown format, 97 compressed files and a `version.dat` containing the letter `F`

0400000000000826 - `romfs` - version file - unknown use

0400000000000827 - `romfs` - contains file named `ApplicationId` mine containins `0x01003a400c3da000` the AppId for YouTube (possible blocklist of apps that have been installed?)

[0400000000000828](https://github.com/SafeNut/NS2-Firmware-File-Documentation/wiki/blacklisted-titles) - `romfs` - blacklist.json with AppId's of apps that will not open, marked as either `Prohibited`, `ApplicationUpdateRequired`, or `SystemUpdateRequired`

0400000000000832 - `romfs` - DP2HDMI firmware & `Muelle.dfu` dfu seems to be a recovery mode of sorts

0400000000000833 - `romfs` - folders for each language containing 5 files in the `.a` format - unknown

0400000000000834 - `romfs` - Variable table for supported hardware features such as screen resolution and vr support

0400000000000835 - `romfs` - Error Codes

0400000000000836 - `romfs` - some `EEPROM` files, `BT` & `Wifi` 'ram code' notable `for_QA_tool` wifi ram code

0400000000000837 - `exefs` - `CompatibilityPa`

040000000000083a - `romfs` - `nintendo_udsg-r_std_004.bfttf`

040000000000083b - `romfs` - `nintendo_udsg-db_std_004.bfttf`

040000000000083c - `romfs` - `nintendo_udsg-r_ko_004.bfttf`

040000000000083d - `romfs` - `nintendo_udsg-db_ko_004.bfttf`

040000000000083e - `romfs` - `nintendo_udsg-r_zh-tw_004.bfttf`

040000000000083f - `romfs` - `nintendo_udsg-db_zh-tw_004.bfttf`

0400000000000840 - `romfs` - `nintendo_udsg-r_ext_zh-cn_004.bfttf` & `nintendo_udsg-r_org_zh-cn_004.bfttf`

0400000000000841 - `romfs` - `nintendo_udsg-db_ext_zh-cn_004.bfttf` & `nintendo_udsg-db_org_zh-cn_004.bfttf`

0400000000000842 - `romfs` - `nintendo_ext_004.bfttf`

0400000000000843 - `exefs` - `CompatibilityPa`

0400000000000844 - `romfs` - face detection & selfie segmentation `.engine` files

0400000000000846 - `romfs` - blank `dummy` file (literally does nothing?)

0400000000000847 - `romfs` - `MiiBody.dat` & shader files

0400000000000848 - `romfs` - contains `ApplicationCompatibilityInfo.json
> 997 entries for switch 1 games and compatibility features to be enabled. YouTube is in the list despite being blacklisted

0400000000000849 - `romfs` - more SRGB .dat files

***
# TTS Voice data

040000000000084a - `romfs` - `data-hikari` `data-takeru` Japanese

040000000000084b - `romfs` - `data-ashley` `data-james` English US

040000000000084c - `romfs` - `data-louis` `data-roxane` fr-FR 

040000000000084d - `romfs` - `data-lena` `data-tim` pt-BR

0400000000000853 - `romfs` - `data-bridget` `data-hugh` `/data-common/dict-bre/` en-GB

0400000000000855 - `romfs` - `data-francisco` `data-violeta` `/data-common/dict-spa/` es-MX Spanish

***

0400000000000858 - `romfs` - unknown format, 97 compressed files and a `version.dat` containing the letter `F`

0400000000000859 - `romfs` - eShop URL and key **DO NOT SHARE THIS WITH ANYONE**

040000000000085a - `romfs` - `ProductLogo.bin` & `ProductLogoMeta.bin` - unknown use

[040000000000085b](https://github.com/SafeNut/NS2-Firmware-File-Documentation/wiki/040000000000085b-overridden-pronunciations-for-TTS) - `romfs` - TTS Over written words 
> this contains entries in some languages `such as "ja"` for a few systems not present on the switch or switch 2 such as the Wii, Wii U, and 3DS. it is possible this means those systems are planned to be added to NSO but it can also mean nothing

040000000000085c - `romfs` - `GameCardConfigurationData.bin`

040000000000085d - `exefs` - `BrowserCoreDll`

0400000000000860 - `romfs` - `NintendoSwitch2CameraFirmware.bin`

0400000000000866 - `romfs` - Variable table for supported hardware features such as screen resolution and vr support

0400000000001000 - `exefs` & `romfs`- `SystemApplet` Home Menu

0400000000001001 - `exefs` & `romfs` - `PinApplet` Enter Pin

0400000000001003 - `exefs` & `romfs` - `ControllerApplet` Controller Applet

0400000000001005 - `exefs` & `romfs` - `ViewerApplet`

0400000000001007 - `exefs` & `romfs` - `AccountApplet` 

0400000000001008 - `exefs` & `romfs` - `TextEditor`

0400000000001009 - `exefs` & `romfs` - `MiiEditApplet` 
> contains the three Mii Maker themes at `/romfs/Sound/Resource/Stream/` enjoy jamming to them

040000000000100c - `exefs` & `romfs` - `OverlayApplet` Likely for overlay when holding *home* button

040000000000100d - `exefs` & `romfs` - `AlbumApplet` Album

040000000000100e - `exefs` & `romfs` - `SettingApplet` Settings

040000000000100f - `exefs` & `romfs` - `offlineweb.bfsar` in `/romfs/sound/`
> build info dates this `2026-08-21 10:46`

0400000000001013 - `exefs` & `romfs` - `MyPageApplet` Likely User

0400000000001015 - `exefs` & `romfs` - `MaintenenceApplet` 

0400000000001041 - `exefs` & `romfs` - `NxSwkbdApplet` 

0400000000001042 - `exefs` & `romfs` - `NxSwkbd` `/romfs/sound/systemweb.bfsar/`
> build info dates this `2026-08-21 11:00`

0400000000001043 - `exefs` & `romfs` - `LibAppletWeb` `/romfs/sound/openweb.bfsar/`
> build info dates this `2026-08-21 10:55`

0400000000001045 - `exefs` & `romfs` - `NewsApplet`

0400000000001048 - `exefs` & `romfs` - `SplayApplet` (gameshare?)

040000000000104b - `exefs` & `romfs` - `offlineweb.bfsar` in `/romfs/sound/`
> build info dates this `2026-08-21 10:51`

040000000000104d - `exefs` & `romfs` - `HdrApplet` HDR Configuration

0400000000001054 - `exefs` & `romfs` - `VgcApplet` Virtual Game Card Applet

040000000000b240 - `exefs` - `htc.stub`