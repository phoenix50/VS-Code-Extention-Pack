# VS Code Extension Packages

This repository bundles a collection of essential VS Code extensions for our development team, organized into specific packs to standardize the environment and boost productivity.

## 📦 Included Extension Packs

### 1. [Basic Frontend Extension Pack](./basic-fontend-extension-pack)

**Display Name:** My Team Extension Pack
**Description:** A collection of essential VS Code extensions for our team.

#### **Included Extensions:**

**🧹 Code Quality & Formatting**

- **[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)** (`dbaeumer.vscode-eslint`)
- **[Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)** (`esbenp.prettier-vscode`)
- **[Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)** (`stylelint.vscode-stylelint`)
- **[Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)** (`streetsidesoftware.code-spell-checker`)
- **[Gremlins tracker](https://marketplace.visualstudio.com/items?itemName=nhoizey.gremlins)** (`nhoizey.gremlins`)
- **[Version Lens](https://marketplace.visualstudio.com/items?itemName=pflannery.vscode-versionlens)** (`pflannery.vscode-versionlens`)

**🚀 Productivity & Workflow**

- **[Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)** (`Gruntfuggly.todo-tree`)
- **[Todo Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight)** (`wayou.vscode-todo-highlight`)
- **[Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)** (`aaron-bond.better-comments`)
- **[Document This](https://marketplace.visualstudio.com/items?itemName=oouo-diogo-perdigao.docthis)** (`oouo-diogo-perdigao.docthis`)
- **[Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)** (`christian-kohler.path-intellisense`)
- **[DotENV](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv)** (`mikestead.dotenv`)
- **[i18n Ally](https://marketplace.visualstudio.com/items?itemName=lokalise.i18n-ally)** (`lokalise.i18n-ally`)

**🎨 Frontend & UI**

- **[CSS Peek](https://marketplace.visualstudio.com/items?itemName=pranaygp.vscode-css-peek)** (`pranaygp.vscode-css-peek`)
- **[Auto Complete Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-complete-tag)** (`formulahendry.auto-complete-tag`)
- **[Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)** (`PKief.material-icon-theme`)
- **[Glint](https://marketplace.visualstudio.com/items?itemName=typed-ember.glint-vscode)** (`typed-ember.glint-vscode`)

**📦 Git Integration**

- **[Git Extension Pack](https://marketplace.visualstudio.com/items?itemName=doggy8088.git-extension-pack)** (`doggy8088.git-extension-pack`)

---

### 2. [Vue Extension Pack](./vue-extension-pack)

**Display Name:** My Team Vue Pack
**Description:** Essential Vue.js extensions for our team.

#### **Included Extensions:**

- **[Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar)** (`Vue.volar`) - Official Vue extension (previously Volar).
- **[Vue Snippets](https://marketplace.visualstudio.com/items?itemName=sdras.vue-vscode-snippets)** (`sdras.vue-vscode-snippets`) - Vue.js snippets.
- **[Vitest](https://marketplace.visualstudio.com/items?itemName=vitest.explorer)** (`vitest.explorer`) - Run and debug Vitest tests.

---

## Installation

To install any of these packs, ensure you have the `.vsix` file generated or search for them in the marketplace if published.

For manual installation:

1. Open VS Code extensions view (`Ctrl+Shift+X`).
2. Click the `...` "More Actions" menu.
3. Select **Install from VSIX...**
4. Navigate to the desired pack folder and select the `.vsix` file.

## Contributing

1. Modify the `package.json` in the respective extension pack folder.
2. Increment the version number.
3. Update this README if necessary.
4. Run `vsce package` inside the folder to generate a new `.vsix`.
