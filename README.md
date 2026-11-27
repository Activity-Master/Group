# Group
The parent bom for the project

## GuicedEE dependency repository

This project resolves GuicedEE 2.6.0 from GitHub Packages. To build it, add a
server with ID `packages` to `~/.m2/settings.xml`, using your GitHub username
and a classic personal access token with `read:packages`. In your own
application, use the same ID for the GitHub Packages repository at
`https://maven.pkg.github.com/guicedee/packages`.
[View the GuicedEE 2.6.0 BOM](https://github.com/GuicedEE/Packages/packages/2021039?version=2.6.0)

The parent also imports a JWebMP snapshot BOM. For a standalone build, use the
same `packages_jwebmp` repository and snapshot settings as CI, or install the
JWebMP BOM locally.
