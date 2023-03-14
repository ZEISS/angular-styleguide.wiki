### Schematics

* [Angular schematics](https://angular.io/guide/schematics)
* [NgRx schematics](https://v7.ngrx.io/guide/schematics)

### Plugins

* [VS Code](https://code.visualstudio.com/)
    * [Angular Language Service](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template) - Provides a rich editing experience for Angular templates, both inline and external templates
    * [Angular Snippets](https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2) - Adds snippets for Angular for TypeScript and HTML
    * [Angular Files](https://marketplace.visualstudio.com/items?itemName=alexiv.vscode-angular2-files) - Quickly scaffold angular file templates
    * [IntelliCode](https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.vscodeintellicode) - Provides AI-assisted development features for Python, TypeScript/JavaScript and Java
    * [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - Opinionated code formatter, which enforces a consistent style
    * [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense) - autocompletes filenames
* [IntelliJ](https://www.jetbrains.com/idea/) Ultimate / [Webstorm](https://www.jetbrains.com/de-de/webstorm/)
    * [Karma](https://plugins.jetbrains.com/plugin/7287-karma) - For executing karma test cases
    * [Prettier](https://plugins.jetbrains.com/plugin/10456-prettier) - Integration of prettier for code formatting

### Pitfalls

VSCode users need to configure Prettier as the default formatter by editing the [settings.json](https://code.visualstudio.com/docs/getstarted/settings#_settingsjson) file:

```JSON
"[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```