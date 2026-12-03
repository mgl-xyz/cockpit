# Cockpit for Ubuntu

Unofficial Ubuntu packages built from the upstream [Cockpit](https://github.com/cockpit-project/cockpit) release.

## Scope

- Ubuntu 24.04 LTS (Noble) and Ubuntu 26.04 LTS (Resolute), amd64.
- Build from the official upstream release source tarballs; no Debian binary packages or mixed Debian repositories.
- Publish generated `.deb` packages as GitHub Releases.
- Retain the newest two successful releases independently for each Ubuntu series.

## Build and release

Two independent GitHub Actions workflows check the upstream latest stable Cockpit release daily, run on pushes to `main`, and can also be started manually. Noble builds run on `ubuntu-24.04` and publish `*-noble` releases; Resolute builds run on `ubuntu-26.04` and publish `*-resolute` releases. Each series has its own concurrency group, build, installation/upgrade test, release history, and two-release retention policy. A failure in one series does not cancel or replace the other series' build or release.

Both builds use the official upstream source tarballs and upstream Debian packaging on the matching Ubuntu runner. The Resolute build applies the narrowly scoped upstream stable-release codename adjustment required for Ubuntu 26.04; Noble uses the upstream Noble packaging configuration. No system libraries or Ubuntu packages are replaced.

## APT repository

The intended APT repository address is:

```text
https://cockpit.mgl.xyz/
```

This repository is hosted by GitHub Pages using the custom domain `cockpit.mgl.xyz` (configured in the repository's `CNAME` file). The signed APT publishing workflow builds separate `dists/noble` and `dists/resolute` indexes from the newest two releases belonging to each series. Package files are stored under separate series-specific pool paths. It verifies that the checked-in public key matches `APT_GPG_PRIVATE_KEY`, signs each series' `InRelease` and `Release.gpg`, and deploys both suites together as one atomic GitHub Pages site update. The package builds and release histories remain independent; only the static-site deployment is shared. The initial signed repository deployment has completed. See the [Chinese installation guide](docs/README.zh-CN.md) for setup and troubleshooting instructions.

Choose the suite for the installed Ubuntu release before creating the source file: use `noble` on Ubuntu 24.04 or `resolute` on Ubuntu 26.04. The example below is for Ubuntu 24.04. Use Ubuntu's deb822 source format and a repository-specific GPG key:

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://cockpit.mgl.xyz/cockpit-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/cockpit-archive-keyring.asc >/dev/null

sudo chmod 0644 /etc/apt/keyrings/cockpit-archive-keyring.asc

sudo tee /etc/apt/sources.list.d/cockpit.sources >/dev/null <<'EOF'
Types: deb
URIs: https://cockpit.mgl.xyz/
Suites: noble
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

The repository publishes only packages built for the matching Ubuntu series. Select `noble` on Ubuntu 24.04 or `resolute` on Ubuntu 26.04; never configure both suites on one machine. Each suite has independent package indexes and signed metadata. The key is scoped to this repository; it does not add a globally trusted APT signing key.

### Prefer this repository for all Cockpit packages

If you want APT to select Cockpit packages only from this repository, add an optional pinning file after enabling the source:

```bash
sudo tee /etc/apt/preferences.d/cockpit-from-project.pref >/dev/null <<'EOF'
Package: cockpit*
Pin: origin "cockpit.mgl.xyz"
Pin-Priority: 1001

Package: cockpit*
Pin: origin "*"
Pin-Priority: -1
EOF

sudo apt update
apt-cache policy cockpit cockpit-bridge cockpit-ws
```

This makes packages matching `cockpit*` from this host the preferred candidates and rejects matching packages from other APT hosts. It does not prevent the system administrator (root) from manually installing a local `.deb`, changing APT preferences, or removing the pin.

## Manual package installation (advanced)

If you need to install packages without configuring APT, select the GitHub Release matching your Ubuntu series (`*-noble` or `*-resolute`), download all `.deb` assets from that single release, and install them together:

```bash
sudo apt install ./*.deb
```

The downloaded package set should be installed together so the Cockpit components stay on the same version.

## Notes

This is a community build, not an official Cockpit or Ubuntu package repository. Packages are built by GitHub Actions from upstream release sources. The project does not mirror Debian or Ubuntu packages.
