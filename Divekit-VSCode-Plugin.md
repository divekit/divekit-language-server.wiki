## Beschreibung

Das Divekit Plugin für VSCode nutzt ebenfalls den [Divekit Language Server](https://github.com/divekit/divekit-language-server) als Server, genau so wie das IntelliJ Plugin. Allerdings unterscheiden sich die Implementierungen der beiden Language-Client Plugins deutlich. Visual Studio Code basiert auf dem [Electron](https://github.com/electron/electron) Framework, welches wiederum auf [Node.js](https://nodejs.org/en/) basiert. Deswegen ist das Plugin beziehungsweise die Extension auch in Typescript implementiert.

Das Plugin ist bereits im VisualStudio Marketplace veröffentlicht und kann unter folgendem Link direkt aufgerufen werden: 
https://marketplace.visualstudio.com/items?itemName=Divekit.divekit

Visual Studio Code unterstützt das Language Server Protocol schon von Haus aus. Um es nutzen zu können muss lediglich die Dependency für den Language Client in der [package.json](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/package.json#L18) mit eingebunden werden. Dies bietet den Vorteil, dass das Plugin mit allen neueren Versionen von Visual Studio Code funktioniert.

## Erstellen einer Visual Studio Code Extension

Das Erstellen eines Extension Stub's ist dank [Yeoman](https://yeoman.io/learning/) recht einfach. Um Yeoman zu nutzen muss es einfach via npm mit dem Befehl `npm install -g yo generator-code` installiert werden. 
...

## Settings 

[Contribution Points](https://code.visualstudio.com/api/references/contribution-points#contributes.configuration)
[Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)
[Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publishing-extensions)