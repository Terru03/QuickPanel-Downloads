# Quick Panel 2.5.1 for Windows x64

This maintenance release improves WebView2 tab lifetime, update safety, and
recovery. The portable ZIP includes the .NET 10 runtime and updater.
Microsoft Edge WebView2 Runtime is required.

## Update from 2.5.0

Open **Settings → Updates → Check for updates**, choose **Download update**,
and confirm installation. The updater is designed to restart Quick Panel and
keep the existing profile and settings directories. The ZIP passed automated
update and rollback checks with synthetic profile data. The live Windows
restart, website sign-in retention, and interrupted recovery checks remain
unverified. Websites control the expiry of their own sessions.

With the default update source, the app reads the latest stable release from
GitHub. Startup checks run if **Check for updates on startup** is enabled.

## Changes

- Presets and per-tab controls for pausing or unloading eligible web tabs.
  Known AI pages, edited pages, and active downloads get protection.
- Explicit retry after a WebView2 failure, using the existing browser profile.
  Closed tabs release stale focus. Attachment downloads keep the original page
  and native download dialog available. A stale profile cache no longer stops startup
  after the profile was moved.
- Visible-only memory and CPU readings in Settings, including private bytes.
  Hidden panels pause optional work.
- SHA-256 verification before extracting update downloads. The updater
  retains its guarded rollback and recovery path.

## Portable download

The Windows x64 ZIP is unsigned. Use `SHA256SUMS.txt` to check the ZIP before
extracting it for a new installation. Run `QuickPanel.exe --preview` for a test
instance with separate settings and browser data.

Direct upgrades from AIQuickPanel 2.4.x have no verified GUI upgrade path
in this release. Keep your existing installation and profile data.

## Screenshots and source

See the [2.5.1 preview screenshots](media/2.5.1/README.md). The public source tree
continues to show the 2.5.0 snapshot. Download the 2.5.1 Windows ZIP for the
current build.
