## Beschreibung

Das Plugin für IntelliJ wurde mit Hilfe des [Developer Guides](https://plugins.jetbrains.com/docs/intellij/getting-started.html) von Jetbrains entwickelt. Ich habe mich für eine Umsetzung mit [Gradle](https://gradle.org/) entschieden. 

Es ist bereits im JetBrains Marketplace veröffentlicht und kann unter folgendem Link direkt gefunden werden: https://plugins.jetbrains.com/plugin/16863-divekit.

Da IntelliJ von Haus aus keine Implementierung des Language Server Protocols bietet, nutze ich die Client-Library [LSP4IntelliJ](https://github.com/ballerina-platform/lsp4intellij), welche ich über die "dependencies" in der Datei build.gradle mit in das Projekt einbinden kann.

[[images/buildGradle.png]]

Die Library liefert alle benötigten Funktionen um einen Language Server mit IntelliJ unter bestimmten Bedingungen zu starten. Ein Nachteil ist jedoch, dass die Library durch ihren Third-Party-Support nicht mit der aktuellsten Version von IntelliJ kompatibel ist. Die zurzeit (Stand: 10.06.2021) aktuellste Version von IntelliJ, die unterstützt wird, ist 2019.3.5.

Zum Starten des Divekit Language Servers habe ich mich für eine [StartupActivity](https://github.com/JetBrains/intellij-community/blob/master/platform/core-api/src/com/intellij/openapi/startup/StartupActivity.java), konkret [DivekitStartupActivity](https://github.com/divekit/divekit-language-plugin-intellij/blob/master/src/main/java/thkoeln/archilab/DivekitLanguagePlugin/DivekitStartupActivity.java) entschieden. Der Code in der runActivity() Methode einer StartupActivity wird jedes mal ausgeführt, wenn ein Projekt in IntelliJ geöffnet wird.

Der Divekit Language Server und die DivekitStartupActivity müssen anschließend in der [plugin.xml](https://github.com/divekit/divekit-language-plugin-intellij/blob/master/src/main/resources/META-INF/plugin.xml) Datei als Extension registriert werden. 
Für den Language Server fügen wir dort einen completion.contributor hinzu, für die StartupActivity eine PostStartupActivity. Dies hat den großen Vorteil, dass wir jedes mal wenn ein Projekt geöffnet wird prüfen können, ob es sich um ein Projekt handelt, das für den Divekit Language Server geeignet ist. Bei der Prüfung wird lediglich darauf geachtet ob die Config-Dateien an dem zu erwartenden Ort vorhanden sind. Anschließend wird noch geprüft ob in den Einstellungen bereits ein Pfad zu der Divekit Language Server JAR-Datei angegeben wurde.

[[images/pluginCheck.png]]

Wenn diese Bedingungen zutreffen, wird eine Notification ausgegeben und der Server kann gestartet werden.
Die durch das Plugin gelieferte Funktionalität erlaubt es uns sogar den Server nur auf das aktuelle Projekt zu registrieren. Wenn wir also parallel noch weitere Projekte geöffnet haben, bekommen wir in diesen keine Code Completion vom Divekit Language Server in `*.md` oder `*.java` Files angezeigt. 

[[images/startLS.png]]

Ebenso lässt sich Konfigurieren, welche Datei-Typen wir mit dem Language Server unterstützen wollen. In unserem Fall sind es die Dateiendungen `.md` für Markdown-Dateien und `.java` für Java-Dateien. 

Öffnet man nun eine solche Datei, erscheint unten auf der Info-Icon Leiste, wo auch zum Beispiel der aktuelle Branch angezeigt wird, ein Widget. Wenn alles funktioniert hat, ist dieses Widget grün. Wenn es zu Fehlern kam, rot. Ist es rot, kann der Server über einen Linksklick auf das Widget und Auswählen der Option `Restart` neugestartet werden.

[[images/widget.png]]

### Settings

Wie oben bereits erwähnt, wird vor dem Starten des Divekit Language Servers geprüft, ob in den Einstellungen der Pfad zu dem JAR-File eingetragen wurde. Der Pfad wird also über eine neu hinzugefügte Einstellungsmöglichkeit, den Divekit Settings, abgefragt. Diese befinden sich in den IntelliJ Settings unter Tools -> Divekit: Settings. Dort muss vor dem Öffnen des automated-repo-setup Projekts der absolute Pfad zu der erstellten Language Server JAR angegeben werden. 

[[images/settings.png]]

Die absoluten Pfade für die `variationsConfig.json` und `variableExtensionsConfig.json` sind optional. Werden die Felder leer gelassen, sucht das Plugin selber unterhalb des geöffneten Workspace nach den Config-Dateien.

Die [Settings](https://github.com/divekit/divekit-language-plugin-intellij/tree/master/src/main/java/thkoeln/archilab/DivekitLanguagePlugin/config) wurden nach Beispiel der [Dokumentation](https://plugins.jetbrains.com/docs/intellij/settings.html) von JetBrains implementiert.

### Aktualisierungen des Third Party Plugins

Die Client-Library [LSP4IntelliJ](https://github.com/ballerina-platform/lsp4intellij) wird noch weiterentwickelt und soll in Zukunft auch aktuellere IntelliJ versionen unterstützen. Hier lohnt es sich in regelmäßigen Abständen mal in deren GitHub Repository zu schauen. Sollte ein Update für eine neuere IntelliJ Version verfügbar sein, kann die aktuellere Client-Library mit folgenden Schritten in das Divekit Plugin übernommen werden:

* In der [build.gradle](https://github.com/divekit/divekit-language-plugin-intellij/blob/master/build.gradle) muss unter dependencies die Version des Artefakts "com.github.ballerina-platform:lsp4intellij" auf die neue Version angehoben werden.

* Ebenfalls in der build.gradle muss unter "intellij" die neue Zielversion angegeben werden.

* Der gradle-lifecycle *buildPlugin* muss genutzt werden um ein Archiv mit dem neuen Plugin zu bauen.

* Das Archiv befindet sich anschließend im *build* Ordner des Project-Roots und kann über den JetBrains Marketplace als Update hochgeladen werden.

## Quellen
1. Jetbrains
     1. https://plugins.jetbrains.com/docs/intellij/welcome.html
2. GitHub
     1. https://github.com/ballerina-platform/lsp4intellij