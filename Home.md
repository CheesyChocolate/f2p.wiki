f2p converts Finglish (Persian written in Latin letters) to Persian script.

- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)
- [Usage](#usage)

Downloads are on the [latest release](https://github.com/CheesyChocolate/f2p/releases/latest) page. Each file has a `.sha256` checksum next to it. All data is inside the program, so there is nothing else to set up.

## Linux

### Install a release

Builds exist for `x86_64` and `aarch64`. They need glibc 2.39 or newer (Ubuntu 24.04, Debian 13 or later). On older systems, build from source.

```sh
tar xzf f2p-*-linux.tar.gz
sudo install -m 755 f2p-*-linux/f2p /usr/local/bin/f2p
```

For `--copy`, install one of `wl-clipboard` (Wayland), `xclip` or `xsel` (X11).

### Build from source

You need git, make, a C linker and Rust 1.85 or newer from [rustup](https://rustup.rs).

```sh
git clone https://github.com/CheesyChocolate/f2p
cd f2p
make                # format, lint, release build
sudo make install   # copies to /usr/local/bin/f2p
```

`sudo make uninstall` removes it.

## macOS

### Install a release

The build is for Apple Silicon only. On an Intel Mac, build from source.

```sh
tar xzf f2p-*-aarch64-macos.tar.gz
sudo mkdir -p /usr/local/bin
sudo install -m 755 f2p-*-aarch64-macos/f2p /usr/local/bin/f2p
```

The program is not notarized. If macOS blocks it, run:

```sh
sudo xattr -d com.apple.quarantine /usr/local/bin/f2p
```

`--copy` works out of the box.

### Build from source

Install the command line tools (`xcode-select --install`) and Rust from [rustup](https://rustup.rs), then:

```sh
git clone https://github.com/CheesyChocolate/f2p
cd f2p
cargo build --release --locked
sudo mkdir -p /usr/local/bin
sudo install -m 755 target/release/f2p /usr/local/bin/f2p
```

## Windows

### Install a release

1. Download `f2p-<version>-x86_64-windows.zip` and extract it.
2. Open a terminal in the extracted folder and run `.\f2p.exe salam`.
3. To run `f2p` from anywhere, add that folder to your `Path` environment variable.

`--copy` works out of the box.

Windows Terminal is recommended. The old console window may lack Persian glyphs.

To capture or pipe the output in PowerShell, run this first, or the Persian text is garbled:

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
```

### Build from source

Install [Rust](https://rustup.rs) (accept the Visual Studio C++ build tools when asked) and [git](https://git-scm.com), then:

```powershell
git clone https://github.com/CheesyChocolate/f2p
cd f2p
cargo build --release --locked
```

The program is `target\release\f2p.exe`.

## Usage

```sh
f2p salam khoobi              # convert the arguments
echo "man irani hastam" | f2p # convert piped text
f2p -n 3 "mamnoon shoma"      # up to 3 candidates per word
f2p -c salam                  # also copy the result
f2p                           # interactive mode
```

| Option | Meaning |
| --- | --- |
| `-n N`, `--candidates N` | Show up to N ranked candidates per word |
| `-c`, `--copy` | Copy the result to the clipboard |
| `-r`, `--rtl` | Also print a right-to-left line for terminals that show Persian wrongly (display only) |
| `-i`, `--interactive` | Start interactive mode even with text or piped input |
| `--no-rtl` | Interactive mode: start with the right-to-left line off |

### Interactive mode

A preview follows the cursor as you type. Press Enter to get the result and a numbered table of candidates for ambiguous words.

| Command | Meaning |
| --- | --- |
| `:N M` | Use candidate M for word N, for example `:2 3` |
| `:c` | Copy the current result |
| `:r` | Turn the right-to-left line on or off |
| `:h` | Help |
| `:q` | Quit (also Ctrl-D) |

Copy the plain line, not the cyan one. The cyan line is reordered for display only.

### Writing tips

- Long vowels are `aa`, `oo` and `ee`.
- A final silent ه needs an `h` (`chandeh`). `chande` is read as چنده when that fits the sentence.
- Punctuation is kept, and `, ? ;` become `، ؟ ؛`. Words with digits (`mp3`) are left as they are.
