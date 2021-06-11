Welcome to the divekit-language-server wiki!

Hier befindet sich die Dokumentation des Praxisprojekts "**Entwicklung eines IDE Plugin zur Unterstützung bei der Erstellung individualisierter Praktika-und Klausuraufgaben**".

Ziel des Projekts war die Erstellung eines Plugins für eine Entwicklungsumgebung wie IntelliJ oder VSCode, welche die Entwicklung individualisierter Praktika-und Klausuraufgaben mit dem Tooling [automated-repo-setup](https://github.com/divekit/divekit-automated-repo-setup) unterstützt und beschleunigt. Dies sollte umgesetzt werden indem eine Code Completion die Nutzung des Platzhaltervariablen-Systems unterstützt. Die in den Config-Dateien definierten Variablen mussten bisher immer genau abgeschrieben oder "Copy-Pasted" werden, was andauerndes wechseln zwischen den Config-Dateien und der zu erstellenden Aufgabenstellung nötig machte und so den Work-Flow beeinträchtigte sowie Fehleranfällig war.
Die Config-Files, genauer die `variationsConfig.json` und die `variableExtensionsConfig.json`, werden im Projekt [automated-repo-setup](https://github.com/divekit/divekit-automated-repo-setup) genauer beschrieben.

Zudem sollte die Code Completion, beziehungsweise die Sprache aus der sich die Code Completion ergibt, "dynamisch" sein. "Dynamisch" bedeutet in diesem Kontext, dass die durch das Plugin bereitgestellten Code Completion-Items aus den definierten Config-Dateien generiert werden und bei Änderungen an diesen Config-Dateien auch möglichst sofort und ohne Neustart oder zusätzlichen Aufwand aktualisiert werden.

Ein Beispiel ohne Code Completion: 
[[gifs/without_code_completion.gif]]

Ein Beispiel mit Code Completion:
[[gifs/edit_with_code_completion.gif]]

Ein Beispiel für die dynamische Generierung und Bereitstellung der Completion-Items:
[[gifs/dynamic_generation.gif]]

Um die gewünschten Features umzusetzen habe ich mich nach einer Recherche für die Implementierung eines Microsoft Language Servers mit [LSP4J](https://github.com/eclipse/lsp4j) entschieden. LSP4J bietet eine Java Implementierung des [Language Server Protocols](https://microsoft.github.io/language-server-protocol/), welches wiederum auf eine Kommunikation über [JSON-RPC](https://www.jsonrpc.org/) aufsetzt. Die Bereitstellung der Language Features wie zum Beispiel der Code Completion kann also aus der IDE heraus in einen separaten Prozess ausgelagert werden und durch LSP4J können dazu noch alle Features von Java genutzt werden.

Andere Ansätze, wie zum Beispiel der [Custom Language Support](https://plugins.jetbrains.com/docs/intellij/custom-language-support.html) von JetBrains für die IntelliJ IDE, kamen für die Umsetzung nicht in Frage, da sie meiner Meinung nach einen höheren Entwicklungsaufwand fordern und es nicht oder nicht so einfach möglich machen die bereitgestellten Completion Items während der Laufzeit zu aktualisieren.

Ein Language Server, welcher auf dem Language Server Protocol aufbaut, ist standardisiert und muss nur einmal entwickelt werden um anschließend mit verschiedenen Entwicklungsumgebungen genutzt werden zu können. In der Server-Client Beziehung stellen die Entwicklungsumgebungen(IDEs) dann den Client dar. Diese Eigenschaft senkt den Entwicklungsaufwand wenn man eine weitere IDE unterstützen möchte. Es muss dann also nur noch die Client Seite in Form eines IDE-Plugin entwickelt werden.
 
Einige IDEs bieten schon von Haus aus einen Support für das Language Server Protocol, so zum Beispiel VS-Code oder Eclipse. IntelliJ hingegen bietet noch keinen Support an, es gibt jedoch einige Third-Party Plugins, die diesen Nachliefern.

Die grundlegende Funktionsweise eines Language Servers wird auf folgender Seite kurz beschrieben: [Microsoft Language Server Basics](https://github.com/divekit/divekit-language-server/wiki/Microsoft-Language-Server-Basics).

Auf weitere Einzelheiten wird in den unten aufgelisteten Seiten eingegangen.

#### Inhaltsverzeichnis:
1. [Home]()
2. [Microsoft Language Server Basics](https://github.com/divekit/divekit-language-server/wiki/Microsoft-Language-Server-Basics)
3. [Divekit](https://github.com/divekit/divekit-language-server/wiki/Divekit)
     1. [Language Server](https://github.com/divekit/divekit-language-server/wiki/Divekit-Language-Server)
     2. [IntelliJ Plugin](https://github.com/divekit/divekit-language-server/wiki/Divekit-IntelliJ-Plugin)
     3. [VS-Code Plugin]()