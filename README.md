# ghostty config

My [Ghostty](https://ghostty.org) terminal config, using the built-in
`Dark Modern` theme (VS Code's terminal colors).

| File | Description |
|---|---|
| `config` | `Dark Modern` theme, font, window, cursor and `ctrl+a` split/tab keybinds |
| `themes/VSCode Dark Soft` | Optional: VS Code Dark+ *editor* syntax colors as the ANSI palette (softer). Enable with `theme = VSCode Dark Soft` in `config` |

Pairs with my oh-my-posh theme:
[oh-my-posh-config](https://github.com/david-bielen/oh-my-posh-config).

## Setup on a new machine

### 1. Install Ghostty

```zsh
brew install --cask ghostty
```

### 2. Install the font

The config uses `SF Mono Powerline`. Install it, or change `font-family` in
`config` to a font you have (e.g. a Nerd Font, which oh-my-posh also needs):

```zsh
brew install --cask font-jetbrains-mono-nerd-font
```

### 3. Clone this repo

Back up any existing config first, then clone:

```zsh
git clone https://github.com/david-bielen/ghostty-config.git ~/.config/ghostty
```

### 4. Reload Ghostty

Press `Cmd+Shift+,` or restart Ghostty. Check the config with:

```zsh
ghostty +validate-config
```

## macOS gotcha: second config file

On macOS, Ghostty also reads
`~/Library/Application Support/com.mitchellh.ghostty/config.ghostty`, which
loads **after** `~/.config/ghostty/config` and overrides it. If changes from
this repo don't seem to apply, check whether that file exists and remove or
empty it.

## Updating

```zsh
git -C ~/.config/ghostty pull
```

Then reload Ghostty with `Cmd+Shift+,`.

## Keybinds

`ctrl+a` is the leader key.

| Keys | Action |
|---|---|
| `ctrl+a` `v` / `r` | Split right |
| `ctrl+a` `h` / `d` | Split down |
| `ctrl+a` `l` | Split left |
| `ctrl+a` `u` | Split up |
| `ctrl+a` arrow keys | Move between splits |
| `ctrl+a` `t` | New tab |
| `ctrl+a` `q` | Close split |
| `ctrl+a` `ctrl+a` | Send a literal `ctrl+a` |
| `shift+enter` | Send escape + enter |
