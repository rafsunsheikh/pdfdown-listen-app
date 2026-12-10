<h1 align="center">pdfdown-listen</h1>

<p align="center">
  Turn a PDF into an audiobook with chapters and a read-along e-book.<br>
  Free for Macs with Apple silicon.
</p>

<p align="center">
  <a href="https://github.com/rafsunsheikh/pdfdown-listen-app/releases/latest"><b>Download the latest version</b></a>
  ·
  <a href="https://rafsunsheikh.github.io/pdfdown-listen-app/">Website</a>
</p>

## What it is

pdfdown-listen reads a PDF, such as a research paper or a book, and makes two files:

- an M4B audiobook with real chapters, which plays in any audiobook app;
- an EPUB that highlights each word as the voice says it.

For example, a paper starts at its abstract, figure captions are read, and the reference
list is left out. Everything runs on your Mac; your PDF is not uploaded anywhere. You can
hear a real sample on the [website](https://rafsunsheikh.github.io/pdfdown-listen-app/#hear).

## Download

Open the [latest release](https://github.com/rafsunsheikh/pdfdown-listen-app/releases/latest)
and download these two files from **Assets**:

| File | What it is |
|-|-|
| `pdfdown-listen-<version>-macos-arm64.tar.gz` | The program, for a Mac with Apple silicon (M1 or later). 589 MB, 2.0 GB unpacked. |
| `SHA256SUMS.txt` | The checksum, to check the download. |

Then, in Terminal, in the folder you downloaded them to:

```sh
shasum -a 256 -c SHA256SUMS.txt
tar -xzf pdfdown-listen-0.1.0-macos-arm64.tar.gz
cd pdfdown-listen-0.1.0-macos-arm64
./pdfdown-listen setup                                    # once; downloads the 330 MB voice
./pdfdown-listen --batch ~/Downloads/paper.pdf --no-publish   # or ./pdfdown-listen for the app
```

The first PDF also downloads about 0.5 GB of models for reading PDFs. The books are saved
in a `pdfdown-listen` folder in your home folder.

The program is not registered with Apple yet. Unpacking with `tar` in Terminal, as above,
avoids the warning. If you unpacked it in Finder and macOS refuses to run it, run
`xattr -dr com.apple.quarantine .` once inside the folder.

## About this repository

This repository holds the website and the downloads. The source code of pdfdown-listen is
private. Watch this repository to hear about new releases.

## Licence

Free to use. © 2026 rafsunsheikh. All rights reserved. See [LICENSE.md](LICENSE.md).

The download includes open-source packages under their own licences, listed in
`THIRD-PARTY-LICENSES.txt` inside it. The voice is Kokoro-82M by hexgrad (Apache 2.0).
