## Factors
List of factors and possible counter-measures. (Brainstorm)

* Font list
* Addon/Plugin list
* Screen resolution / screen color depth
* User Agent
* Time Zone

### Font list

#### Flash font detection vs. Javascript font detection
There are two techniques of font detection in common browsers: 1. via Flash 2. via JavaScript. 
In practice almost all font profiling efforts use font detection via flash. Although JS allows font detection it is not suitable for retrieval of complete font lists supported by the browser. JS is good for checks if _a specific font_ is supported by the browser - generating a supported font list would need a very inefficient loop testing a big fontlist against the browser. Hence we will focus on technique 1 - flash.

#### Preventing font list profiling
##### 1. mocked font list
Show custom list of fonts (either random or union list of fonts)

##### 2. hiding the font list
Tweeking the flash implementation to hide the supported font list.

Hiding the systems font list from the flash plugin is possible by tweeking the `mms.cfg` configuration file of the respective flash implementation.

These settings are mad in the _Privacy and Security Settings File_ `mms.cfg`.
Finding the mms.cfg:
* Win7 64 `C:\Windows\SysWOW64\Macromed\Flash`
* Win `C:\WINDOWS\System32\Macromed\Flash`
* Mac `/Library/Application Support/Macromedia`
* Linux `/etc/adobe/`

Finding the mms.cfg in Chromes _Pepper Flash_:
As Chrome uses it's own Flash implementation called _Pepper Flash_ we need to treat Chrome seperatly.
* create or edit `mms.cfg` in ...
* Win `C:\Users\mpj\AppData\Local\Google\Chrome\User Data\Profile xx\Pepper Data\Shockwave Flash\System`
* Mac `/Users/mpj/Library/Application Support/Google/Chrome/Default/Pepper Data/Shockwave Flash/System`
* Linux `~/.config/google-chrome/Default/Pepper Data/Shockwave Flash/System`

Edit mms.cfg
* add or change `DisableDeviceFontEnumeration=1`
* restart Flashplugin and/or Browser
* test with Detection websites
Chrome
Da Chrome eine eigene Flash-Implementierung namens "Pepper Flash" nutzt, ist eine zusätzliche Konfiguration nötig.
Die Datei mms.cfg in folgendem Verzeichnis anlegen ("System" muss evtl. erstellt werden):
Win C:\Users\mpj\AppData\Local\Google\Chrome\User Data\Profile xx\Pepper Data\Shockwave Flash\System
Mac /Users/mpj/Library/Application Support/Google/Chrome/Default/Pepper Data/Shockwave Flash/System
Folgendes in die Datei schreiben DisableDeviceFontEnumeration=1 und speichern

## Links
### Fingerprint Checks 
* [EFF-Panotpiclick](https://panopticlick.eff.org/) 
* [Font detection script](http://font-detect.s3.amazonaws.com/index.html)

### Tracking & Anonymization
* [Wikipedia - Anonymität im Internet](http://de.wikipedia.org/wiki/Anonymit%C3%A4t_im_Internet)