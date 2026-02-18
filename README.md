Backup Fast GUI

Backup Fast GUI is a lightweight and high-performance incremental backup tool for Windows.
It allows you to synchronize multiple folders to local storage or NAS (SMB shares) using a simple graphical interface.

The application is built on a multi-threaded backup engine optimized for speed and reliability.

Features

✅ Fast incremental backup (mtime + size comparison)

✅ Optional secure hash-based verification (BLAKE2)

✅ Multi-threaded copying (configurable workers)

✅ Atomic file copy (prevents partially written files)

✅ Full NAS / SMB share support

✅ Multiple independent backup tasks

✅ JSON-based configuration

✅ Live progress bar

✅ Detailed logging

✅ Dry-run mode (simulation without writing)

Backup Modes
Fast Mode (Recommended)

Compares:

File size

Last modified time (mtime)

Optimized for speed and ideal for NAS backups.

Hash Mode

Compares file contents using BLAKE2 hash.

Slower but guarantees maximum data integrity.

Configuration

The application stores its configuration in:

backup_gui_config.json


This file is located next to the executable.

It contains:

Backup task definitions

Source and destination paths

Enabled/disabled tasks

Backup mode

Worker count

Additional settings

When closing the application, you will be prompted to save changes if the configuration has been modified.

How to Use

Add or edit backup tasks

Select Source and Destination folders

Choose backup mode (Fast / Hash)

Click Start

No installation required — simply run the .exe file.

Windows SmartScreen Notice

Because the application is not digitally signed, Windows may display:

Windows protected your PC

Click:

More info → Run anyway


This is expected for unsigned executables.

Technical Details

Language: Python

GUI: Tkinter (ttk)

Build system: PyInstaller

Platform: Windows

Supports UNC paths (e.g. \\server\share)

Designed for reliable NAS backups

a more technical enterprise-style description

or a slightly more product-marketing version
