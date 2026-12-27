# Pocket Launcher updates

This repository holds the update files that Pocket Launcher fetches over Wi-Fi. Pocket Launcher is a game-first menu
for the TrimUI Brick that runs on top of NextUI 6.15.0. There is nothing to install from here by hand: a Brick that
already runs Pocket Launcher looks in `brick/` for a newer version, offers it, and installs it only when asked to.

## What is in `brick/`

- `manifest.txt`: the version, a short note and the list of files with their SHA-256 checksums.
- `manifest.sig`: the Ed25519 signature of that list. The launcher has the public key built in and ignores anything
  that is not signed with it.
- `files/`: the files themselves, each named by its checksum.

An update can only replace the launcher's own folder, the in-game program and the launcher's boot hook. It holds no
games, saves, BIOS files, box art or settings.

## Licence: noncommercial use only

The in-game program (`.system/tg5040/bin/minarch.elf` in the list) is a MODIFIED build of minarch from
[NextUI](https://github.com/LoveRetro/NextUI) v6.15.0, a fork of MinUI by Shaun Inman. It is not NextUI's own program
and is not endorsed by NextUI or by MinUI's author. NextUI, and therefore this modified build, is under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). You may use these
files and pass them on for noncommercial purposes only, under those terms.

The full licence and notice texts travel inside every update, in the launcher's `licenses/` folder, and are also in
[`licenses/`](licenses/) here: NextUI's licence and notice, the MIT notices for rcheevos and libretro-common, the SIL
Open Font License texts for Chakra Petch, Space Grotesk and IBM Plex Mono, the MPL 2.0 text for the certificate list,
the TweetNaCl public-domain note, and Pocket Launcher's own NOTICE, which says what was changed.

## Credits

NextUI (LoveRetro) and MinUI (Shaun Inman). RetroAchievements.org for rcheevos. The RetroArch team for
libretro-common. The authors of TweetNaCl. The makers of the Chakra Petch, Space Grotesk and IBM Plex Mono fonts.
Everything else (the launcher, its scripts, pictures, animation and sound) was made for Pocket Launcher.
