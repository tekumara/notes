# Option–Arrow word navigation in terminals

A terminal sends bytes for a keypress; the program currently reading those bytes decides what they mean. A zsh `bindkey` only applies while zsh is editing its command line. It does not control the `/` search prompt in `less` or other interactive programs.

## What we found

In the super.engineering (Superconductor) terminal, `cat -v` showed `^[[1;3D` for Option–Left. That is `ESC [ 1 ; 3 D`, a modified-left-arrow sequence. Zsh had no binding for it, so pressing the key at its prompt could leave `;3D` in the input. We have not separately captured Option–Right, but its corresponding sequence is normally `^[[1;3C`.

Kitty has explicit mappings in `~/.config/kitty/kitty.conf` that send `ESC b` and `ESC f` for Alt–Left/Right. Zsh already understands those as backward-word and forward-word. Ghostty has these are defaults. There is no evidence yet that Superconductor offers a setting to remap the raw bytes sent by its terminal, even though it offers configurable app shortcuts and commands.

## Zsh: already configured

Near the end of `~/.zshrc`, after plugins, we added:

```zsh
# super.engineering terminal sends modified arrow sequences for Option+Left/Right.
bindkey $'\e[1;3D' backward-word
bindkey $'\e[1;3C' forward-word
```

## `less`

`less` uses its own line editor for `/` searches, so zsh's bindings cannot fix Option–Arrow there. This installation of `less` (version 668) reads a text `~/.lesskey` file. To support the modified-arrow sequences while editing search text, create `~/.lesskey` with:

```text
#line-edit
\e[1;3D  word-left
\e[1;3C  word-right
```

## diagnosis

To diagnose another terminal, run `cat -v`, press the key, then Ctrl-C. The output identifies the bytes to bind in the program that handles that prompt.
