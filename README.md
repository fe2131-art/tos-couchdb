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
