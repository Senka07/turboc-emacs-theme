# turboc-emacs-theme

An Emacs theme that recreates the look of the classic **Borland Turbo C IDE**.

![screenshot](img/turboc.png)

## Installation

### Manual

```sh
mkdir -p ~/.emacs.d/themes
cp turbo-c-theme.el ~/.emacs.d/themes/
```

Then add to your `init.el`:

```elisp
(add-to-list 'custom-theme-load-path "~/.emacs.d/themes/")
(load-theme 'turbo-c t)
```

### use-package

```elisp
(use-package turbo-c-theme
  :vc (:url "https://github.com/Senka07/turboc-emacs-theme" :rev :newest)
  :config (load-theme 'turbo-c :no-confirm))
```

## Recommended font

For full authenticity, pair the theme with a VGA bitmap font such as [Px437 IBM VGA8](https://int10h.org/oldschool-pc-fonts/), *Perfect DOS VGA 437*, or *MxPlus IBM VGA 8x16*:

```elisp
(set-face-attribute 'default nil :family "Px437 IBM VGA8" :height 140)
```

## Palette

| Role            | Color     |
| --------------- | --------- |
| Background      | `#0000A8` |
| Default text    | `#FFFF55` |
| Keywords / types| `#FFFFFF` |
| Preprocessor    | `#55FFFF` |
| Strings/comments| `#AAAAAA` |
| Cursor          | `#FFAA00` |
| Mode line       | `#AAAAAA` |

## Supported faces

Includes styling for `font-lock`, `org-mode`, `dired`, `magit`, `company`, `flycheck`, `isearch`, `show-paren-match`, line numbers, mode line, and more.

## License

GPL-3.0
