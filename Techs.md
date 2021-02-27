<div align="center" style="margin-bottom: 20px">
	<a href="#"><img src="images/logo-full.svg" width="150px" alt="Move.it" /></a>
	<h1 style="font-weight: 300;margin: 0">
		React <strong>NLW-04</strong>
	</h1>
</div>

<h2 style="font-weight: 300">
	🛠 Technologies and Tools
</h2>

In this project I use some tools and technologies, in topics below you can find that technologies and tools. I leave to you some settings I set on my **IDE** and extensions.

<div>
<h3 style="font-weight: 300;margin-top: 50px">
	Technologies
</h3>
<a href="#">
	<img src="https://img.shields.io/badge/react%20-%2320232a.svg?&style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React"/>
</a>

<a href="#">
	<img src="https://img.shields.io/badge/typescript%20-%23007ACC.svg?&style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</a>

<a href="#">
	<img alt="Next JS" src="https://img.shields.io/badge/next%20js%20-%23000000.svg?&style=for-the-badge&logo=next.js&logoColor=white"/>
</a>

<a href="#">
	<img alt="SASS" src="https://img.shields.io/badge/SASS%20-hotpink.svg?&style=for-the-badge&logo=SASS&logoColor=white" />
</a>
</div>

<div style="margin-top: 50px">
<h3 style="font-weight: 300">
	Tools
</h3>

As my IDE I use **Visual Studio Code**, some times I use **Web Storm**, but I prefer **Visual Studio Code**.

<a href="#">
	<img src="https://img.shields.io/badge/Visual_Studio_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white" alt="VS Code" />
</a>

<h4 style="font-weight: 300">
	Extensions & Settings
</h4>

In my **Visual Studio Code** I use this extensions:

-   [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
-   [Auto Import](https://marketplace.visualstudio.com/items?itemName=steoates.autoimport)
-   [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
-   [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2)
-   [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
-   [Colorize](https://marketplace.visualstudio.com/items?itemName=kamikillerto.vscode-colorize)
-   [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
-   [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
-   [Import Cost](https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost)
-   [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)
-   [SASS](https://marketplace.visualstudio.com/items?itemName=Syler.sass-indented)
-   [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)

And in my settings I have some changes:

```json
"workbench.iconTheme": "material-icon-theme",
	"material-icon-theme.folders.color": "#42a5f5",
	"material-icon-theme.files.associations": {
		"ormconfig.json": "database",
		"tsconfig.json": "tune",
		"*.proto": "3d",
		"*.model.js": "database",
		"*.routes.js": "routing",
		"*.routes.ts": "routing",
		"*.route.js": "routing",
		"*.route.ts": "routing",
	},
	"material-icon-theme.folders.associations": {
		"mockups": "template",
		"partials": "include",
		"media": "images",
		"infra": "app",
		"entities": "class",
		"schemas": "class",
		"typeorm": "database",
		"repositories": "mappings",
		"http": "container",
		"migrations": "tools",
		"modules": "components",
		"implementations": "core",
		"dtos": "typescript",
		"fakes": "mock",
		"websockets": "pipe",
		"protos": "pipe",
		"grpc": "pipe",
		"bootstrap": "lib",
		"latex": "docs",
		"presentation": "examples",
		"presentations": "examples",
		"mobile": "mobile",
		"wiki": "markdown",
		"report": "docs",
		"domain": "class",
		"implementation": "core",
		"providers": "include",
		"subscribers": "messages",
		"useCases": "controller",
		"kafka": "scripts",
		"main": "core",
		"default": "core",
		"cms": "core",
		"websocket": "pipe",
		"mappers": "meta",
		"_shared": "shared",
		"eslint-config": "tools",
		"auth": "secure",
		"*": "core"
	},
	"bracket-pair-colorizer-2.forceUniqueOpeningColor": true,
	"bracket-pair-colorizer-2.forceIterationColorCycle": true,
	"bracket-pair-colorizer-2.highlightActiveScope": true,
	"bracket-pair-colorizer-2.activeScopeCSS": [
		"borderStyle : solid",
		"borderWidth : 1px",
		"borderColor : {color}",
		"opacity: 0.5"
	],
	"bracket-pair-colorizer-2.showBracketsInGutter": true,
	"bracket-pair-colorizer-2.showBracketsInRuler": true,
	"bracket-pair-colorizer-2.rulerPosition": "Center",
	"autoimport.autoComplete": true,
	"emmet.syntaxProfiles": {
		"javascript": "jsx"
	},
	"emmet.includeLanguages": {
		"javascript": "javascriptreact"
	},
	"git.showInlineOpenFileAction": true,
	"git.postCommitCommand": "push",
	"merge-conflict.autoNavigateNextConflict.enabled": true,
	"git.allowForcePush": true,
	"git.enableSmartCommit": true,
	"git.autofetch": true,
	"git.confirmSync": false,
	"[javascript]": {
		"editor.defaultFormatter": "esbenp.prettier-vscode",
		"editor.formatOnPaste": true,
		"editor.formatOnType": true,
		"editor.tabSize": 4,
		"editor.detectIndentation": false,
		"editor.insertSpaces": false,
		"editor.formatOnSave": true
	},
	"javascript.suggest.enabled": true,
	"javascript.updateImportsOnFileMove.enabled": "never",
	"javascript.suggest.autoImports": true,
	"[typescript]": {
		"editor.formatOnPaste": true,
		"editor.defaultFormatter": "esbenp.prettier-vscode",
		"editor.tabSize": 4,
		"editor.detectIndentation": false,
		"editor.formatOnType": false,
		"editor.formatOnSave": true
	},
	"[typescriptreact]": {
		"editor.formatOnPaste": true,
		"editor.defaultFormatter": "esbenp.prettier-vscode",
		"editor.tabSize": 4,
		"editor.detectIndentation": false,
		"editor.formatOnType": false,
		"editor.formatOnSave": true
	},
	"[javascriptreact]": {
		"editor.defaultFormatter": "esbenp.prettier-vscode",
		"editor.formatOnPaste": true,
		"editor.formatOnType": true,
		"editor.tabSize": 4,
		"editor.detectIndentation": false,
		"editor.insertSpaces": false,
		"editor.formatOnSave": true
	},
	"typescript.suggest.enabled": true,
	"typescript.autoClosingTags": true,
	"typescript.preferences.quoteStyle": "single",
	"typescript.updateImportsOnFileMove.enabled": "never",
	"typescript.tsserver.log": "verbose",
	"typescript.suggest.autoImports": true,
	"eslint.validate": [
		"javascript",
		"typescript"
	],
	"workbench.editor.highlightModifiedTabs": true,
	"files.autoSave": "afterDelay",
	"editor.insertSpaces": false,
	"extensions.closeExtensionDetailsOnViewChange": true,
	"explorer.openEditors.visible": 0,
	"editor.autoIndent": "full",
	"editor.wordWrap": "on",
	"editor.autoClosingBrackets": "always",
	"editor.autoClosingQuotes": "always",
	"editor.tabSize": 4,
	"editor.tabCompletion": "on",
	"editor.detectIndentation": false,
	"editor.suggestOnTriggerCharacters": true,
	"editor.suggestSelection": "first",
	"editor.multiCursorModifier": "ctrlCmd",
	"editor.minimap.enabled": false,
	"editor.quickSuggestionsDelay": 0,
	"editor.snippetSuggestions": "top",
	"editor.rulers": [
		120
	],
	"editor.formatOnSave": true,
	"editor.quickSuggestions": {
		"other": true,
		"comments": true,
		"strings": true
	}
```

> **Note:** if you want use this settings you need open settings in **JSON** format (in **macOS** press `CMD + SHIFT + P` or in **Linux** press `CTRL + SHIFT + P` and search for **Preferences: Open Settings (JSON)**)

</div>
