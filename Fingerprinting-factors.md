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
<details to come>


## Links
### Fingerprint Checks 
* [EFF-Panotpiclick](https://panopticlick.eff.org/) 
* [Font detection script](http://font-detect.s3.amazonaws.com/index.html)

### Tracking & Anonymization
* [Wikipedia - Anonymität im Internet](http://de.wikipedia.org/wiki/Anonymit%C3%A4t_im_Internet)
