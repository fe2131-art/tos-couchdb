# Apache CouchDB for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apache CouchDB](https://github.com/apache/couchdb)
— a document database that stores, queries and
replicates JSON documents via an HTTP JSON API, with
the Fauxton web UI — for TerraMaster NAS devices
running TOS 7.0+.

Single container, single node. Packaged from the
official Apache CouchDB container image,
`couchdb:3.5.3`. Databases stay in the TOS data
folder.

## License

Apache CouchDB is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Admin user `admin`; the password is generated on
first start and saved as `.admin_password` in the
data folder. Read it to sign in to Fauxton
(`/_utils/`) and run the one-time setup. The
connection is plain HTTP, so use it only on a trusted
LAN, never expose it to the internet.

## Package contents

The submitted package
(`couchdb-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`couchdb-fe2131art.lang` and `couchdb-fe2131art.svg`.
Run `python3 build_packages.py` to rebuild both
packages deterministically; the resulting sha256
values match the submitted release assets.

## Links

- Apache CouchDB project:
  https://github.com/apache/couchdb
- TerraMaster developer portal:
  https://developer.terra-master.com

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-couchdb#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
