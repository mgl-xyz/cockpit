# Cockpit for Ubuntu

Unofficial Ubuntu packages built from the upstream [Cockpit](https://github.com/cockpit-project/cockpit) release.

## Scope

- Ubuntu 26.04 LTS (Resolute) only for the first phase.
- Build from the official upstream release source tarballs; no Debian binary packages or mixed Debian repositories.
- Publish generated `.deb` packages as GitHub Releases.
- Retain only the newest two successful Cockpit releases.
- Ubuntu 24.04 support will be added only after the 26.04 build, installation, and upgrade tests pass.

## Build and release

GitHub Actions checks the upstream latest stable release daily, runs on pushes to `main`, and can also be started manually from the Actions tab. A release is published only after the package build, package metadata checks, and installation/upgrade tests succeed.

The build uses upstream Debian packaging with a narrowly scoped compatibility adjustment: add Ubuntu 26.04's `resolute` codename to the upstream stable-release list so Cockpit's multi-host feature is enabled. No system libraries or Ubuntu packages are replaced.

## APT repository

The intended APT repository address is:

```text
https://mgl-xyz.github.io/cockpit/
```

This uses GitHub Pages' default project-site URL, so no separate domain or DNS configuration is required. The APT endpoint is **not live yet**: it will become usable after the signed repository publishing workflow and its GPG signing key are configured. Do not add the source until the repository is announced as published.

Once it is live, the installation instructions will use Ubuntu's deb822 source format and a repository-specific GPG key:

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://mgl-xyz.github.io/cockpit/cockpit-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/cockpit-archive-keyring.asc >/dev/null

sudo chmod 0644 /etc/apt/keyrings/cockpit-archive-keyring.asc

sudo tee /etc/apt/sources.list.d/cockpit.sources >/dev/null <<'EOF'
Types: deb
URIs: https://mgl-xyz.github.io/cockpit/
Suites: resolute
Components: main
Signed-By: /etc/apt/keyrings/cockpit-archive-keyring.asc
EOF

sudo apt update
sudo apt install cockpit
```

After the initial setup, updates will be installed through the normal APT workflow:

```bash
sudo apt update
sudo apt upgrade
```

The repository will contain only packages built for Ubuntu 26.04 (Resolute), and its signed APT metadata will be verified with the dedicated key above. The key is scoped to this repository; it does not add a globally trusted APT signing key.

## Manual package installation (temporary)

Until the signed APT repository is published, download all `.deb` assets from the latest GitHub Release and install them together:

```bash
sudo apt install ./*.deb
```

The downloaded package set should be installed together so the Cockpit components stay on the same version.

## Notes

This is a community build, not an official Cockpit or Ubuntu package repository. Packages are built by GitHub Actions from upstream release sources. The project does not mirror Debian or Ubuntu packages.
