# Cockpit for Ubuntu

Unofficial Ubuntu packages built from the upstream [Cockpit](https://github.com/cockpit-project/cockpit) release.

## Scope

- Ubuntu 26.04 LTS (Resolute) only for the first phase.
- Build from the official upstream release source tarball; no Debian binary packages or mixed Debian repositories.
- Publish the generated `.deb` packages as GitHub Releases.
- Retain only the newest two successful Cockpit releases in this repository.
- Ubuntu 24.04 support will be added only after the 26.04 build and installation tests pass.

## Build and release

GitHub Actions checks the upstream latest stable release daily, runs on pushes to `main`, and can also be started manually from the Actions tab. A release is published only after the package build succeeds.

The build uses the upstream Debian packaging with one narrowly scoped compatibility adjustment: add Ubuntu 26.04's `resolute` codename to the upstream stable-release list so Cockpit's multi-host feature is enabled. No system libraries or Ubuntu packages are replaced.

## Install

Download the `.deb` assets from the latest release, then install them on Ubuntu 26.04:

```bash
sudo apt install ./*.deb
```

The downloaded package set should be installed together so the Cockpit components stay on the same version.

## Notes

This is a community build, not an official Cockpit or Ubuntu package repository. Packages are built by GitHub Actions from upstream release sources. The repository does not mirror Debian or Ubuntu packages.
