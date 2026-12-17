# vever releases

Built releases of [vever](https://github.com/dil-eight/vever), and nothing else: no source.

Each release `v<version>` holds `vever-<version>-x86_64-unknown-linux-musl.tar.gz`, a single file that needs no system library, and its `.sha256`. They are published by vever's CI from a version tag.

Claude Code cloud sessions of a repository set up with `vever board cloud-setup` download the version that repository pins and check it against its checksum before running it.
