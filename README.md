# Velmivio 2.4.0
Official Kodi file manager source: https://velmivio-hub.github.io/

1. Install repository.velmivio-1.0.2.zip from the source.
2. Install from repository → Velmivio Repository → Program add-ons → Velmivio Wizard 2.4.0.
3. Open the Wizard → Install / update complete Velmivio.

The full installer registers the original public file-manager sources and 12 repository connectors, then installs 52 portable packages from publisher repositories and requests the 2 device-specific playback components through Kodi. It uses Kodi's own HTTP stack first, with validated HTTPS and native Kodi catalogue fallbacks. All 66 required components must be enabled before the wizard calls the native menu installer; missing packages are reported and retried without overwriting existing add-ons. A missing provider selected from the menu can be installed with its dependencies and opened after verification. No Windows scripts, copied Kodi database, credentials or public hosting of third-party packages. Kodi may show its native installation confirmations.

The earlier versions and backups remain available. Native shortcut and favourites configuration is retained. The source offers one repository ZIP; no separate menu or recovery ZIP is required for an online install. Upstream availability, Kodi versions and device-specific packages can vary. A clean-device runtime test is required.
