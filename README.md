# Velmivio 2.4.2
Official Kodi file manager source: https://velmivio-hub.github.io/

1. Install repository.velmivio-1.0.3.zip from the source, or update your existing repository.
2. Install from repository → Velmivio Repository → Program add-ons → Velmivio Wizard 2.4.2.
3. Open the Wizard → Install / update complete Velmivio.
4. Accept the completion notice. Kodi will shut down using its own Quit command. Reopen normally and keep the installed skin if Kodi asks.

Navigation fix: the native parent folder (..) returns to Home when it reaches the shared Velmivio media root. Video browsing never opens the installation dialog; intentional Program add-ons access remains. An existing installation only needs the Wizard update; the repository stays at 1.0.3.

The installer registers the original public file-manager sources and 12 repository connectors, then installs 52 portable packages from publisher repositories and requests the 2 device-specific playback components through Kodi. All 66 required components must be enabled before the wizard applies the native menu. The largest package, the skin, is downloaded separately at the end with byte progress, time limits, checksum validation, free storage checks, reusable cache and HTTP Range resume when supported. Existing add-ons and settings are kept. Kodi's native package installer is a fallback. A one-time startup service finalizes the real skin activation on the next launch; there is no live ReloadSkin during installation, Windows CMD, force-kill or persistent background downloader. If the app is interrupted before completion, the next startup offers to resume.

Missing providers can be installed from the menu on demand. No copied Kodi databases, credentials or public hosting of third-party packages. Kodi may show native installation and skin-change confirmations. Upstream availability, Kodi versions and device-specific packages can vary. Clean-device runtime testing is required. Previous releases remain available.
