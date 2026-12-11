# evebox for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for evebox 0.32.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/jasonish/evebox
Help / documentation: https://github.com/jasonish/evebox
Publisher: fe2131-art

## Package contents

The submitted package (`evebox-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `evebox-fe2131art.lang`, `evebox-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: in the packaged SQLite mode EveBox makes no outbound connections of its own: no Elasticsearch is contacted, GeoIP is disabled (--disable-geoip, no GeoIP database is downloaded) and no update check, analytics or telemetry runs. Input required: this app does not run Suricata itself; put a Suricata eve.json in data/input in the app data folder (an empty one is created on first start) and EveBox imports its events into embedded SQLite; without it the viewer is empty and SQLite mode has no reporting. No fixed default credentials: a random admin password is generated on first start into data/config/initial-credentials.txt in the app data folder. HTTPS with a self-signed certificate, trusted LAN only, never expose it to the internet. Root-start exemption: the upstream image runs as root (no USER), its data directory is root-owned and it ships no privilege-drop tool (no setpriv, runuser or su)

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: in the packaged SQLite mode EveBox makes no outbound connections of its own: no Elasticsearch is contacted, GeoIP is disabled (--disable-geoip, no GeoIP database is downloaded) and no update check, analytics or telemetry runs. Input required: this app does not run Suricata itself; put a Suricata eve.json in data/input in the app data folder (an empty one is created on first start) and EveBox imports its events into embedded SQLite; without it the viewer is empty and SQLite mode has no reporting. No fixed default credentials: a random admin password is generated on first start into data/config/initial-credentials.txt in the app data folder. HTTPS with a self-signed certificate, trusted LAN only, never expose it to the internet.
