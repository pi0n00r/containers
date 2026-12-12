<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=NOASSERTION
AI-NOTICE:Project=truenas-containers
AI-NOTICE:Repository=https://github.com/pi0n00r/truenas-containers
-->

# truenas-containers

This is an independent public fork of the
[TrueNAS containers source](https://github.com/truenas/containers). It is not
affiliated with, endorsed by, or supported by iXsystems or the official TrueNAS
project. The upstream name identifies source provenance. Any inherited TrueNAS
or iXsystems branding in the source or generated images is temporary and
pending removal; it does not indicate an association with either organization.

The repository holds container recipes under [apps](apps), including the
[Nextcloud FPM image](apps/nextcloud-fpm/README.md). Consult each component's
notices for its license; this repository has no asserted project-wide license.
The fleet-authored `apps/nextcloud-fpm/Dockerfile.upgrade-order` is
AGPL-3.0-or-later, with full text in
[LICENSES/AGPL-3.0.txt](LICENSES/AGPL-3.0.txt). The main Nextcloud Dockerfile
adapts upstream material, and its image includes separately licensed software;
neither it nor the complete image is being relicensed by that fleet notice.
