# shelf for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for shelf 0.127.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/dgahagan/shelf
Help / documentation: https://github.com/dgahagan/shelf
Source repository: https://github.com/fe2131-art/tos-shelf
Publisher: fe2131-art

## Package contents

The submitted package (`shelf-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `shelf-fe2131art.lang`, `shelf-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-shelf#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-shelf (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external connection is made by default at startup. When you scan or search, Shelf looks up metadata and cover art from public catalogs (Open Library, Google Books, Hardcover, national bibliographies, MusicBrainz, TMDb, IGDB, BoardGameGeek and similar), sending the barcode, ISBN or title you entered. Photo Intake AI vision and paid integrations stay off until you configure a provider and API key yourself in Settings; only then are photos or queries sent to that provider. The catalog, covers, keys and certificate stay in the app data folder only. Root-start exemption: the upstream entrypoint must start as root to give /data to the shelf user (uid 1000) and generate the self-signed TLS certificate, then drops privileges with gosu; the app itself runs as uid 1000, not root

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external connection is made by default at startup. When you scan or search, Shelf looks up metadata and cover art from public catalogs (Open Library, Google Books, Hardcover, national bibliographies, MusicBrainz, TMDb, IGDB, BoardGameGeek and similar), sending the barcode, ISBN or title you entered. Photo Intake AI vision and paid integrations stay off until you configure a provider and API key yourself in Settings; only then are photos or queries sent to that provider. The catalog, covers, keys and certificate stay in the app data folder only.
