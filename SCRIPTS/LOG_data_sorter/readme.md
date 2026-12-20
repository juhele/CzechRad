# CzechRad Data Sorter

An interactive Bash script for GNU/Linux (tested on Kubuntu LTS) that sorts **CzechRad** (`$CZ...`) and **Safecast bGeigie Nano** (`$BN...`) `*.LOG` / `*.log` files into monthly per-device folders, attaches info files, packages each folder into a ZIP archive, and logs all activity.

[czechrad_sorter.zip (151 KB)](https://github.com/juhele/CzechRad/blob/main/SCRIPTS/LOG_data_sorter/czechrad_sorter.zip)

## Features

- **Recursive scanning** of `input/` for `*.LOG` and `*.log` files (case-insensitive, safe for spaces in paths and CRLF line endings; non-LOG files are ignored).
- **Automatic folder naming** based on the first data line starting with `$`:
  - `YYYY-MM_CR_####` for CzechRad logs (`$CZRDD`, `$CZRA1`, etc.)
  - `YYYY-MM_SF_####` for Safecast logs (`$BNRDD`, etc.)
  - Example: `$CZRDD,0243,2026-06-07T07:35:01Z,...` → `output/2026-06_CR_0243/`
- **Duplicate & conflict resolution** using byte-for-byte comparison (`cmp`):
  - Identical files overwrite the existing file in `output/`.
  - Conflicting files (same filename, different content) are moved to `conflicts/<folder>/` without overwriting previous conflicts.
- **Info file distribution**: copies everything from `info/` (e.g., `_readme.txt`) into every subfolder of `output/`, replacing older copies.
- **ZIP archiving**: compresses each subfolder of `output/` into `output/<folder>.zip`, atomically replacing any existing archive.
- **Automatic cleanup**: deletes remaining contents of `input/` after finishing (keeping the `input/` folder itself), while prompting before deletion if any unparseable `.LOG` files were skipped.
- **Progress & debug log**: displays live progress bars in the terminal and appends timestamped run logs to `czechrad_sorter.log`.

## Folder Structure

```text
czechrad_sorter/
├── czechrad_sorter.sh             # Main Bash script
├── CzechRad_Data_Sorter.desktop   # Optional KDE/Linux desktop shortcut
├── input/                         # Place unsorted LOG files (and subfolders) here
├── info/                          # Files to copy into every output folder (e.g. _readme.txt)
├── output/                        # Sorted YYYY-MM_CR_#### / YYYY-MM_SF_#### folders & .zip files
├── conflicts/                     # Created automatically if conflicting files are found
└── czechrad_sorter.log            # Timestamped debug log across runs
```

## Requirements

- GNU/Linux with `bash` (4.2+) and standard coreutils (`find`, `sort`, `cmp`, `cp`, `mv`)
- `zip` (`sudo apt install zip`)

## Usage

Make the script executable once:

```bash
chmod +x czechrad_sorter.sh
```

Run interactively in a terminal (or double-click `CzechRad_Data_Sorter.desktop`):

```bash
./czechrad_sorter.sh
```

### CLI Options

| Option | Description |
| --- | --- |
| `--dir <path>` | Use a custom base folder containing `input/`, `output/`, and `info/` |
| `-y`, `--yes` | Non-interactive mode (auto-starts and cleans `input/` if no LOG files were skipped) |
| `--force-clean` | With `--yes`, also delete `input/` contents when skipped LOG files remain |
| `--no-pause` | Exit immediately without waiting for Enter |
| `-h`, `--help` | Show usage help |

## License

Released under the [MIT No Attribution License (MIT-0)](https://spdx.org/licenses/MIT-0.html).
