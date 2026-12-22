# Dotfiles <!-- omit in toc -->

![test-chezmoi-apply](https://github.com/qq88976321/dotfiles/actions/workflows/test-chezmoi-apply.yaml/badge.svg)

My linux dotfiles and daily used tools, managed with [chezmoi](https://www.chezmoi.io). The minimum supported version is Ubuntu 24.04.

## Table of Contents <!-- omit in toc -->

- [Preface](#preface)
- [Prerequisites](#prerequisites)
    - [Tools](#tools)
    - [Font](#font)
- [How to Use](#how-to-use)
- [Key Bindings](#key-bindings)
    - [i3](#i3)
    - [herdr](#herdr)
    - [tmux](#tmux)
        - [tmux-yank](#tmux-yank)
            - [Normal Mode](#normal-mode)
            - [Copy Mode](#copy-mode)
        - [tmux-open](#tmux-open)
        - [tmux-jump](#tmux-jump)
        - [extrakto](#extrakto)
        - [Tmux Plugin Manager](#tmux-plugin-manager)
    - [tig](#tig)
        - [Generic bindings](#generic-bindings)
        - [Main bindings](#main-bindings)
    - [vim](#vim)

## Preface

- **Window Manager**: i3-wm with polybar
- **Terminal**: kitty with herdr
- **Shell**: zsh with oh-my-zsh and powerlevel10k
- **Dev tools**: managed by mise
- **Editor**: mainly vscode (which is not included in the dotfiles), but also vim for quick edit in terminal

![screenshot](images/preface.png)

## Prerequisites

These dotfiles and softwares are customized according to personal preferences and development needs. You may need to adjust them to fit your own workflow.

### Tools

These are the main tools. See [docs/bootstrap.md](docs/bootstrap.md) for how to install them.

#### Desktop

- [i3](https://github.com/i3/i3)
- [polybar](https://github.com/polybar/polybar)
- [picom](https://github.com/yshui/picom)
- [rofi](https://github.com/davatorium/rofi)
- [dunst](https://github.com/dunst-project/dunst)
- [flameshot](https://github.com/flameshot-org/flameshot)
- [fcitx5](https://github.com/fcitx/fcitx5)
- [i3lock](https://github.com/i3/i3lock)
- [i3lock-fancy](https://github.com/meskarune/i3lock-fancy) (upstream; only its lock icons are used)
- [ImageMagick](https://imagemagick.org)

#### Terminal and Shell

- [kitty](https://github.com/kovidgoyal/kitty)
- [herdr](https://herdr.dev)
- [tmux](https://github.com/tmux/tmux) (optional, replaced by herdr; its config is kept as a fallback)
- [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh)
- [powerlevel10k](https://github.com/romkatv/powerlevel10k)
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)
- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)

#### Git

- [tig](https://github.com/jonas/tig)
- [diff-highlight](https://github.com/git/git/tree/master/contrib/diff-highlight)
- [git-interactive-rebase-tool](https://github.com/MitMaro/git-interactive-rebase-tool)

#### Managed by mise

[mise](https://github.com/jdx/mise) installs the CLI dev tools. The full list with versions is in [config.toml](home/private_dot_config/mise/config.toml).

- **Shell**: [atuin](https://github.com/atuinsh/atuin), [fzf](https://github.com/junegunn/fzf), [zoxide](https://github.com/ajeetdsouza/zoxide), [fd](https://github.com/sharkdp/fd), [ripgrep](https://github.com/BurntSushi/ripgrep), [dust](https://github.com/bootandy/dust), [pay-respects](https://github.com/iffse/pay-respects)
- **Git**: [gh](https://github.com/cli/cli), [glab](https://gitlab.com/gitlab-org/cli), [git-absorb](https://github.com/tummychow/git-absorb), [git-cliff](https://github.com/orhun/git-cliff)
- **AI agents**: [opencode](https://github.com/anomalyco/opencode), [gemini-cli](https://github.com/google-gemini/gemini-cli), [agent-browser](https://github.com/vercel-labs/agent-browser)
- **Languages**: Go, Node.js (with pnpm), Python, TypeScript
- **Kubernetes and containers**: [k9s](https://github.com/derailed/k9s), [kubecolor](https://github.com/kubecolor/kubecolor), [helm](https://github.com/helm/helm), [helmfile](https://github.com/helmfile/helmfile), [crane](https://github.com/google/go-containerregistry), [oras](https://github.com/oras-project/oras), [trivy](https://github.com/aquasecurity/trivy)
- **Lint and format**: [biome](https://github.com/biomejs/biome), [oxlint and oxfmt](https://github.com/oxc-project/oxc), [typos](https://github.com/crate-ci/typos), [conftest](https://github.com/open-policy-agent/conftest)

### Font

Please take a look at [Meslo Nerd Font patched for Powerlevel10k](https://github.com/romkatv/powerlevel10k/blob/master/font.md).

## How to Use

Install the `chezmoi` command and dotfiles from this GitHub dotfile repo on a new machine with this command:

```sh
# Option 1: installed by curl
$ sh -c "$(curl -fsLS https://chezmoi.io/get)" -- init --apply qq88976321
# Option 2: installed by wget
$ sh -c "$(wget -qO- https://chezmoi.io/get)" -- init --apply qq88976321

# And then fill in prompts or just leave it empty if you don't need it
# The config file, typically ~/.config/chezmoi/chezmoi.toml, is specific to the local machine.
# [GUI] Does this machine need desktop environment and applications (y/n)?
# [Git] Username?
# [Git] Email address?
# [Git] Private git repository?
# [Git] MR namespaces for kitty URL hints?
```

Git commits are signed with the SSH key `~/.ssh/id_ed25519`, so make sure it exists.

For the full setup of a new machine (apt packages, mise, docker, self-built tools, fonts), see [docs/bootstrap.md](docs/bootstrap.md).

## Key Bindings

Here are my daily used key bindings, which may not include all the key bindings supported by these tools.

### [i3](https://github.com/i3/i3)

| key                                     | description                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `win` (Mod4)                            | modifier                                                                    |
| $mod+`enter`                            | open terminal                                                               |
| $mod+`shift`+`q`                        | close focused window                                                        |
| $mod+`d`                                | open rofi                                                                   |
| $mod+`h` / $mod+`Left`                  | focus left                                                                  |
| $mod+`j` / $mod+`Down`                  | focus down                                                                  |
| $mod+`k` / $mod+`Up`                    | focus up                                                                    |
| $mod+`l` / $mod+`Right`                 | focus right                                                                 |
| $mod+`shift`+`h` / $mod+`shift`+`Left`  | move focused window left                                                    |
| $mod+`shift`+`j` / $mod+`shift`+`Down`  | move focused window down                                                    |
| $mod+`shift`+`k` / $mod+`shift`+`Up`    | move focused window up                                                      |
| $mod+`shift`+`l` / $mod+`shift`+`Right` | move focused window right                                                   |
| $mod+`shift`+`space`                    | toggle tiling / floating                                                    |
| $mod+<0 to 9>                           | switch to workspace <0 to 9>                                                |
| $mod+`shift`+<0 to 9>                   | move focused container to workspace <0 to 9>                                |
| $mod+`p` / $mod+`n`                     | switch to previous / next workspace                                         |
| $mod+`shift`+`m`                        | move current workspace to the next monitor                                  |
| $mod+`f`                                | toggle fullscreen                                                           |
| $mod+`s` / $mod+`w` / $mod+`e`          | stacked / tabbed / split layout                                             |
| `Print`                                 | take a screenshot with flameshot                                            |
| $mod+`shift`+`c`                        | reload the configuration file                                               |
| $mod+`shift`+`r`                        | restart i3 inplace                                                          |
| $mod+`shift`+`e`                        | exit i3                                                                     |
| `Scroll Lock`                           | lock screen with a blurred screenshot and blank the monitors                |
| $mod+`r`                                | enter resize mode                                                           |
| $mod+`mouse right click`                | resize window                                                               |

### [herdr](https://herdr.dev)

The key bindings follow my old tmux ones. Except for `ctrl`+<1 to 9>, first press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key                                | description                                   |
| ---------------------------------- | --------------------------------------------- |
| `ctrl`+<1 to 9> (without prefix)   | jump to agent <1 to 9>                        |
| `?`                                | list all key bindings                         |
| `\|` / `v`                         | split pane side by side                       |
| `-`                                | split pane top and bottom                     |
| `h` `j` `k` `l` / `<arrow>`        | focus pane                                    |
| `o`                                | focus next pane                               |
| `;`                                | focus last active pane                        |
| `z`                                | zoom pane                                     |
| `x`                                | close pane                                    |
| `c`                                | create a new tab                              |
| `p` / `n`                          | previous / next tab                           |
| <1 to 9>                           | switch to tab <1 to 9>                        |
| `,`                                | rename current tab                            |
| `&`                                | close current tab                             |
| `w`                                | choose a workspace from a list                |
| `$`                                | rename current workspace                      |
| `e`                                | edit scrollback                               |
| `/`                                | search scrollback (copy-search plugin)        |
| `tab`                              | extract tokens on screen (copy-search plugin) |
| `shift`+`o`                        | open notification target                      |
| `d`                                | detach                                        |

### [tmux](https://github.com/tmux/tmux)

I have replaced tmux with herdr and keep this config only as a fallback.

First press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key       | description                    |
| --------- | ------------------------------ |
| `?`       | list all key bindings          |
| `\|`      | split window horizontally      |
| `-`       | split window vertically        |
| `<arrow>` | select pane                    |
| `p`       | previous window                |
| `n`       | next window                    |
| `c`       | create a new window            |
| `,`       | rename current window          |
| `&`       | kill current window            |
| `w`       | choose a window from a list    |
| `/`       | enter copy mode and search     |
| `R`       | source .tmux.conf              |

#### [tmux-yank](https://github.com/tmux-plugins/tmux-yank)

##### Normal Mode

First press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key | description                                                        |
| --- | ------------------------------------------------------------------ |
| `y` | copies text from the command line to the clipboard                 |
| `Y` | copy the current pane's current working directory to the clipboard |

##### Copy Mode

| key | description                                                          |
| --- | -------------------------------------------------------------------- |
| `y` | copy selection to system clipboard                                   |
| `Y` | copy selection to system clipboard, and paste it to the command line |

#### [tmux-open](https://github.com/tmux-plugins/tmux-open)

| key         | description                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------- |
| `o`         | open a highlighted selection with the system default program. open for OS X or xdg-open for Linux |
| `ctrl`-`o`  | open a highlighted selection with the $EDITOR                                                     |
| `shift`-`s` | search the highlighted selection directly using google                                            |

#### [tmux-jump](https://github.com/schasse/tmux-jump)

First press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key | description                                      |
| --- | ------------------------------------------------ |
| `s` | jump to a word on screen by its first character  |

#### [extrakto](https://github.com/laktak/extrakto)

First press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key   | description                                                              |
| ----- | ------------------------------------------------------------------------ |
| `tab` | fuzzy find text on screen, then `tab` to copy it or `enter` to insert it |

#### [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)

First press the prefix key `ctrl`+`space`, released and then press the key listed below.

| key       | description                                                                                 |
| --------- | ------------------------------------------------------------------------------------------- |
| `I`       | installs new plugins from GitHub or any other git repository and refreshes TMUX environment |
| `U`       | updates plugin(s)                                                                           |
| `alt`+`u` | remove/uninstall plugins not on the plugin list                                             |

### [tig](https://github.com/jonas/tig)

#### Generic bindings

| key | description                      |
| --- | -------------------------------- |
| `g` | go to the first line             |
| `G` | go to the last line              |
| `c` | copy commit id to clipboard      |
| `M` | copy commit message to clipboard |

#### Main bindings

| key | description                    |
| --- | ------------------------------ |
| `R` | start git rebase at the commit |
| `F` | fixup the commit               |
| `A` | amend the last commit          |
| `C` | cherry-pick this commit        |

### vim

TODO: still have a lot to learn

See [Clipboard over OSC 52 (tmux + vim)](docs/clipboard-osc52.md) for how
yanks reach the local clipboard over ssh and tmux.
