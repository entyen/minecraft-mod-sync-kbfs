# Minecraft mod sync for Keybase

[`mod-sync.py`](./mod-sync.py) is a Python 3 utility that reads JAR links from a public Keybase Filesystem (KBFS) listing, downloads the files, and compares the staging directory with a local Minecraft `mods` directory. It uses `checksumdir` for the directory hashes.

**Important:** this is a replacement sync, not an additive installer. When the directories differ, it clears the target before copying the downloaded files. An empty or incomplete download is not a safe input. It also clears a staging folder named `.data` in the working directory.

The original entry point is `python mod-sync.py`; there is no dry-run mode. Review the configured source first. It targets the current user's default `.minecraft/mods` directory, not a selectable launcher instance. For a trial, use a disposable OS user or sandbox, an empty working directory, and an existing test `mods` directory. The original remote source has not been verified.
