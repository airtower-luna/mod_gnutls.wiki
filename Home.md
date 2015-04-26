This repository is forked from the upstream [mod_gnutls](https://mod.gnutls.org/) repository at `https://mod.gnutls.org/git/mod_gnutls`. Patches are welcome!

### Changes ###

Major changes relative to upstream are listed below. If you want to see every detail, feel free to check the [commit log](https://github.com/airtower-luna/mod_gnutls/commits/master)!

* **Security fix** for a serious problem with TLS client authentication ([CVE-2015-2091](https://security-tracker.debian.org/tracker/CVE-2015-2091)), details in the [commit message](https://github.com/airtower-luna/mod_gnutls/commit/5a8a32bbfb8a83fe6358c5c31c443325a7775fc2).

* Various bug fixes that make reverse proxy operation possible (the upstream code segfaults)

* The test suite has been modularized and sped up by replacing waiting for fixed times with proper locking and background operation. Modularization makes it possible to successfully run the test suite when mod_gnutls is built without Monkeysphere support. Note that the `pem2openpgp` tool from Monkeysphere is still required to set up the test environment.

* Support for TLS connections to back end servers when operating as a reverse proxy. X.509 authentication only at the moment.

* [Improvements for private key loading](https://github.com/airtower-luna/mod_gnutls/commit/031acac9c6541034777f8917633164b51f6bd10a) including **PKCS #11 support** for X.509 keys and certificates pulled from [Nikos Mavrogiannopoulos' repository](https://github.com/nmav/mod_gnutls), using newer GnuTLS API (since 3.1.3).

### Documentation ###

The module documentation is in the source tree under [`docs/mod_gnutls_manual.mdwn`](https://github.com/airtower-luna/mod_gnutls/blob/master/docs/mod_gnutls_manual.mdwn), GitHub's markdown rendering makes online reading fairly convenient. For [installation](https://github.com/airtower-luna/mod_gnutls/blob/master/README) and [testing](https://github.com/airtower-luna/mod_gnutls/blob/master/test/README) there are README files.
