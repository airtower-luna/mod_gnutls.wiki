The mod_gnutls repository contains configuration for Gitpod, in case
you prefer to work with an online development environment.

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/airtower-luna/mod_gnutls)

Two notes on working on mod_gnutls with Gitpod:

* If you make a change to the build system or add C source files, you
  will need to run `make clean && bear make` to recreate the
  `compile_commands.json` file (see
  [Bear](https://github.com/rizsotto/Bear)), which the Theia IDE needs
  to correctly analyze the C sources via clangd.

* The Gitpod development container is based on Ubuntu, so the setup
  does not include SoftHSM. [Ubuntu currently disables the SoftHSM
  test in their package build because it causes
  segfaults](http://changelogs.ubuntu.com/changelogs/pool/universe/m/mod-gnutls/mod-gnutls_0.9.0-1.1ubuntu1/changelog). If
  you want to work on PKCS#11 support I'm afraid you'll have to either
  set up a non-Ubuntu environment, or compile SoftHSM yourself.
