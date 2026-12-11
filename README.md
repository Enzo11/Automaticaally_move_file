<div align="center">

<img src="https://raw.githubusercontent.com/Enzo11/Automaticaally_move_file/main/assets/hero.svg" width="100%" alt="FILE ORGANIZER animated banner" />

</div>

# Automatic File Organizer

A small Python automation script that watches a Downloads folder and moves files into destination folders based on their file extensions.

## What it does

- Watches a configured download directory for file activity.
- Uses file extensions to determine where files should be moved.
- Runs locally on the device.
- Uses the Python `watchdog` package to monitor filesystem events.

## Workflow

```mermaid
flowchart LR
  A[Watched folder] --> B[Filesystem event]
  B --> C[Read file extension]
  C --> D[Destination mapping]
  D --> E[Move file]
```

## Requirement

Install the dependency:

```bash
python -m pip install watchdog
```

## Before running

1. Review the script and identify the source directory it watches.
2. Check the destination-folder mapping.
3. Update any hard-coded paths for your operating system and user account.
4. Test with a temporary folder and disposable files before using it on a real Downloads directory.

## Safety notes

This script moves files on your machine. Verify the source and destination paths before running it, and keep a backup of important files. Avoid running it with elevated privileges unless absolutely necessary.

## Status

A small automation experiment. The README documents the original purpose; inspect the current script for exact configuration and runtime behavior.

## License

No license is specified in this repository. All rights reserved unless a license is added.
