Beside the [`master`](https://github.com/airtower-luna/mod_gnutls/tree/master) branch, there are bunch of feature branches around. Old ones may get deleted after a while.

### Newer branches ###

The branches listed below are fully merged in `master` but may be useful if someone wants only fairly specific changes.

* [`client-verify-fix`](https://github.com/airtower-luna/mod_gnutls/tree/client-verify-fix) contains an important [security fix for TLS client authentication](https://github.com/airtower-luna/mod_gnutls/commit/5a8a32bbfb8a83fe6358c5c31c443325a7775fc2). It is based on `proxy-segfault-fix`, `split-testsuite` was merged before adding a test case to verify the patch.

* [`tls-proxy`](https://github.com/airtower-luna/mod_gnutls/tree/tls-proxy) adds support for TLS connections to back end servers when operating as a reverse proxy. `client-verify-fix` and `doc` are fully merged.

* [`new-gnutls-api`](https://github.com/airtower-luna/mod_gnutls/tree/new-gnutls-api) contains [improvements for private key loading](https://github.com/airtower-luna/mod_gnutls/commit/031acac9c6541034777f8917633164b51f6bd10a) pulled from [Nikos Mavrogiannopoulos' repository](https://github.com/nmav/mod_gnutls), using newer GnuTLS API (since 3.1.3). Merge conflicts with master have been resolved and `client-verify-fix` is fully merged.

### Old Branches ###

* [`doc`](https://github.com/airtower-luna/mod_gnutls/tree/doc) Small fixes to the documentation, based on the upstream master branch.

* [`proxy-segfault-fix`](https://github.com/airtower-luna/mod_gnutls/tree/proxy-segfault-fix) contains bug fixes that allow using mod_gnutls as a reverse proxy and TLS endpoint for client connections. Upstream claims support, but it is broken.

* [`split-testsuite`](https://github.com/airtower-luna/mod_gnutls/tree/split-testsuite), also based on `proxy-segfault-fix`, contains various improvements to the mod_gnutls test suite. Most importantly, test cases are run separately from the default make infrastructure, which makes it possible to successfully run the test suite when mod_gnutls is built without Monkeysphere support. Not running Monkeysphere services unless needed also speeds up the tests. Note that the `pem2openpgp` tool from Monkeysphere is still required to set up the test environment.
