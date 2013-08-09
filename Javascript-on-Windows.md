##Installation
To install simply extract the folder anywhere and its *bin* folder to Windows' **PATH** environment variable.

###Downloads
[Windows x86](https://github.com/TingPing/hexchat-javascript/releases/download/0.3/mozjs-1.8.5_x86.7z)

[Windows x64](https://github.com/TingPing/hexchat-javascript/releases/download/0.3/mozjs-1.8.5_x64.7z)
>Note: 64bit is unsupported by Mozilla so it may have more issues.

##Building
>Note: End users don't require building

Mozilla neither provides builds built against msvc11 nor 64bit builds for Windows, so you must manually build them on Windows.

1. Download the [source](http://ftp.mozilla.org/pub/mozilla.org/js/js185-1.0.0.tar.gz) (We are using an older version to stay in sync with linux distros)
2. Setup [Mozilla-build](http://ftp.mozilla.org/pub/mozilla.org/mozilla/libraries/win32/MozillaBuildSetup-Latest.exe)
3. Follow their [Spidermonkey Instructions](https://developer.mozilla.org/en-US/docs/SpiderMonkey/Build_Documentation) (The project must be patched to support msvc11 and use ml64.exe on 64bit build)

