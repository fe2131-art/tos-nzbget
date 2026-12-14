# nzbget for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nzbget 26.3,
packaged unmodified from the official upstream Docker image.
Official site: https://nzbget.com/
Help / documentation: https://nzbget.com/documentation/
Source repository: https://github.com/fe2131-art/tos-nzbget
Publisher: fe2131-art

## Package contents

The submitted package (`nzbget-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nzbget-fe2131art.lang`, `nzbget-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nzbget#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nzbget (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package makes no automatic external calls: the automatic update check is disabled at first start (UpdateCheck=none), and NZBGet sends no telemetry. Downloading is the app's core function and requires a Usenet (NNTP) server account that you provide in Settings > News-Servers; NZBGet then connects to that server (usually port 563 with TLS) and sends it your download requests and the credentials you entered. If you configure RSS feeds or indexers, it fetches NZB files only from the URLs you enter. The web UI has no fixed default password: the initial password is randomly generated at first start and saved in the data folder. Keep port 19135 on a trusted LAN only.

## Licence

Upstream licence: GPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package makes no automatic external calls: the automatic update check is disabled at first start (UpdateCheck=none), and NZBGet sends no telemetry. Downloading is the app's core function and requires a Usenet (NNTP) server account that you provide in Settings > News-Servers; NZBGet then connects to that server (usually port 563 with TLS) and sends it your download requests and the credentials you entered. If you configure RSS feeds or indexers, it fetches NZB files only from the URLs you enter. The web UI has no fixed default password: the initial password is randomly generated at first start and saved in the data folder. Keep port 19135 on a trusted LAN only.
