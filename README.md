# MGL Packages

MGL's self-built APT repository for selected open-source software.

**APT repository:** https://mirrors.mgl.xyz/

This is a curated package repository, not a mirror of Ubuntu or Debian. Packages are built from upstream source releases and published as signed Debian packages.

## Supported platforms

- Ubuntu 24.04 LTS (Noble), amd64
- Ubuntu 26.04 LTS (Resolute), amd64

Each Ubuntu release has its own APT suite. Configure only the suite matching the installed Ubuntu version.

## Projects

| Project | Upstream source | Build policy |
|---|---|---|
| Cockpit | https://github.com/cockpit-project/cockpit | Independent source checks, build, install/upgrade tests and release history |

Additional projects such as NUT can be added without changing the APT client configuration. Each project gets its own build workflow and release namespace; the shared publisher aggregates all .deb artifacts into the Ubuntu suite indexes.

## Add the repository

~~~bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSLo /etc/apt/keyrings/mgl-archive-keyring.asc \\
  https://mirrors.mgl.xyz/mgl-archive-keyring.asc
sudo chmod 0644 /etc/apt/keyrings/mgl-archive-keyring.asc

sudo tee /etc/apt/sources.list.d/mgl-packages.sources >/dev/null <<'EOF'
Types: deb
URIs: https://mirrors.mgl.xyz/
Suites: noble
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/mgl-archive-keyring.asc
EOF

sudo apt update
~~~

For Ubuntu 26.04, change the suite from noble to resolute.

Then install the package you need, for example:

~~~bash
sudo apt install cockpit
~~~

Updates use the normal APT workflow:

~~~bash
sudo apt update
sudo apt upgrade
~~~

## Repository architecture

- Independent build workflows per project and Ubuntu suite.
- Upstream release checks run daily; unchanged versions are skipped.
- New releases are built, validated, installation-tested and upgrade-tested before publication.
- Each project/suite retains its two latest successful package releases.
- A single publisher aggregates all retained packages, generates independent noble and resolute indexes, signs the metadata, and deploys the complete site atomically.
- Repository metadata is signed with the MGL APT archive key. The private key and passphrase remain in GitHub Actions secrets.

## Security and scope

- The repository does not replace or mirror Ubuntu system dependencies.
- No trusted=yes or global APT trust is required.
- Only packages built for the selected Ubuntu suite are indexed.
- This is an unofficial community repository; it is not affiliated with Ubuntu or the upstream projects.

## Development

The project catalog is maintained in packages.json. To add a project:

1. Add its metadata to packages.json.
2. Add independent Noble and Resolute build workflows (or only the suites it supports).
3. Publish .deb files as GitHub Releases using tags of the form project-version-suite, for example nut-2.8.3-noble.
4. Trigger the Publish signed MGL APT repository workflow after publishing a release.

The publisher discovers releases from the catalog and does not need project-specific changes.
