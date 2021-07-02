## Installation

To install simply extract the folder anywhere and add its *bin* folder to Windows' **PATH** environment variable.

### Downloads

[Windows x86](https://github.com/TingPing/hexchat-javascript/releases/download/0.3/mozjs-1.8.5_x86.7z)

[Windows x64](https://github.com/TingPing/hexchat-javascript/releases/download/0.3/mozjs-1.8.5_x64.7z)
> Note: 64bit is unsupported by Mozilla so it may have more issues.

## Building

> Note: End users don't require building

Mozilla neither provides builds built against msvc11 nor 64bit builds for Windows, so you must manually build them on Windows.

1. Download the [source](http://ftp.mozilla.org/pub/mozilla.org/js/js185-1.0.0.tar.gz) (We are using an older version to stay in sync with linux distros)
2. Setup [Mozilla-build](http://ftp.mozilla.org/pub/mozilla.org/mozilla/libraries/win32/MozillaBuildSetup-Latest.exe) (And [Visual Studio](https://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop))
3. Follow their [Spidermonkey Instructions](https://developer.mozilla.org/en-US/docs/SpiderMonkey/Build_Documentation) (You must apply this [patch](https://gist.github.com/TingPing/4e8ec71521f191578016) and ```./configure --target=x86_64-pc-mingw32``` for 64bit)

