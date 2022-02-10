Sometimes you might encounter places in the UI that have strange all uppercase titles (e.g. TOOLBAR_ACTION_PASTE). This is due to a missing translation for you language. The maintainer is able to keep the German and English versions updated without any issue but other languages require updates from the community. Those sometimes take very long and thus a language might get left behind for a long time.

If you encounter those issues you you can force MacPass to run in English or German. On macOS 10.15 and later it's possible to set the language just for one application while keeping the system running in another.<a href="#fn1"><sup>1</sup></a> On macOS 10.14 and below you only can set this via a launch argument. This requires starting MacPass from the command line or using other means to supply a launch argument.<a href="#fn2"><sup>2</sup></a>

To launch MacPass in English:

    /Applications/MacPass.app/Contents/MacOS/./MacPass -AppleLanguages "(en)"

<a id="fn1">1:</a> [Change Language & Region Apps preferences on Mac](https://support.apple.com/guide/mac-help/change-language-region-apps-preferences-mac-mchlddb13d65/10.15/mac/10.15)<br>
<a id="fn2">2:</a> [Testing Specific Languages and Regions](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/TestingYourInternationalApp/TestingYourInternationalApp.html#//apple_ref/doc/uid/10000171i-CH7-SW2)