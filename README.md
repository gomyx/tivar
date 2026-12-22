# tivar

Magic number validator and CLI: tivar opens each file you name, reads its leading bytes, and reports when the content disagrees with the extension.

## What problem it solves

A photo renamed from `.heic` to `.jpg` still carries HEIC bytes, and the upload form that trusts the suffix will reject it three screens later with a vague message. The same thing happens with a `.docx` that is really an old binary Word document, or a `.tar.gz` that someone compressed with zstd and never renamed. tivar tells you about the mismatch at the point where you can still fix it.

## Setup

Copy `tivar.py` somewhere on your `PATH`. It needs CPython 3.11 and nothing from outside the standard library.

```sh
install -m 755 tivar.py ~/.local/bin/tivar
tivar ~/Downloads/*
```

## Output

One line per disagreement, tab separated: path, claimed type, detected type, confidence.

```
holiday.jpg	jpeg	heif	high
report.docx	ooxml	ole2	high
backup.tar.gz	gzip	zstd	high
notes.png	png	ascii text	medium
```

Files whose suffix matches their bytes print nothing. Add `--all` to list them too, marked `agree`.

## How detection works

Signatures live in a table inside the script, each one an offset, a byte pattern and a mask. Most formats declare themselves in the first eight bytes, but a few do not:

- A ZIP container could be a JAR, an EPUB, an APK or an office document, so tivar reads the central directory at the end of the archive and looks for the member names that distinguish them.
- TAR puts its `ustar` marker 257 bytes in.
- ISO 9660 images keep theirs past the first 32 KiB.
- Plain text has no marker at all. It is guessed from the absence of NUL bytes and a clean UTF-8 decode, which is why those rows say `medium`.

The script never decompresses or executes anything. At most 64 KiB is read from the front and 66 KiB from the back of a file, so a folder of video runs as quickly as a folder of icons.

## Switches

| Switch | Meaning |
|---|---|
| `-r` | walk directories recursively |
| `--rename` | print the `mv` commands that would correct each suffix |
| `--only jpeg,png` | restrict reporting to the listed detected types |
| `--table mine.txt` | load extra signatures, one per line |
| `-0` | separate records with NUL for use with `xargs -0` |

`--rename` only prints. Pipe it to `sh` once you have read it.

## Adding a signature

A line in the extra table looks like `4 66747970 ftyp mp4`, meaning offset, hex pattern, a label for humans and the suffix it implies. A question mark in place of a hex digit matches any nibble, which covers version bytes that drift between releases of a format. Your entries are checked before the built-in ones, so you can override a guess you disagree with.

## Return status

0 means every suffix agreed, 3 means at least one did not, and 66 means a path could not be opened. The odd numbers are deliberate so that a wrapper script can tell a mismatch apart from a crash of the interpreter.

## Where it stops

tivar identifies containers and leaves their validity alone. A truncated PDF with a correct header passes. Polyglot files, which are valid as two formats at once, are reported as whichever signature comes first in the table. Encrypted office documents show up as `ole2` because that is literally what wraps them, and the script cannot see further without a password it has no business asking for.
