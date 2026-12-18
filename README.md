# splicertestdata

Test videos for [film-splicer](https://github.com/alexyou8021/film-splicer).

The videos aren't stored in Git. They're attached to this repo's
[Releases](https://github.com/alexyou8021/splicertestdata/releases), currently all in
release [`testdata1.2`](https://github.com/alexyou8021/splicertestdata/releases/tag/testdata1.2), so cloning stays fast. [`manifest.json`](manifest.json) lists every video
with its download link, size, SHA-256 and duration, so tools can find and check them.

## Videos

| Name | Game | Length | Size |
|---|---|---|---|
| `fruit-bowl-2023-part1` | Fruit Bowl 2023: Donuts vs. Lotus, part 1 of 5 | 5:04 | 94 MB |
| `fruit-bowl-2023-part2` | part 2 of 5 | 5:04 | 94 MB |
| `fruit-bowl-2023-part3` | part 3 of 5 | 5:04 | 89 MB |
| `fruit-bowl-2023-part4` | part 4 of 5 | 5:04 | 85 MB |
| `fruit-bowl-2023-part5` | part 5 of 5 | 5:04 | 88 MB |
| `testclip1` | Raw clip, play the whole time | 0:36 | 11 MB |
| `testclip2` | Raw clip, play the whole time | 1:10 | 14 MB |

All are 1280x720, 23.976 fps, H.264 with AAC audio. The five parts are one recording
split without re-encoding, so joined in order they make the full 25:21 game.

## Using them with film-splicer

```bash
python -m filmtool testdata list
```

```bash
python -m filmtool testdata fetch testclip1
```

```bash
python -m filmtool testdata add fruit-bowl-2023
```

`add` downloads the game's parts, joins them and adds them as one game. Downloads
are cached in `data/testdata/` and checked against the manifest's SHA-256.
`filmtool add` also takes a video URL directly.

Raw manifest URL, for other tools:
`https://raw.githubusercontent.com/alexyou8021/splicertestdata/main/manifest.json`

## Adding a game

1. Attach the videos to a published release (each under 2 GiB; GitHub turns spaces in
   file names into dots).
2. Add the game and its videos to `manifest.json` (size from `stat -c%s`, hash from
   `sha256sum`, duration from `ffprobe`).
