Beside the [`master`](https://github.com/airtower-luna/mod_gnutls/tree/master) branch, there are bunch of feature branches around. Old ones may get deleted after a while.

### Newer branches ###

* [`debian-test`](https://github.com/airtower-luna/mod_gnutls/tree/debian-test): Some work to support Debian packaging. Might be rebased as needed.

### Old Branches ###

The branches listed below are fully merged in `master` and included in all releases since 0.7.

* [`client-verify-fix`](https://github.com/airtower-luna/mod_gnutls/tree/client-verify-fix) contains an important [security fix for TLS client authentication](https://github.com/airtower-luna/mod_gnutls/commit/5a8a32bbfb8a83fe6358c5c31c443325a7775fc2), and a test case to verify the patch.

* [`tls-proxy`](https://github.com/airtower-luna/mod_gnutls/tree/tls-proxy) adds support for TLS connections to back end servers when operating as a reverse proxy. `client-verify-fix` is fully merged.

* [`new-gnutls-api`](https://github.com/airtower-luna/mod_gnutls/tree/new-gnutls-api) contains [improvements for private key loading](https://github.com/airtower-luna/mod_gnutls/commit/031acac9c6541034777f8917633164b51f6bd10a) pulled from [Nikos Mavrogiannopoulos' repository](https://github.com/nmav/mod_gnutls), using newer GnuTLS API (since 3.1.3). Merge conflicts with master have been resolved and `client-verify-fix` is fully merged.
