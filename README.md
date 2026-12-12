# videoMerge

[![CI](https://github.com/iamteedoh/videoMerge/actions/workflows/ci.yml/badge.svg)](https://github.com/iamteedoh/videoMerge/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%E2%9D%A4-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/iamteedoh)
[![Patreon](https://img.shields.io/badge/Patreon-support-f96854?logo=patreon)](https://patreon.com/iamteedoh)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/iamteedoh)

> [!IMPORTANT]
> **Contribution & Maintenance Policy:** This project is solo-maintained on a best-effort basis.
> - **Bug fixes only:** Pull requests are only accepted for bugs that have a **confirmed** GitHub Issue first.
> - **Feature requests:** Share ideas in [GitHub Discussions (Ideas)](https://github.com/iamteedoh/videoMerge/discussions/categories/ideas) — unsolicited feature PRs will be closed without review.
> - **Want custom features?** Forking under the AGPLv3 license is welcomed and encouraged (forks are self-supported).
>
> Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

Merge segmented video clips back into one full-length file per folder, using
ffmpeg. Point it at a directory and it finds the video files in that directory
and in each first-level subfolder, sorts them naturally (`clip_2` before
`clip_10`), and concatenates each folder's clips into a single output file.

<p align="center">
  <img src="assets/videoMerge_appThumbnail.png" alt="videoMerge" width="640">
</p>

## Requirements

- Python 3.12 or newer (standard library only — nothing to `pip install`)
- [ffmpeg](https://ffmpeg.org/) on your `PATH`

The script detects which ffmpeg encoders are available and picks the best
match automatically (for MP4-style output: `libx264` → `libopenh264` →
`mpeg4`; for WebM: `libvpx-vp9` → `libvpx`). If your ffmpeg build has no
usable video encoder, it prints platform-specific install instructions
(Homebrew on macOS, RPM Fusion on Fedora/RHEL, `libavcodec-extra` on
Debian/Ubuntu) and exits.

## Usage

```bash
python3 merge_videos.py
```

On launch it prints a title banner and a short description, then walks you
through a colour-coded, numbered flow (colour is used only on an interactive
terminal — it is disabled automatically when output is piped, when `NO_COLOR`
is set, or when `TERM=dumb`):

1. **Enter the path** containing your videos (tab completion is supported
   where the `readline` module is available). Videos are collected from that
   directory and from each of its first-level subfolders.
2. **Choose whether to sanitize** — optionally re-encode every clip first to
   stabilize streams and eliminate decoder warnings. Slower, but more robust
   for clips with mismatched codecs or broken timestamps.
3. **Pick the scope** — when several folders contain videos, merge all of
   them or select a single folder.

For each folder, the merged file is written to a new `combined/` subdirectory
(or `combined_1/`, `combined_2/`, ... if one already exists) as
`<folder>_full.<ext>`, where the extension comes from the first clip in the
folder. The merge first attempts a fast lossless stream copy and falls back to
a re-encode when the clips cannot be concatenated as-is. Recognized input
extensions: `.mp4`, `.mov`, `.mkv`, `.avi`, `.flv`, `.wmv`, `.m4v`, `.webm`.

Example (shown here without the colour the terminal adds):

```text
   █   █ █████ ████  █████  ███    █   █ █████ ████   ███  █████
   █   █   █   █   █ █     █   █   ██ ██ █     █   █ █     █
   █   █   █   █   █ ████  █   █   █ █ █ ████  ████  █  ██ ████
    █ █    █   █   █ █     █   █   █   █ █     █  █  █   █ █
     █   █████ ████  █████  ███    █   █ █████ █   █  ███  █████
            Stitch your split clips back into one whole film

  ①  Where are your videos?
      Enter a folder path — Tab completes it where readline is available.
  ➤ Path: /path/to/recordings

  ②  Sanitize clips before merging? (optional)
  ➤ Enable sanitizing re-encode? [Y/n]: y

  ③  Found 2 folders with videos — what should I merge?
      1  Merge every folder
      2  Pick a single folder
  ➤ Enter 1 or 2: 1
Processing folder 1/2 ( 50.0%): /path/to/recordings/session_a
  Using encoders: video=libx264, audio=aac
Merging 12 videos in '/path/to/recordings/session_a' -> '/path/to/recordings/session_a/combined/session_a_full.mp4'
  ✔ Created /path/to/recordings/session_a/combined/session_a_full.mp4
```

Original clips are never modified or deleted; temporary sanitize files are
cleaned up automatically.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, the validation
commands CI runs, and the pull request process.

## Security

Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md) —
never through public issues.

## License

videoMerge is licensed under the
[GNU Affero General Public License v3.0 or later](LICENSE).
