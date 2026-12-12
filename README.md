# bonjourr for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bonjourr 22.1.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/victrme/Bonjourr
Help / documentation: https://bonjourr.fr/docs/
Source repository: https://github.com/fe2131-art/tos-bonjourr
Publisher: fe2131-art

## Package contents

The submitted package (`bonjourr-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bonjourr-fe2131art.lang`, `bonjourr-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-bonjourr#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-bonjourr (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the container only serves static files and sends nothing anywhere, but the page in each visitor's browser contacts the upstream Bonjourr services (services.bonjourr.fr and weather.bonjourr.fr) for background photos, weather (the configured city or, if enabled, browser geolocation coordinates, plus language and unit), quotes, link favicons, search suggestions (the typed query) and the font list; background images load from images.unsplash.com and chosen custom fonts from cdn.jsdelivr.net. Searches go to the search engine the user picks, and optional GitHub Gist synchronisation, only if the user enables it with their own token, sends settings to api.github.com. There is no authentication and the HTTP is unencrypted, so keep it on your trusted LAN only; settings, links and notes stay in each visitor's browser and nothing is stored on the NAS.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the container only serves static files and sends nothing anywhere, but the page in each visitor's browser contacts the upstream Bonjourr services (services.bonjourr.fr and weather.bonjourr.fr) for background photos, weather (the configured city or, if enabled, browser geolocation coordinates, plus language and unit), quotes, link favicons, search suggestions (the typed query) and the font list; background images load from images.unsplash.com and chosen custom fonts from cdn.jsdelivr.net. Searches go to the search engine the user picks, and optional GitHub Gist synchronisation, only if the user enables it with their own token, sends settings to api.github.com. There is no authentication and the HTTP is unencrypted, so keep it on your trusted LAN only; settings, links and notes stay in each visitor's browser and nothing is stored on the NAS.
