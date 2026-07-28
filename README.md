# CopyFile

A fast command-line file copy utility written in Rust.

`copyfile` provides a lightweight alternative to traditional file copy tools with features such as:

- Colored output
- Progress bar
- Resume interrupted copies
- Optional move operation
- Buffered I/O for efficient transfers

---

## Features

- Copy files
- Move files (`--move`)
- Resume interrupted copies (`--resume`)
- Progress bar (UTF-8 or ASCII)
- Verbose mode
- Automatic destination filename when the destination is a directory
- Buffered reading/writing (4 KB blocks)
---
![CopyFile Logo](images/copyfile.png)
---

## Building

Requirements:

- Rust (stable)

Clone the repository and build:

```bash
cargo build --release
```

The executable will be located at:

```text
target/release/copyfile
```

---

## Usage

```text
copyfile [options] <source> <destination>
```

or

```text
copyfile -h
```

Example:

```bash
copyfile photo.jpg backup/photo.jpg
```

Copy into a directory:

```bash
copyfile photo.jpg /mnt/backup/
```

The filename is automatically appended when the destination is a directory.

---

## Options

| Option | Description |
|---------|-------------|
| `-v`, `--verbose` | Show detailed information |
| `-p`, `--progress` | Display a progress bar |
| `-a`, `--ascii` | Use ASCII progress bar instead of UTF-8 |
| `-f`, `--force` | Overwrite destination file |
| `-r`, `--resume` | Resume a partially copied file |
| `-m`, `--move` | Remove the source file after a successful copy |
| `-h`, `--help` | Show help |

---

## Examples

### Basic copy

```bash
copyfile file.iso backup.iso
```

### Copy with progress

```bash
copyfile -p file.iso backup.iso
```

### Verbose copy

```bash
copyfile -v file.iso backup.iso
```

### Resume a previous copy

```bash
copyfile -r large.iso backup.iso
```

### Move instead of copy

```bash
copyfile -m file.txt archive/
```

### Force overwrite

```bash
copyfile -f file.txt destination.txt
```

---

## Progress Bar

UTF-8 mode:

```text
┣┯┯┯┯┯┯╋┯┯┯┯┯┯╋┯┯┯┯┯┯┫
████████████████████████
```

ASCII mode:

```text
|--------|--------|--------|
############################
```

---

## Exit Behavior

The program reports errors when:

- source file does not exist
- destination already exists (unless `--force` is used)
- destination resume file is larger than the source
- I/O errors occur during copying

---

## Implementation Notes

- Uses buffered file I/O (`BufReader` / `BufWriter`)
- Default block size: **4096 bytes**
- Progress is calculated from the source file size
- Resume mode seeks to the existing destination size and appends the remaining data
- Move mode performs a successful copy before deleting the source file

---

## Limitations

Current limitations include:

- Copies one file at a time
- Does not copy directories recursively
- Does not preserve file permissions or timestamps
- No multithreaded copying
- Fixed 4 KB buffer size

---

## Future Ideas

Potential improvements:

- Recursive directory copy
- Preserve permissions and timestamps
- Configurable buffer size
- Multi-threaded copy
- File verification (checksum)
- ETA and transfer speed
- Ctrl+C safe resume
- Sparse file support
- Symbolic link handling

---

## License

Copyright © 2024 Thirdye Software Inc.
