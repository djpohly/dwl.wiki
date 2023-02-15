### Description

This patch implements sequences for chained keybindings (like the dwm [keychord](https://dwm.suckless.org/patches/keychord/) patch).

_Notes_: 
- The maximum number of sequences is set to `5` in the `Keychord` struct for a given keybinding
- This original motivation was better support for [stumpwm](https://stumpwm.github.io/) style of keybindings

### Example

In the example below, the menu command is bound to the sequence `Control-t Control-O`.

```C
static const Keychord keychords[] = {
  /* Note that Shift changes certain key codes: c -> C, 2 -> at, etc. */
  /* count key_sequences                          function  argument */
  { 2, {{MODKEY, PREFIXKEY}, {MOD_CONTROL, XKB_KEY_o}},  spawn,    { .v = menucmd } }
};
```

### Download

- [2023-02-15](https://github.com/djpohly/dwl/compare/main...yveszoundi:dwl-customization:v0.4-keychord-2023-02-15.patch)

### Authors

- [Yves Zoundi](https://github.com/yveszoundi)