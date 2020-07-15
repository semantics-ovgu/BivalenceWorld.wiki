Code Conventions

__Umbenennung von serialisierten Variablen:__
- [FormerlySerializedAs(“AlterVariablenName”)] 
- aus dem Namespace UnityEngine.Serialization über die Variable schreiben und dann umbenennen 

__Nameskonventionen für Klassen__
- Abstrakte Klassen:
  - Prefix: A 
  - Beispiel: ANameOfClass
- Interfaces:
  - Prefix: I 
  - Beispiel: INameOfInterface
- Enums:  
  - Prefix: E 
  - Beispiel: ENameOfEnum
- Eigene Prefixe: 
  - Namenspräfixe von Systemen sollten in dem zugehörigen Namespace liegen
  - Zusammengehörige Klassen eines Systems dürfen eigene Prefixe haben, die mit “_” abgetrennt werden.
  - Beispiel: KI-System: AI_ANode, AI_ATree, AI_Info, AI_IFoo, …

__Methoden__

- Methodennamen: 
  - In Camel-Case
  - Sollen als Verb-Ausdruck geschrieben werden
  - Prefix: Intern_ MethodenName: 
    - public System-Methoden, die NICHT einfach von jedem verwendet werden sollten

- Reihenfolge der Methoden in Klassen: 
  1. Unity-Funktionen
  2. public-Methoden
  3. protected-Methoden
  4. private-Methoden 

- Methoden-Länge: 
  - Maximal 42 Zeilen
    - Signatur zählt nicht dazu
  - Eine Methode sollte das tun, was ihr Name sagt -> sonst überlegen Teile davon in weitere Methoden auszulagern


__Klammern-Formatierungen:__

- Keine Zeilenumbrüche bei Zusammenhängenden if-else if-else Blöcken -> Block gehört zusammen
- IMMER Klammern setzen, auch bei einzeiligem Quelltext
- Klammern beginnen in der nächsten Zeile

__Kommentare:__

Dokumentation:
Methoden für Schnittstellen sollten dokumentiert sein
Wenn diese Methoden vorwiegend im gleichen Namespace aufgerufen werden, ist die Dokumentation nicht notwendig
Vor allem wenn die Methoden von Klassen außerhalb des Namespaces/System aufgerufen werden, sollten sie dokumentiert sein
Spätestens wenn jemand anderes damit arbeiten, muss die Dokumentation da sein
Beschreibung pflicht


__Variablen in Klassen:__

- Variablen stehen ganz oben in der Klasse
- public Variablen werden Groß geschrieben (als ob sie Getter/Setter wären)
- Private und protected Variablen beginnen mit einem Unterstrich. z.B. _actor
- Serialisierungs-Attribute Reihenfolge (innerhalb der Gruppen: [Content] als letztes)
  - [Required] Variablen kommen nach ganz oben
  - [Optional] Variablen 

__Variablen-Initialisierungen:__

- Damit keine ungewollten Casts passieren, vor allem bei Verwendung von “var”; und einfacher zu sehen, welcher Typ eine Variable hat:
- float-Initialisierung mit .f am Ende
- double-Initialisierungen mit .d am Ende

__? und ?? und ?. Operatoren__

- ?. darf nur einmal in einer Zeile verwendet werden

__Properties:__

- Als Alternative zu Gettern
- Wenn sie Getter von Variablen sind, dann da dazu schreiben, sonst wird die Property zu Methoden geschrieben
- Getter vs. Properties: Nach eigenem Ermessen


