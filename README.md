# cmdpal

**A command palette for your terminal.** Know what you want to do but can't remember the flags? Search by task, see what each flag does, and fill in the arguments. The command updates as you type. Copy it or run it in your shell.

[Download cmdpal](https://github.com/Hike-12/cmdpal/releases/latest) · [Keyboard shortcuts](#shortcuts) · [Custom commands](#custom-commands)

![cmdpal inspecting an interactive rebase in Windows Terminal](docs/palette.png)

## Install

**You don't need Go to run cmdpal.** Pick a [release](https://github.com/Hike-12/cmdpal/releases/latest) for your computer. Choose `amd64` for Intel or AMD and `arm64` for Apple silicon or other ARM64 devices.

| System | Archive | After extracting |
| --- | --- | --- |
| Windows | `windows_*.zip` | Open PowerShell in the extracted folder and run `.\cmdpal.exe`. |
| macOS | `darwin_*.tar.gz` | Open Terminal in the extracted folder and run `./cmdpal`. |
| Linux | `linux_*.tar.gz` | Run `./cmdpal` in the extracted folder. |

To run `cmdpal` from any project, move the executable to a directory on your `PATH`. Each release includes SHA-256 checksums.

<details>
<summary>Install with Go 1.24 or newer</summary>

```sh
go install github.com/Hike-12/cmdpal@latest
```

From a local checkout, run `go install .`. Add the directory printed by `go env GOBIN` to your `PATH`. When it is empty, use the `bin` directory under `go env GOPATH`.

</details>

## Try it

Run `cmdpal` in a folder with a video. Press `/` and type `compress`. The inspector shows the FFmpeg command and explains its flags.

Press **Tab** to focus the file. Press **Ctrl+U** to clear it and type a filename, including any spaces. Tab again to edit the quality setting and output name. Check the preview, then press **Esc** and **c** to copy the command, or **Enter** to run it with FFmpeg installed.

## Shortcuts

Git, Node, Go, Rust, Docker, Python, and Make markers pin relevant recipes above the catalog. Recent Bash, Zsh, and PowerShell history can also move matching recipes to the top.

| Action | Keyboard | Mouse |
| --- | --- | --- |
| Filter recipes | `/`, then type | Click the search bar |
| Choose a recipe | Up or Down | Click a recipe or scroll the list |
| Edit an argument | Tab or Shift+Tab | Click its field |
| Cycle live suggestions (source builds after v0.1.0) | Ctrl+Space in a field | |
| Read more of the inspector | Page Up or Page Down | Scroll over the inspector |
| Copy the command | `c` from the list | **Copy** |
| Run the command | Enter | **Run Command** |
| Save a custom command | `n` from the list | **New** |
| Go back or quit | Esc, or `q` from the list | |

The inspector explains the command, previews your arguments, and marks it **Safe**, **Caution**, or **Destructive**. Destructive recipes ask for confirmation. When you run a command, cmdpal restores the terminal, prints the command, and gives it your terminal input and output. It also records it in the shell history file when one is known. Shells can reload disk history at different times.

The app uses PowerShell on Windows when available and your `$SHELL` on macOS and Linux. Recipes use tools such as Git, Docker, curl, and ffmpeg, which must be available on your `PATH`. On Linux, clipboard access uses `wl-copy`, `xclip`, or `xsel`.

## Custom commands

The first run creates `~/.cmdpal/commands.yaml` with an example. Use **New** for a quick entry, or edit the YAML to add defaults, flag descriptions, and a Windows variant.

```yaml
commands:
  - name: Search Git history
    command: git log --oneline -n {{count}}
    summary: Show the latest commits with one line per commit.
    safety: SAFE
    defaults:
      count: "10"
    flags:
      - name: --oneline
        description: Show the short hash and subject.
      - name: -n
        description: Limit the number of commits.
```

Leave placeholders like `{{count}}` unquoted. cmdpal handles the quoting for your shell. If you leave out `safety`, it defaults to `CAUTION`.

## License

[MIT](LICENSE)
