# Velmivio 2.4.4
Official Kodi file manager source: https://velmivio-hub.github.io/

1. Install repository.velmivio-1.0.5.zip from the source.
2. Install from repository → Velmivio Repository → Program add-ons → Velmivio Wizard 2.4.4.
3. Kodi installs the included Velmivio Navigation dependency automatically. Open the Wizard → Install / update complete Velmivio.
4. Accept the completion notice. Kodi shuts down safely using its own Quit command. Reopen normally and keep the installed skin if Kodi asks.

The Wizard is a native Python script-only Program add-on: it no longer has a video plugin extension or a shared URL with media navigation. A separate media-only plugin handles TV, favourites and their parent/back paths, with no route to the installation dialog. This removes the conflict on a clean Kodi install. Existing menu actions are migrated without resetting custom shortcuts. Each selection from Home starts a fresh directory visit, and the media root always offers a navigable list instead of automatically reopening Home. Native Back still works for Velmivio sections; the root also has an explicit Home item. Reopen Kodi once after an existing installation updates.

The full installer registers the original public file-manager sources and 12 repository connectors, then installs 52 portable packages from publisher repositories and requests the 2 device-specific playback components through Kodi. The navigation companion is an additional required component (67 total). All required components must be enabled before the wizard applies the native menu. The skin is downloaded separately at the end with byte progress, time limits, checksum validation, free storage checks, reusable cache and HTTP Range resume when supported. Existing add-ons and settings are kept. Kodi's native package installer is a fallback. A one-time startup service finalizes real skin activation on the next launch. No CMD, force-kill or persistent downloader. If interrupted before completion, the next startup offers to resume.

Missing providers can be installed from the menu on demand. No copied Kodi databases, credentials or public hosting of third-party packages. Kodi may show native installation and skin-change confirmations. Upstream availability, Kodi versions and device-specific packages can vary. Clean-device runtime testing is required. Previous releases remain available.
