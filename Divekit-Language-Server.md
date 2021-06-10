## Beschreibung

Der Divekit Language Server wurde mithilfe von [LSP4J](https://github.com/eclipse/lsp4j) implementiert. LSP4J ist eine Java Implementierung des Language Server Protocols. Die LSP4J Library ist im Maven Projekt über die pom.xml als Dependency definiert. Für den Anfang wird in der [LSP4J Dokumentation](https://github.com/eclipse/lsp4j/tree/master/documentation) empfohlen, die Interfaces `org.eclipse.lsp4j.services.LanguageServer`und `LanguageClientAware` zu implementieren. Dies habe ich in der Klasse [DivekitLanguageServer](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/server/DivekitLanguageServer.java) umgesetzt.

Die Klasse enthält die Implementierung der JSON-RPC Schnittstellen zum starten und beenden des Servers sowie einen Remote Proxy für den Language Client.
Interessant sind hier aber vor allem die `initialize` Methode und der `TextDocumentService`. Diese erkläre ich weiter anhand des folgenden, chronologischen Beispiel.

Die Klasse [StdioLauncher](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/launcher/StdioLauncher.java) enthält die `main` Methode, welche mit zwei Argumenten aufgerufen werden sollte. Das erste Argument ist der absolute Pfad zu der Datei `variationsConfig.json`, das zweite der absolute Pfad zur `variableExtensionsConfig.json`, welche im [automated-repo-setup](https://github.com/divekit/divekit-automated-repo-setup) Projekt zur Definierung der Platzhaltervariablen genutzt werden. Das Plugin, welches den Server startet, bestimmt diese Pfade. Anschließend wird in der `startServer` Methode eine Instanz der `DivekitLanguageServer` Klasse erzeugt, welcher die beiden Pfade über den Konstruktor übergeben werden.

[[images/startServer.png]]

In den darauf folgenden Zeilen wird dann noch die Verbindung aufgesetzt.

Der Client(die IDE) wird nun als nächstes die `initialize` Methode aufrufen und ein Objekt vom Typ `InitializeParams` übergeben, durch das er unter anderem dem Server mitteilt welche Funktionen er unterstützt. Die Methode gibt ein `InitializeResult` als `CompletableFuture` zurück. Ein [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) wird in Java für asynchrone Kommunikation genutzt. 

[[images/initialize.png]]

Über das `InitializeResult` Objekt können wir dem Client unter anderem eine `ServerInfo` oder die `ServerCapabilites`, also welche Funktionen unser Language Server unterstützt, mitteilen. In unserem Fall setzen wir ein `CompletionOptions`Objekt als `completionProvider` und wir setzen den `hoverProvider` auf `true`. Damit teilen wir dem Client mit, dass unser Server Code Completion und das Anzeigen von zusätzlichen Informationen beim Hovern mit der Maus und gleichzeitigem Gedrückthalten der STRG-Taste über Completion Items unterstützt.

Die Methoden für die Code Completion und das Hovern sind im [DivekitTextDocumentService](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/server/DivekitTextDocumentService.java) zu finden. Die Klasse implementiert das `TextDocumentService` Interface und überschreibt die jeweiligen Methoden.

Die Code Completion hat für das Divekit Tool eine besondere Anforderung, und zwar sollen die Completion Items aus den Config-Dateien `variationsConfig.json` und `variableExtensionsConfig.json` generiert werden. Zusätzlich sollen sich die Completion Items auch automatisch aktualisieren, wenn die Dateien bearbeitet wurden, und das ohne dass der Language Server neu gestartet werden muss.

Dies habe ich erreicht, indem ich der Klasse [DivekitTextDocumentService](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/server/DivekitTextDocumentService.java) die jeweiligen Pfade zu den Config-Dateien über den Konstruktor übergebe und zunächst in privaten Klassenvariablen abspeichere.

[[images/TextDocumentServiceConstructor.png]]

Anschließend wird im Konstruktor ein [Timer](https://docs.oracle.com/javase/7/docs/api/java/util/Timer.html) gestartet, welcher alle 10 Sekunden den ReloadCompletionItemsTask ausführt. Dieser führt lediglich die Methode loadCompletionItems() aus.

[[images/TimerTask.png]]

In der Methode loadCompletionItems() werden die Platzhaltervariablen mit Hilfe der Klassen [ObjectVariableGenerator](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/server/gen/ObjectVariableGenerator.java) und [ObjectVariableExtensionsGenerator](https://github.com/divekit/divekit-language-server/blob/master/src/main/java/server/gen/ObjectVariableExtensionsGenerator.java) generiert. Der Klasse werden die Pfade zu den Config-Dateien übergeben und beim Aufruf von readVariables() werden anschließend die `variationsConfig.json` und `variableExtensionsConfig.json` geparst und eine Liste von Platzhaltervariablen zurückgegeben. Diese Liste wird daraufhin durchlaufen und aus den Variablen werden, nachdem diese noch den Pre- und Postfix "$" erhalten haben, die benötigten Completion Items erstellt, welche dann zu `providedItems` hinzugefügt werden. 

[[images/loadCompletionItems.png]]

Wird nun anschließend der JsonRequest-Endpoint `textDocument/completion` von einem Client angesprochen, gibt der Language Server die passenden Completion Items in einem CompletableFuture zurück.

[[images/completion.png]]

Zusätzlich zur Completion unterstützt der Divekit Language Server auch den `hover` Endpoint, von daher muss die entsprechende Methode auch implementiert werden:

[[images/hover.png]]

## Quellen
1. Blog
     1. https://medium.com/ballerina-techblog/implementing-a-language-server-how-hard-can-it-be-part-1-introduction-c915d2437076
2. GitHub
     1. https://github.com/eclipse/lsp4j/blob/master/documentation/README.md
3. Oracle
     1. https://docs.oracle.com