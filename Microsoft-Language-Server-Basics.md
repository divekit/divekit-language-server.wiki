# Microsoft Language Server Basics

## Beschreibung 

Der Microsoft Language Server bietet eine Lösung für die editorübergreifende Implementierung von Features wie zum Beispiel der automatischen Vervollständigung von Code, Hover Definitionen, GoTo Definitionen oder Code Diagnostics. Indem die Funktionalität aus der Entwicklungsumgebung in den Server verlagert wird, kann man seinen Server in vielen verschiedenen Entwicklungsumgebungen nutzen und spart sich die Arbeit, diesen immer neu entwickeln zu müssen. Als Server wird hier ein separater Prozess bezeichnet, welcher von der Entwicklungsumgebung gestartet wird und in der Regel auf der selben Maschine läuft. Die IDE Kommuniziert über JSON-RPC, einem Protokoll welches zur Interprozesskommunikation genutzt werden kann, mit dem Server Prozess. In der jeweiligen Entwicklungsumgebung muss dann nur noch das Language Server Protocol, zum Beispiel in Form eines Plugin, implementiert werden. 

Welches der oben genannten Features vom Server unterstützt wird, gibt dieser beim initalisieren über die so genannten "Capabilities" an. Diese werden auf der Divekit Language Server Page ausführlicher beschrieben.

Viele Entwicklungsumgebungen unterstützen das Language Server Protocol "out of the box", zum Beispiel VS-Code oder Eclipse. Bei IntelliJ IDEA ist das nicht so, hier muss das eigene Plugin auf einem third-party Plugin aufbauen, welches die Funktionalität nachrüstet. 

## Quellen

1. Microsoft
    1. https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/
