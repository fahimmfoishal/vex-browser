# VEX Browser

A fast, private Windows browser with a built-in video downloader, Internet
Download Manager (IDM) support, and YouTube ad blocking.

## Updates

VEX updates itself. Every installed copy checks `update.json` in this
repository; when a new version is published here, an update popup appears
inside VEX and one click installs it. No reinstalling, ever.

`VEX_Browser.new.exe.b64` is the current update package (the browser exe,
base64-encoded). VEX downloads it, verifies its SHA-256 against
`update.json`, and swaps itself on restart.
