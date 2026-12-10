# Kestra for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Kestra](https://github.com/kestra-io/kestra)
— YAML-defined workflows, scheduling and
execution monitoring —
for TerraMaster NAS devices running TOS 7.0+.

Single container with no external database; the
embedded H2 database, local storage and
downloaded plugins stay in the app data folder.
The embedded setup is for evaluation and local
use, not production. No plugins are bundled:
they are fetched from Maven Central on first
use. There is no Docker socket or Docker task
runner; flows run inside the container and can
execute arbitrary code, so trusted users only.
Sign in as `admin@nas.local` with the random
password generated on first start in
`admin-password.txt` in the data folder: keep
the folder private. Packaged from the official
Docker Hub slim image, `kestra/kestra:v2.0.15-slim`
(amd64 + arm64).

## License

Kestra is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so use
it only on a trusted LAN and never expose it to
the internet. The first download is about 250 MB.

## Package contents

The submitted package
(`kestra-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `kestra-fe2131art.lang`
and `kestra-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
