# Group
The parent bom for the project

## GuicedEE dependency repository

This project resolves `guiced.net:bom:2.7.0-SNAPSHOT` from GitHub Packages with snapshots enabled. To build it, add a
server with ID `packages` to `~/.m2/settings.xml`, using your GitHub username
and a classic personal access token with `read:packages`. In your own
application, use the same ID for the GitHub Packages repository at
`https://maven.pkg.github.com/guicedee/packages`.
[View GuicedEE Packages](https://github.com/GuicedEE/Packages/packages)

The parent also imports a JWebMP snapshot BOM. For a standalone build, use the
same `packages_jwebmp` repository and snapshot settings as CI, or install the
JWebMP BOM locally.
