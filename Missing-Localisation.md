# Missing Localisation

Sometimes you might encounter places in the UI that have strange all uppercase titles (e.g. TOOLBAR_ACTION_PASTE). This is due to a missing translation for you language. The Maintainer are able to keep the German and English versions updates without and issue but other languages require updates from the community. Those sometimes take very long and thus a language might get left behind for a long time.

If you encounter those issues you need to encore another language for MacPass. On macOS 10.15 there will be the possibility to set the language just for one application while keeping the system running another. On macOS 10.14 and below you only can set this via a launch argument. This requires starting MacPass from the command line or using other means to supply a launch argument.<a href="#fn1"><sup>1</sup></a>

To launch MacPass in German:

    /Applications/MacPass.app/Contents/MacOS/./MacPass -AppleLanguages "(de)"

<a id="fm1">1:</a> [Testing Specific Languages and Regions](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/TestingYourInternationalApp/TestingYourInternationalApp.html#//apple_ref/doc/uid/10000171i-CH7-SW2)