## Beschreibung 

Der Microsoft Language Server bietet eine Lösung für die editorübergreifende Implementierung von Features wie zum Beispiel der automatischen Vervollständigung von Code, Hover Definitionen, GoTo Definitionen oder Code Diagnostics. Indem die Funktionalität aus der Entwicklungsumgebung in den Server verlagert wird, kann man seinen Server in vielen verschiedenen Entwicklungsumgebungen nutzen und spart sich die Arbeit, diesen immer neu entwickeln zu müssen. Als Server wird hier ein separater Prozess bezeichnet, welcher von der Entwicklungsumgebung gestartet wird und in der Regel auf der selben Maschine läuft. Die IDE Kommuniziert über JSON-RPC, einem Protokoll welches zur Interprozesskommunikation genutzt werden kann, mit dem Server Prozess. In der jeweiligen Entwicklungsumgebung muss dann nur noch das Language Server Protocol, zum Beispiel in Form eines Plugin, implementiert werden. 

Folgend eine Beispielgrafik zur Kommunikation zwischen IDE und Language Server:

[[images/language-server-sequence.png]]
###### Abbildung 1 - Beispiel Kommunikationssequenz zwischen IDE und Language Server (Quelle: https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/)

Wie man auf der Abbildung erkennt, gibt es Json-Notifications und Json-Requests. Notifications erwarten keine Antwort, Requests dahingegen schon. Die IDE informiert den Language Server über Events, wie im Beispiel erkennbar die textDocument/didOpen Notification. Als Parameter wird das Dokument übergeben und bei Bedarf kann Serverseitig beliebiger Code angestoßen werden. Requests werden in der Regel durch Nutzeraktionen ausgelöst. Im Beispiel ist erkennbar, dass der Nutzer die Position einer Definition abfragt. Die IDE wartet anschließend auf die Response vom Server und verarbeitet diese. Ein weiteres Beispiel für ein Request wäre die Code Completion, welche auch für den Divekit Language Server implementiert wurde.

Welche der möglichen Features vom Server unterstützt werden, gibt dieser beim initalisieren über die so genannten "Capabilities" an. Es gibt Client- und Servercapabilities. Der Client teilt dem Server seine Capabilities beim starten mit, der Server antwortet nach dem initialisieren mit seinen. Die Capabilities werden als Json Objekt übermittelt und enthalten alle nötigen Informationen zu den unterstützten und nicht unterstützten JSON-RPC Schnittstellen.

Folgendes Bild stellt noch mal den reduzierten Entwicklungsaufwand bei der Nutzung des Language Server Protocols optisch dar:

[[images/lsp-languages-editors.png]]
###### Abbildung 2 - Darstellung reduzierter Entwicklungsaufwand bei Nutzung des Language Server Protocols (Quelle: https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)

## Quellen

1. Microsoft
    1. https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/ letzte Nutzung: 07.06.2021
2. Visual Studio Code
    1. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide letzte Nutzung: 07.06.2021