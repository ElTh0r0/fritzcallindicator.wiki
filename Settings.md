## General settings
![General](https://github.com/user-attachments/assets/3d61accb-3997-4a83-a1c9-a24997555416)
* Start with system: En-/disable autostart FritzCallIndicator with the system
* Country code: Your telephone country code
* **Since v0.11.0:** Area code: Your area code (needed for resolving numbers of outgoing calls in your home town)
* Own phone numbers: If you have multiple phone numbers, you can register them alongside a description. This description is displayed in the pop-up call notification, helping you to identify which phone line the call arrived on.
* Call history:
  * Max. number of calls: Define how many calls shall be shown in the call history
  * Show max. last X days: Define how far back in time the call history should go
  * **Since v0.11.0:** En-/disable if outgoing calls shall be shown in the call history
  * **Since v0.11.0:** En-/disable if rejected calls shall be shown in the call history
* Notification sound: En-/disable call notification sound. Add a *.wav/*.mp3/*.ogg/*.oga sound file.
* Popup timeout (sec): Define how long the call popup notification shall be shown

## Fritz!Box settings
![FritzBox](https://github.com/user-attachments/assets/43f24335-566a-408d-a13f-4fd5e6374c2d)
* Host name: Host name or IP address of your Fritz!Box (usually `fritz.box`)
* Call monitor port: The call monitor port of your Fritz!Box (usually `1012`)
* TR064 port: The TR-064 port of your Fritz!Box; this is required for phone book and call history access (usually `49000`)
* User name: User which was specifically created for TR-064 access (see [Prepare your Fritz!Box](https://github.com/ElTh0r0/fritzcallindicator/wiki/Prepare-your-Fritz!Box))
* Password: Password of above user
* Connection retry (sec): If the connection to the Fritz!Box is lost, specify how long you want to wait before attempting to reconnect.
* Fritz!Box phone books: Select the Fritz!Box phone books to be used for resolving caller numbers.

**Attention:** When FritzCallIndicator is started for the first time, no Fritz!Box phone books are listed. First, specify the user name and password above and restart the application!

## Additional number resolution
![Resolvers](https://github.com/user-attachments/assets/87f5cab1-e323-4d4c-bbfb-4b70b8d54540)
* Thunderbird address books: Select Thunderbird SQLite address book. Clicking '+' causes the application to automatically try to locate your Thunderbird profile folder.
* CardDAV address book: Specify your CardDAV remote URL (e.g. Nextcloud, OwnCloud, etc.) together with user and password for authentication.
  * Usual URL structure: `https://[your provider]/remote.php/dav/addressbooks/users/[your user name]/[address book]/`
  * If your provider supports it, it is highly recommended that you use an 'Application Password' instead of your usual credentials, as special characters in passwords can sometimes cause connection issues.
* Online number resolution: En-/disable online telecommunications directories to reverse lookup the number of the incoming caller.
  * Currently only two German telecommunications directories are included. If you want to add further resolvers, see the [existing online resolvers](https://github.com/ElTh0r0/fritzcallindicator/tree/main/data/online_resolvers) and use it as basis for new ones. Pull requests for adding new resolvers are highly welcome!
  * **Since v0.9.0:** Custom online resolvers can be copied into `~/.config/fritzcallindicator/online_resolvers/` (Linux) or `C:\Users\<USER>\AppData\Local\FritzCallIndicator\online_resolvers` (Windows) and after restarting the application, the custom resolver can be selected in the settings.
  * **Since v0.9.0**: Custom area code files can be copied into `~/.config/fritzcallindicator/area_codes/` (Linux) or `C:\Users\<USER>\AppData\Local\FritzCallIndicator\area_codes` (Windows) and after restarting the application, the custom area codes are loaded and automatically used. The area code file is a simple CSV, see the [existing area codes](https://github.com/ElTh0r0/fritzcallindicator/tree/main/data/area_codes) as sample. File naming convention: countryCode_isoCode.csv - e.g. `0049_DE.csv`