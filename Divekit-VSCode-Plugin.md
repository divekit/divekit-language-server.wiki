## Beschreibung

Das Divekit Plugin für VSCode nutzt ebenfalls den [Divekit Language Server](https://github.com/divekit/divekit-language-server) als Server, genau so wie das IntelliJ Plugin. Allerdings unterscheiden sich die Implementierungen der beiden Language-Client Plugins deutlich. Visual Studio Code basiert auf dem [Electron](https://github.com/electron/electron) Framework, welches wiederum auf [Node.js](https://nodejs.org/en/) basiert. Deswegen ist das Plugin beziehungsweise die Extension auch in Typescript implementiert.

Das Divekit Plugin ist bereits im VisualStudio Marketplace veröffentlicht und kann unter folgendem Link direkt aufgerufen werden: 
https://marketplace.visualstudio.com/items?itemName=Divekit.divekit

Visual Studio Code unterstützt das Language Server Protocol schon von Haus aus. Um es nutzen zu können muss lediglich die Dependency für den Language Client in der [package.json](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/package.json#L18) mit eingebunden werden. Dies bietet den Vorteil, dass das Plugin mit allen neueren Versionen von Visual Studio Code problemlos funktioniert.

## Erstellen einer Visual Studio Code Extension

Das Erstellen eines Extension Stub's ist dank [Yeoman](https://yeoman.io/learning/) recht einfach. Um Yeoman zu nutzen muss es einfach via npm mit dem Befehl `npm install -g yo generator-code` über die Kommandozeile installiert werden. Ist Yeoman erfolgreich installiert, kann man das Tool mit `yo code` starten und mit der Basiskonfiguration beginnen. Das Tool erfragt die wichtigsten Eigenschaften und generiert dann anschließend den Stub. Für das Divekit Language Plugin habe ich eine Extension vom Typ "New Language Support" generiert, die Dateien mit den Endungen `.java` und `.md` mit der neuen Sprache "Divekit" assoziiert. 

Die wichtigste Konfigurationsdatei der Extension ist die [package.json](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/package.json). Hier werden alle grundlegenden Informationen wie Name, Version und Beschreibung oder ein Link zu einem Sourcecode Repository sowie das Icon für den Plugin Store angegeben.

Hier findet sich zum Beispiel auch der Eintrag "activationEvents".

[[images/activation.png]]

Durch `onLanguage:divekit` geben wir der Extension die Anweisung, ihre `activate` Funktion auszuführen, wenn VSCode die "Divekit" Sprache in einem geöffneten File feststellt. Die Festellung erfolgt in der Regel automatisch über die Dateiendung. Mit welchen Dateiendungen die Divekit Sprache assoziiert werden soll, haben wir weiter unten unter `contributes` festgelegt. 

[[images/divekit-language.png]]

Die `language-configuration.json` und die `./syntaxes/divekit.tmLanguage.` wurden hier automatisch von Yeoman generiert. 
Alternativ lässt sich die assoziierte Sprache auch manuell über einen Klick auf die Sprache in der Symbolleiste unterhalb des Editors ändern. Dies ist zum Beispiel praktisch, wenn man von der Divekit Code Completion auf die normale Java Code Completion wechseln möchte.

[[images/select-language.png]]

Die `activate()` Funktion, die bei oben beschriebenem Event ausgeführt wird, ist in der Datei [extension.ts](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/src/extension.ts) zu finden. Hier wird über die [VSCode Extension API](https://code.visualstudio.com/api/references/vscode-api) überprüft, ob die Extension über die Settings aktiviert wurde und ob die eingetragenen Pfade zur Language Server JAR und den Config-Dateien korrekt sind.
Ist dies der Fall, starten wir den Language Server und geben eine Notification aus. Ab jetzt stehen die aus den Config-Dateien generierten Completion Items im Editor bereit. Bei Änderungen in den Config-Dateien werden diese automatisch aktualisiert.

## Settings

Die zusätzlichen Einstellungen für das Divekit Plugin wurden auch über die package.json konfiguriert. Hier wird ein [Contribution Point](https://code.visualstudio.com/api/references/contribution-points#contributes.configuration) namens `Configuration` angelegt. Über eine Punkt-Notation können hier Unterpunkte etc. angelegt werden. Die hier eingetragenen Einstellungen erscheinen, wenn das Plugin installiert wurde, in den Settings von VSCode.

[[images/configuration.png]]

## Tests

Ähnlich wie bei dem Divekit IntelliJ Plugin gibt es auch für das VSCode Plugin einen [Test](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/src/test/completion.test.ts), der die Funktionalität der Code Completion überprüft. Der Test für das VSCode Plugin ist allerdings dank VSCode API etwas unkomplizierter.

## Veröffentlichen einer neuen Version

Der VSCode Extension Marketplace läuft über Microsofts Azure DevOps. Hier wird ein Azure DevOps Account benötigt um Extensions zu veröffentlichen. In dem Account muss daraufhin eine "Organisation" angelegt werden. Die Organisation für das Divekit Plugin habe ich ebenfalls Divekit genannt. 

Wenn man Änderungen an der Extension vornimmt ist die Veröffentlichung dieser sehr bequem. Hierzu muss man lediglich in der [package.json](https://github.com/divekit/divekit-language-plugin-vscode/blob/master/package.json eine höhere Version angeben und die Library [vsce](https://github.com/microsoft/vscode-vsce) bei sich installieren. Anschließend benötigt man noch einen Personal Access Token. Diesen kann man sich über die Azure DevOps Organisation erzeugen. Mehrere Entwickler können den selben Token nutzen, dieser sollte jedoch nie öffentlich ersichtlich sein.

Hat man sein Personal Access Token, kann man dieses von der Windows Kommandozeile im Project Root aus mit `vsce login [TOKEN]` registrieren. Dies muss man nur einmal machen. Danach kann man immer sofort mit `vsce publish` die neue Version veröffentlichen.

Die offizielle Dokumentation zur Veröffentlichung von Extensions findet sich hier: https://code.visualstudio.com/api/working-with-extensions/publishing-extension

## Quellen

1. Visual Studio Code Dokumentation
    1. [Contribution Points](https://code.visualstudio.com/api/references/contribution-points)
    2. [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)
    3. [Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)