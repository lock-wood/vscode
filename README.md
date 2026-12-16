# lock-wood for Visual Studio Code

<p align="center">
  <img src="./images/icon.png" width="128" alt="logo">
</p>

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
npm run publish   # publish to the Marketplace (runs the build first)
```

### Releasing

1. Bump `version` in `package.json` and add an entry to `CHANGELOG.md`.
2. `npm run package` and install the `.vsix` locally to check it.
3. Push to GitHub. The Marketplace page resolves README images and links
   against the `repository` URL.
4. `npx vsce login lock-wood` (once, with an Azure DevOps personal access
   token that has the **Marketplace › Manage** scope), then `npm run publish`.

To preview changes, open this folder in VS Code and press <kbd>F5</kbd>. The
theme reloads in the Extension Development Host each time you run
`npm run build`.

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
