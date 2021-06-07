Welcome to the divekit-language-server wiki!

Hier befindet sich die Dokumentation des Praxisprojekts "**Entwicklung eines IDE Plugin zur Unterstützung bei der Erstellung individualisierter Praktika-und Klausuraufgaben**".

Zu den Hauptanforderungen des zu entwickelnden Plugins gehört eine dynamische Code Completion. "Dynamisch" bedeutet in diesem Kontext, dass die durch das Plugin bereitgestellten Code Completion-Items aus einer vorher erstellten Config-Datei generiert werden und der Server im besten Fall nicht neu gestartet werden muss um Änderungen zu verarbeiten.

Um die gewünschten Features umzusetzen habe ich mich für die Implementierung eines Microsoft Language Servers mit [LSP4J](https://github.com/eclipse/lsp4j) entschieden. LSP4J bietet eine Java Implementierung des [Language Server Protocols](https://microsoft.github.io/language-server-protocol/), welches wiederum auf eine Kommunikation über [JSON-RPC](https://www.jsonrpc.org/) aufsetzt.

Ein Language Server, welcher auf dem Language Server Protocol aufbaut, ist also standardisiert und muss nur einmal entwickelt werden um anschließend mit verschiedenen Entwicklungsumgebungen genutzt werden zu können. In der Server-Client Beziehung stellen die Entwicklungsumgebungen(IDEs) dann den Client dar. Diese Eigenschaft senkt den Entwicklungsaufwand wenn man eine weitere IDE unterstützen möchte. Es muss dann also nur noch die Client Seite in Form eines IDE-Plugin entwickelt werden.
 
Einige IDEs bieten schon von Haus aus einen Support für das Language Server Protocol, so zum Beispiel VS-Code oder Eclipse. IntelliJ hingegen bietet noch keinen Support an, es gibt jedoch einige Third-Party Plugins, die diesen Nachliefern.

Im folgenden soll kurz die grundlegende Funktionsweise eines Language Servers beschrieben werden:

Auf weitere Einzelheiten wird in den unten aufgelisteten Seiten eingegangen.

#### Inhaltsverzeichnis:
1. [Microsoft Language Server Basics](https://github.com/divekit/divekit-language-server/wiki/Microsoft-Language-Server-Basics)
2. [Divekit]()
     1. [Language Server]()
     2. [IntelliJ Plugin]()
     3. [VS-Code Plugin]()