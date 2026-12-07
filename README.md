# TodoApp

Eine einfache Aufgabenverwaltung, entwickelt im Rahmen der Übung Software Engineering.



**## Szenario 1**



1. *Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?*

Das Working Directory enthält die aktuellen, bearbeitbaren Dateien. Die Staging Area (Index) sammelt die Änderungen, die in den nächsten Commit aufgenommen werden sollen. Das Repository (.git) speichert die committeten Versionen dauerhaft.



2\. *Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?*

Damit gezielt ausgewählt wird, welche Änderungen in einen Commit kommen. So lassen sich zusammengehörige Änderungen in logischen, kleinen Commits gruppieren, statt automatisch alles zu committen.



3\. *Welche Informationen werden in einem Commit gespeichert?*

Ein Snapshot des Projektstands, Autor und Committer (Name, E-Mail), Zeitstempel, die Commit-Nachricht, die Referenz auf den/die Eltern-Commit(s) und eine eindeutige SHA-Prüfsumme.





**## Szenario 2**


1. *Was zeigt git diff an?*

`git diff` zeigt die Unterschiede zwischen dem Working Directory und der Staging Area, also alle Änderungen, die noch nicht mit `git add` vorgemerkt wurden.



*2. Worin unterscheiden sich git diff und git diff --staged?*

`git diff` zeigt noch nicht gestagte Änderungen. `git diff --staged` zeigt die Unterschiede zwischen der Staging Area und dem letzten Commit, also genau das, was beim nächsten Commit gespeichert wird.



3\. *Warum sind aussagekräftige Commit-Nachrichten wichtig?*
Sie machen die Versionsgeschichte nachvollziehbar, erleichtern Fehlersuche und Code-Reviews und helfen dabei, bestimmte Änderungen später schnell wiederzufinden, besonders in Teams.




**## Szenario 3**



1. *Was ist der Unterschied zwischen git restore und git restore --staged?*

`git restore <datei>` verwirft die Änderungen im Working Directory und setzt die Datei auf den Stand der Staging Area bzw. des letzten Commits zurück. `git restore --staged <datei>` nimmt die Datei nur aus der Staging Area heraus. Die Änderungen im Working Directory bleiben erhalten.



2\. *Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?*

Alle noch nicht committeten und nicht gestagten Änderungen der Datei gehen unwiderruflich verloren, da Git sie nirgends gespeichert hat.





**## Szenario 4**



1. *Warum verwendet man Branches?*

Branches ermöglichen paralleles, voneinander unabhängiges Arbeiten an verschiedenen Features oder Fehlerbehebungen, ohne den stabilen Stand des Projekts zu beeinflussen.



2\. *Was passiert mit den Dateien beim Wechsel zwischen Branches?*

Git ersetzt den Inhalt des Working Directory durch den Stand des Ziel-Branches. Dateien werden dabei je nach Branch geändert, hinzugefügt oder entfernt. Die Historie bleibt unverändert, nur der HEAD-Zeiger wechselt.



3\. *Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?*

Der Branch main bleibt stabil und lauffähig. Features können isoliert entwickelt, getestet und reviewt werden. Unfertige Arbeit stört andere nicht, und ein missglücktes Feature kann einfach verworfen werden.

