# Prerequisites
Coyote requires the following tools to be installed on your system:
* [jq](https://github.com/jqlang/jq)
    * `brew install jq`
* [usql](https://github.com/xo/usql) (For the `sql` agent)
    * `brew install xo/xo/usql`
* [docker](https://docs.docker.com/engine/install/)
* [uv](https://docs.astral.sh/uv/getting-started/installation/)
    * `curl -LsSf https://astral.sh/uv/install.sh | sh`
* [iwe](https://github.com/iwe-org/iwe) (`iwec`, for the built-in `iwe` MCP server that navigates large markdown knowledgebases)
    * **Homebrew:** `brew tap iwe-org/iwe && brew trust --formula iwe-org/iwe/iwe && brew install iwe`
    * **Cargo:** `cargo install iwec`
* [ast-grep](https://ast-grep.github.io/) (for the built-in `ast_grep` structural code search tool, used by the `explore` agent)
    * **Homebrew:** `brew install ast-grep`
    * **Cargo:** `cargo install ast-grep --locked`
    * **npm:** `npm i -g @ast-grep/cli`
    * Optional: if `ast-grep` is not installed, the `ast_grep` tool reports it and agents fall back to `fs_grep`
* [duckdb](https://duckdb.org/) (for fast, local RAGs)
    * `curl https://install.duckdb.org | sh`

These tools are used to provide various functionalities within Coyote, such as document processing, JSON manipulation,
and they are used within agents and tools.

# Install

## Cargo
If you have Cargo installed, then you can install `coyote` from Crates.io:

```shell
cargo install coyote-ai # Binary name is `coyote`

# If you encounter issues installing, try installing with '--locked'
cargo install --locked coyote-ai
```

### Building from source on Windows
CI builds on GitHub's `windows-latest` image, which ships every native tool the build needs, so nothing there catches
a missing one. On a plain Windows 11 box with Rust (`rustup`, the MSVC toolchain) and the Visual Studio 2022 C++ build
tools, `cargo build --release` (or `cargo install coyote-ai`) also needs three more, each with the error it prevents:

* **NASM** (`aws-lc-sys` assembles with it): `winget install NASM.NASM`, then add `C:\Program Files\NASM` to your
  user `Path` (System Properties > Environment Variables).
  Without it: `NASM command not found`.
* **CMake** (`aws-lc-sys` builds with it): `winget install Kitware.CMake`, or point `CMAKE` at the copy the Visual
  Studio build tools ship, e.g. `setx CMAKE "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe"`.
  Without it: `Missing dependency: cmake`.
* **LLVM** (`bindgen` loads `libclang`): `winget install LLVM.LLVM`, then `setx LIBCLANG_PATH "C:\Program Files\LLVM\bin"`.
  Without it: `Unable to find libclang`.

`setx`, and the `PATH` the Python and LLVM installers prepend (the Python installer's `PrependPath`), apply to new
logons only: open a new terminal, or sign out and back in, before building, or `python` and the variables above are
missing from the shell you installed them in.

### Running on Windows
Coyote's function tools (`fs_read`, `fs_glob` and the rest) run through `bash`, so Windows needs
[Git for Windows](https://gitforwindows.org/) with `C:\Program Files\Git\bin` on `PATH`. The Git installer puts only
`C:\Program Files\Git\cmd` there by default, which holds `git` but not `bash`; without `\bin` every tool call fails
with `'bash' is not recognized as an internal or external command`, and the model is left guessing why. Add it to
your user `Path` under System Properties > Environment Variables (not with `setx PATH`, which cuts a long `Path` at
1024 characters), then open a new terminal. Coyote does not check for it at startup.

## Homebrew (Mac/Linux)
To install Coyote from Homebrew, install the `coyote` tap. Then you'll be able to install `coyote`:

```shell
brew tap Dark-Alex-17/coyote
brew install coyote

# If you need to be more specific, use:
brew install Dark-Alex-17/coyote/coyote
```

To upgrade `coyote` using Homebrew:

```shell
brew upgrade coyote
```

## Docker
Coyote is available as a Docker image on Docker Hub (`darkalex17/coyote`) for Linux amd64 and arm64.
Useful for CI, ephemeral environments, or anywhere you prefer not to install it natively.

```bash
docker pull darkalex17/coyote
docker run --rm -it darkalex17/coyote
```

To persist your configuration across container runs, mount your existing config directory:

```bash
docker run --rm -it \
  -v ~/.config/coyote:/home/agent/.config/coyote \
  darkalex17/coyote
```

If you use the local vault provider and want your vault credentials available in the container, also mount the password file:

```bash
docker run --rm -it \
  -v ~/.config/coyote:/home/agent/.config/coyote \
  -v ~/.coyote_password:/home/agent/.coyote_password:ro \
  darkalex17/coyote
```

The image also starts a Reticulum daemon from v0.10.4 beside the main command, for the [Mesh](Mesh): `rnsd`, the
background program the mesh talks to the network through, listening on the container's loopback only unless you opt
into `COYOTE_MESH_LAN=1`. `-e COYOTE_MESH_RNSD=0` leaves it off and `-e COYOTE_MESH_RELAY=host:port` points it at the
relay your team runs. See [Mesh Containers](Mesh-Containers).

## Scripts
### Linux/MacOS (`bash`)
You can use the following command to run a bash script that downloads and installs the latest version of `coyote` for your
OS (Linux/MacOS) and architecture (x86_64/arm64):

```shell
curl -fsSL https://raw.githubusercontent.com/Dark-Alex-17/coyote/main/install_coyote.sh | bash
```

### Windows/Linux/MacOS (`PowerShell`)
You can use the following command to run a PowerShell script that downloads and installs the latest version of `coyote`
for your OS (Windows/Linux/MacOS) and architecture (x86_64/arm64):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/Dark-Alex-17/coyote/main/scripts/install_coyote.ps1 | iex"
```

## Manual
Binaries are available on the [releases](https://github.com/Dark-Alex-17/coyote/releases) page for the following platforms:

| Platform       | Architecture(s) |
|----------------|-----------------|
| macOS          | x86_64, arm64   |
| Linux GNU/MUSL | x86_64, aarch64 |
| Windows        | x86_64, aarch64 |

#### Linux: GNU or MUSL?
The MUSL binaries are fully static and run on any distribution. That same static linking, though, means they cannot
load DuckDB's extensions, so the [duckdb RAG driver](RAG#duckdb) is unavailable in them. The GNU binary supports
duckdb; it needs a recent glibc and OpenSSL 3 (`libssl.so.3`). The install script checks for both, verifies that the
downloaded binary actually runs on your system, and falls back to MUSL when the GNU build isn't viable. So taking
the script's choice is safe. `coyote --update` keeps whichever flavor is already installed. ARM Linux currently
ships MUSL only, so duckdb is unavailable there for now.

### Windows Instructions
To use a binary from the releases page on Windows, do the following:

1. Download the latest [binary](https://github.com/Dark-Alex-17/coyote/releases) for your OS.
2. Use 7-Zip or TarTool to unpack the Tar file.
3. Run the executable `coyote.exe`!

> Note: Coyote bootstraps its runtime on a dedicated 16 MiB-stack thread at startup, so it is unaffected by Windows'
> comparatively small default main-thread stack. If an older build ever crashed instantly on launch with a
> stack-overflow error (`0xC00000FD`), updating fixes it; no configuration is needed.

### Linux/MacOS Instructions
To use a binary from the releases page on Linux/MacOS, do the following:

1. Download the latest [binary](https://github.com/Dark-Alex-17/coyote/releases) for your OS.
2. `cd` to the directory where you downloaded the binary.
3. Extract the binary with `tar -C /usr/local/bin -xzf coyote-<arch>.tar.gz` (Note: This may require `sudo`)
4. Now you can run `coyote`!

# Updating Coyote

Coyote can update itself in place. Running:

```shell
coyote --update
```

downloads the latest release from GitHub for your operating system and
architecture, replaces the running `coyote` binary, and reports the new version.
Restart Coyote afterwards for the update to take effect.

To update to a specific release instead of the latest, pass a version. Either pass
the bare version or the `v`-prefixed tag:

```shell
coyote --update v0.4.0
# or
coyote --update 0.4.0
```

If Coyote is already on the requested version, it reports that and makes no
changes.

## Package-manager installs

If Coyote was installed with Homebrew or `cargo install`, replacing the binary in
place would leave your package manager's records out of sync with the file on
disk. When `coyote --update` detects one of these installs it prints a warning
and:

* in an interactive terminal, asks for confirmation before continuing;
* in a non-interactive context (such as a script), refuses unless `--force` is
  passed.

```shell
coyote --update --force
```

For Homebrew and Cargo installs the recommended way to update remains your
package manager:

```shell
brew upgrade coyote                  # Homebrew
cargo install --locked coyote-ai     # Cargo
```

## Permissions

`coyote --update` replaces the binary at its current location. If that directory
is not writable by your user (for example a `coyote` placed in `/usr/local/bin`
by `root`), the update stops before downloading anything and asks you to re-run
with elevated permissions (e.g. with `sudo`) or to update through your package
manager.

Coyote can also be updated from within the REPL using the
[`.update` command](REPL).

# Tab-Completions
You can also enable tab completions to make using Coyote easier. To do so, add the following to your shell profile:
```shell
# Bash
# (add to: `~/.bashrc`)
source <(COMPLETE=bash coyote) 

# Zsh
# (add to: `~/.zshrc`)
source <(COMPLETE=zsh coyote)

# Fish
# (add to: `~/.config/fish/config.fish`)
source <(COMPLETE=fish coyote | psub)

# Elvish
# (add to: `~/.elvish/rc.elv`)
eval (E:COMPLETE=elvish coyote | slurp)

# PowerShell
# (add to: `$PROFILE`)
$env:COMPLETE = "powershell"
coyote | Out-String | Invoke-Expression
```

# Shell Integration
You can integrate Coyote's Shell Assistant into your shell for enhanced command-line assistance. Add the code in the
corresponding [shell integration script](https://github.com/Dark-Alex-17/coyote/tree/main/scripts/shell-integration) to your shell. Then, you can invoke Coyote to convert natural language to 
shell commands by pressing `Alt-e`. For example:

```shell
$ find all markdown files<Alt-e>
# Will be converted to:
find . -name "*.md"
```
