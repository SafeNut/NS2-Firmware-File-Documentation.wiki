Welcome to the NS2-Firmware-File-Documentation wiki!

Here you will find information about the Firmware file layout for the switch 2 version 23.0.1

The following is a list of the IDs of firmware modules. As well as if they contain `exefs` and/or `romfs` directories, and some information about what it is, or could be

0400000000000006 - `exefs` - unknown

0400000000000008 - `exefs` - unknown

0400000000000009 - `exefs` - unknown

040000000000000a - `exefs` - unknown

040000000000000b - `exefs` - unknown

040000000000000c - `exefs` - unknown

040000000000000e - `exefs` - unknown

040000000000000f - `exefs` - unknown

0400000000000010 - `exefs` - unknown

0400000000000012 - `exefs` - unknown

0400000000000013 - `exefs` - unknown

0400000000000014 - `exefs` - unknown

0400000000000015 - `exefs` - unknown

0400000000000016 - `exefs` - unknown

0400000000000018 - `exefs` - unknown

0400000000000019 - `exefs` - unknown

040000000000001a - `exefs` - unknown

040000000000001b - `exefs` - unknown

040000000000001d - `exefs` - unknown

040000000000001e - `exefs` - unknown

040000000000001f - `exefs` - unknown

0400000000000020 - `exefs` and `romfs` - "ST21NFCD"

0400000000000021 - `exefs` - unknown

0400000000000022 - `exefs` - unknown

0400000000000023 - `exefs` - unknown

0400000000000024 - `exefs` - unknown

0400000000000025 - `exefs` - unknown

040000000000002b - `exefs` - unknown

040000000000002e - `exefs` - unknown

040000000000002f - `exefs` - unknown

0400000000000030 - `exefs` - unknown

0400000000000031 - `exefs` - unknown

0400000000000032 - `exefs` - unknown

0400000000000033 - `exefs` - unknown

0400000000000034 - `exefs` - unknown

0400000000000035 - `exefs` - unknown

0400000000000036 - `exefs` - unknown

0400000000000037 - `exefs` - unknown

0400000000000039 - `exefs` - unknown

040000000000003a - `exefs` - unknown

040000000000003c - `exefs` - unknown

040000000000003e - `exefs` - unknown

0400000000000042 - `exefs` - unknown

0400000000000045 - `exefs` - unknown

0400000000000046 - `exefs` - unknown

0400000000000047 - `exefs` - unknown

040000000000004a - `exefs` - unknown

040000000000004d - `exefs` - unknown

040000000000004f - `exefs` - unknown

0400000000000050 - `exefs` - unknown

0400000000000052 - `exefs` - unknown

0400000000000062 - `exefs` - unknown

0400000000000063 - `exefs` - unknown

0400000000000065 - `exefs` - unknown

0400000000000070 - `exefs` - unknown

0400000000000071 - `exefs` - unknown

0400000000000072 - `exefs` - unknown

0400000000000080 - `exefs` - unknown

0400000000000081 - `exefs` - unknown

0400000000000083 - `exefs` - unknown

0400000000000084 - `exefs` - unknown

0400000000000088 - `exefs` - unknown

0400000000000089 - `exefs` - unknown

040000000000008d - `exefs` - unknown

0400000000000800 - `romfs` - SSL Certificate information

0400000000000802 - `romfs` - SRGB .dat files

0400000000000803 - `romfs` - Browser Applet

buildinfo.dat dating this build at `2026-08-21 11:00` 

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

0400000000000822 - `romfs` - Paired Controller & touchscreen information

0400000000000823 - `romfs` - unknown format, 97 compressed files and a `version.dat` containing the letter `F`

0400000000000826 - `romfs` - version file - unknown use

0400000000000827 - `romfs` - contains file named `ApplicationId` containing `0x01003a400c3da000` AppId for YouTube (possible blocklist of apps that have been installed?)

0400000000000828 - `romfs` - blacklist.json with AppId's of apps that will not open, marked as either `Prohibited`, `ApplicationUpdateRequired`, or `SystemUpdateRequired`

0400000000000832 - `romfs` - DP2HDMI firmware & `Muelle.dfu` dfu seems to be a recovery mode of sorts

0400000000000833 - `romfs` - folders for each language containing 5 files in the `.a` format - unknown

0400000000000834 - `romfs` - Variable table for supported hardware features such as screen resolution and vr support

0400000000000835 - `romfs` - Error Codes

0400000000000836 - `romfs` - some `EEPROM` files, `BT` & `Wifi` 'ram code' notable `for_QA_tool` wifi ram code

0400000000000837 - `exefs` - compat files

040000000000083a - `romfs` - `nintendo_udsg-r_std_004.bfttf`

040000000000083b - `romfs` - `nintendo_udsg-db_std_004.bfttf`

040000000000083c - `romfs` - `nintendo_udsg-r_ko_004.bfttf`

040000000000083d - `romfs` - `nintendo_udsg-db_ko_004.bfttf`

040000000000083e - `romfs` - `nintendo_udsg-r_zh-tw_004.bfttf`

040000000000083f - `romfs` - `nintendo_udsg-db_zh-tw_004.bfttf`

0400000000000840 - `romfs` - `nintendo_udsg-r_ext_zh-cn_004.bfttf` & `nintendo_udsg-r_org_zh-cn_004.bfttf`

0400000000000841 - `romfs` - `nintendo_udsg-db_ext_zh-cn_004.bfttf` & `nintendo_udsg-db_org_zh-cn_004.bfttf`

0400000000000842 - `romfs` - `nintendo_ext_004.bfttf`

0400000000000843 - `exefs` - compat files

0400000000000844 - `romfs` - face detection & selfie segmentation `.engine` files

0400000000000846 - `romfs` - blank `dummy` file (literally does nothing?)

0400000000000847 - `romfs` - `MiiBody.dat` & shader files



to be cont.