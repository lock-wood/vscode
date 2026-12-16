# lock-wood for Visual Studio Code

<p align="center">
  <img src="./images/icon.png" width="128" alt="logo">
</p>

## Gallery
Typescript

![typescript](https://raw.githubusercontent.com/lock-wood/vscode/00265f544cafbd03f249338cdb2d7460f44ccb93/images/ts.png)

Python

![python](https://raw.githubusercontent.com/lock-wood/vscode/refs/heads/main/images/python.png)

Bash

![bash](https://raw.githubusercontent.com/lock-wood/vscode/refs/heads/main/images/bash.png)



A calm, muted dark colour scheme: charcoal backgrounds with dusty rose, sage
green, soft ochre, slate blue, mauve and muted cyan accents.

The syntax mapping matches the [Neovim port](https://github.com/lock-wood/neovim),
and the integrated terminal uses the same ANSI colours as the
[kitty and alacritty ports](https://github.com/lock-wood/lock-wood-theme).

## Install

From the Marketplace: search for **lock-wood** in the Extensions view, then
run **Preferences: Color Theme** and choose **lock-wood**.

From a `.vsix` file:

```sh
code --install-extension lock-wood-0.1.0.vsix
```

## Development

The theme JSON is generated from the palette in `scripts/build.mjs`. Edit
that file, not `themes/lock-wood-color-theme.json`.

```sh
npm install       # once, installs vsce
npm run build     # regenerate themes/lock-wood-color-theme.json
npm run package   # build a .vsix (runs the build first)
```

## Customising

Override any colour in your `settings.json`:

```jsonc
"workbench.colorCustomizations": {
  "[lock-wood]": { "editor.background": "#000000" }
},
"editor.tokenColorCustomizations": {
  "[lock-wood]": {
    "textMateRules": [
      { "scope": "keyword", "settings": { "fontStyle": "" } }
    ]
  }
}
```

## License

[MIT](LICENSE)
