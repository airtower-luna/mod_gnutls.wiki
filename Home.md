This repository is forked from the upstream [mod_gnutls](https://mod.gnutls.org/) repository at `https://mod.gnutls.org/git/mod_gnutls`.

The following branches are currently available:

* [`proxy-segfault-fix`](https://github.com/airtower-luna/mod_gnutls/tree/proxy-segfault-fix) contains bug fixes that allow using mod_gnutls as a reverse proxy and TLS endpoint for client connections. Upstream claims support, but it is broken.

* [`tls-proxy`](https://github.com/airtower-luna/mod_gnutls/tree/tls-proxy) is based on `proxy-segfault-fix` and adds support for TLS connections to back end servers when operating as a reverse proxy. While some things work, this is still a work in progress, in particular server certificates are not verified.

* [`split-testsuite`](https://github.com/airtower-luna/mod_gnutls/tree/split-testsuite), also based on `proxy-segfault-fix`, contains various improvements to the mod_gnutls test suite. Most importantly, test cases are run separately from the default make infrastructure, which makes it possible to successfully run the test suite when mod_gnutls is built without Monkeysphere support. Not running Monkeysphere services unless needed also speeds up the tests. Note that the `pem2openpgp` tool from Monkeysphere is still required to set up the test environment.

* [`doc`](https://github.com/airtower-luna/mod_gnutls/tree/doc) Small fixes to the documentation, based on the upstream master branch.

Patches are welcome!