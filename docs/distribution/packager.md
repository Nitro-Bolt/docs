# Packager
NitroBolt offers a program that converts projects into HTML files, zip archives, and executable programs for Windows, macOS, and Linux. It is available at https://packager.nitrobolt.org and directly in NitroBolt by navigating to File > Package project.

For information on warranty and liability, see [Commercial Use](commercial-use.md) and the [license](https://github.com/Nitro-Bolt/packager/blob/master/LICENSE).

## Using Offline
There are ways to use the NitroBolt Packager offline, which can be useful in various circumstances. We aim to update the offline packager about once per month.

Large assets such as Electron, NW.js, or WKWebView executables are not included in the offline packager and will be downloaded as needed. The packager will try to cache these files after you download them for the first time, so they should only have to be downloaded once.

### Desktop App
The NitroBolt desktop app comes with an offline version of the packager. Access it by pressing File > Package project. The built-in packager will automatically load the project you have open in the editor.

### Standalone HTML
If you can't or don't want to download the desktop app, you can download the standalone HTML versions from GitHub instead. Visit https://github.com/Nitro-Bolt/packager/releases and download `nitrobolt-packager-standalone-x.x.x.html` under "Assets" from the top release (`x.x.x` should be replaced with the release version).

### Web App
https://packager.nitrobolt.org is a web app that tries to function offline after loading it once. This is experimental, and we do not recommend relying on this.
