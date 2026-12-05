# dotfiles

A small dotfile and package bootstrap script for Linux machines.

It detects the distribution and CPU architecture, installs packages through the appropriate provider, and links configuration directories or files from this repository into the home directory.

## Setup

Clone the repository and its submodules in one step:

```bash
git clone --recurse-submodules <repository-url>
cd dotfiles
```

If the repository is already cloned, initialize and download the submodules with:

```bash
git submodule update --init --recursive
```

The top-level submodules are Antidote and TPM. TPM also contains the nested `tmux-test` submodule, which `--recursive` initializes. Pull later submodule changes with:

```bash
git submodule update --init --recursive --remote
```

The submodule URLs use GitHub SSH remotes, so SSH authentication must be configured for GitHub.

## Usage

```bash
make install              # Install every package in packages.toml
make install zsh tmux     # Install selected packages
make check                # Check installed and available versions
make help                 # Show Make targets
```

The underlying CLI can also be run directly:

```bash
./bin/pkg install
./bin/pkg install zsh tmux
./bin/pkg check
```

Package installation may require `sudo` for APT operations. GitHub packages are downloaded into `~/.local/opt` and executable links are created in `~/.local/bin`.

## Supported systems

- Distributions: Debian and Ubuntu (`debian` provider section)
- Architectures: `x86_64`, `amd64`, `aarch64`, `arm64`, and `armv7l` are detected and normalized to `x86_64`, `arm64`, or `armv7`
- Package providers: APT and GitHub releases

A package must have a configuration for the detected distribution. A GitHub package must also contain an asset entry for the detected architecture.

## Packages currently installed

| Package         | Provider       | What it installs                      | Configuration linked                                                                         |
| --------------- | -------------- | ------------------------------------- | -------------------------------------------------------------------------------------------- |
| `common`        | APT            | `eza`                                 | None                                                                                         |
| `zsh`           | APT            | `zsh`                                 | `config/zsh/.zshenv` to `~/.zshenv`; `config/zsh/config` to `~/.config/zsh`                  |
| `tmux`          | APT            | `tmux`                                | `config/tmux/config` to `~/.config/tmux`; `config/tmux/plugins/tpm` to `~/.tmux/plugins/tpm` |
| `verible`       | GitHub archive | Verible tools for `x86_64` or `arm64` | None                                                                                         |
| `oss-cad-suite` | GitHub archive | OSS CAD Suite for `x86_64` or `arm64` | None                                                                                         |
| `sail-riscv`    | GitHub archive | Sail RISC-V for `x86_64` or `arm64`   | None                                                                                         |
| `hack-nerd-font` | GitHub font    | Hack Nerd Font                        | `~/.local/share/fonts/Hack`                                                                   |

GitHub asset names are regular-expression patterns matched against release asset names.

## TOML structure

Add packages to `packages.toml` under `[packages.<name>]`.

### Package table

```toml
[packages.example]
command = "example"

[packages.example.debian]
provider = "apt"
name = "example"

[[packages.example.config]]
source = "config/example"
destination = "~/.config/example"
mode = "link"
```

Package-level parameters:

- `command`: Optional executable name used to determine whether the package is installed and to run version checks. It is required for the `appimage` GitHub provider.
- `[packages.<name>.<distro>]`: Provider configuration for a detected distro. Use `debian` for Debian and Ubuntu.
- `[[packages.<name>.config]]`: One or more configuration entries. This is an array of tables even if there is only one entry.

### Distribution provider parameters

Use `provider = "apt"` or `provider = "github"`.

APT:

```toml
[packages.example.debian]
provider = "apt"
name = ["example", "example-doc"]
```

- `provider`: Required provider name.
- `name`: Required package name as a string or a non-empty array of strings.

### GitHub archive

```toml
[packages.example]
command = "example"

[packages.example.debian]
provider = "github"
repo = "owner/repository"
release = "latest"
type = "archive"
binary_dir = "bin"

[packages.example.debian.assets.x86_64]
name = "example-linux-x86_64.*\\.tar\\.gz"

[packages.example.debian.assets.arm64]
name = "example-linux-arm64.*\\.tar\\.gz"
```

GitHub archive parameters:

- `provider = "github"`: Required GitHub provider.
- `repo`: Required `owner/repository` name.
- `type = "archive"`: GitHub release archive.
- `release`: Optional release tag or `"latest"`; defaults to the latest release.
- `binary_dir`: Optional path inside the extracted archive. It may use `{version}` as a tag placeholder. When set, the package is treated as a self-contained directory and its `bin` contents can be linked by the installer.
- `binaries`: Optional string or array of executable paths relative to the resolved binary directory. When omitted, regular files directly in the binary directory are linked.
- `assets.<architecture>.name`: Required asset filename regular-expression pattern for an architecture.

Archive asset names may use these formats: `.zip`, `.tar.gz`, `.tgz`, `.tar`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`, and `.tar.zst`.

### GitHub font

```toml
[packages.hack-nerd-font]

[packages.hack-nerd-font.debian]
provider = "github"
repo = "ryanoasis/nerd-fonts"
release = "latest"
type = "font"
asset = "Hack.zip"
destination = "~/.local/share/fonts/Hack"
```

GitHub font parameters:

- `provider = "github"`: Required GitHub provider.
- `repo`: Required `owner/repository` name.
- `release`: Optional release tag or `"latest"`; defaults to latest.
- `type = "font"`: Installs font files from a GitHub release archive.
- `asset`: Required regular-expression pattern matched against the release asset name.
- `destination`: Optional font directory. Defaults to `~/.local/share/fonts`.

The installer recursively extracts font archives and copies `.ttf`, `.otf`, `.woff`, and `.woff2` files into the destination. Fontconfig cache is refreshed with `fc-cache` when available. Fonts are cached under `~/.local/opt/<package>/<release>` and Fontconfig reads them from the destination directory.

Font assets are architecture-independent, so this provider does not require entries under `assets.x86_64` or `assets.arm64`.

### GitHub AppImage

```toml
[packages.example]
command = "example"

[packages.example.debian]
provider = "github"
repo = "owner/repository"
release = "latest"
type = "appimage"

[packages.example.debian.assets.x86_64]
name = "example.*x86_64.*\\.AppImage"
binary = "example"
```

GitHub AppImage parameters:

- `command`: Required package-level executable name and command link name.
- `repo`: Required `owner/repository` name.
- `release`: Optional release tag or `"latest"`; defaults to latest.
- `type = "appimage"`: Selects AppImage installation.
- `assets.<architecture>.name`: Required asset filename regular-expression pattern.
- `assets.<architecture>.binary`: Optional downloaded executable name inside the version directory. Defaults to `command`.

### Configuration entries

```toml
[[packages.zsh.config]]
source = "config/zsh/config"
destination = "~/.config/zsh"
mode = "link"

[[packages.zsh.config]]
source = "config/zsh/config"
destination = "~/.config/zsh"
mode = "contents"
```

Configuration parameters:

- `source`: Required repository-relative path or absolute path.
- `destination`: Required destination path, supporting `~` and environment variable expansion.
- `mode`: Optional. `link` (default) symlinks the source itself; `contents` creates the destination directory and symlinks every direct child of the source directory.

Existing real files or directories are not replaced. Existing symlinks are replaced when they point elsewhere.
