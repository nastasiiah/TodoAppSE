# TodoApp

Eine einfache Aufgabenverwaltung, entwickelt im Rahmen der Übung Software Engineering.



\## Szenario 1



1. *Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?*

Das Working Directory enthält die aktuellen, bearbeitbaren Dateien. Die Staging Area (Index) sammelt die Änderungen, die in den nächsten Commit aufgenommen werden sollen. Das Repository (.git) speichert die committeten Versionen dauerhaft.



2\. *Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?*

Damit gezielt ausgewählt wird, welche Änderungen in einen Commit kommen. So lassen sich zusammengehörige Änderungen in logischen, kleinen Commits gruppieren, statt automatisch alles zu committen.



3\. *Welche Informationen werden in einem Commit gespeichert?*

Ein Snapshot des Projektstands, Autor und Committer (Name, E-Mail), Zeitstempel, die Commit-Nachricht, die Referenz auf den/die Eltern-Commit(s) und eine eindeutige SHA-Prüfsumme.





\## Szenario 2

1. *Was zeigt git diff an?*

`git diff` zeigt die Unterschiede zwischen dem Working Directory und der Staging Area, also alle Änderungen, die noch nicht mit `git add` vorgemerkt wurden.



*2. Worin unterscheiden sich git diff und git diff --staged?*

`git diff` zeigt noch nicht gestagte Änderungen. `git diff --staged` zeigt die Unterschiede zwischen der Staging Area und dem letzten Commit, also genau das, was beim nächsten Commit gespeichert wird.



3\. *Warum sind aussagekräftige Commit-Nachrichten wichtig?*
Sie machen die Versionsgeschichte nachvollziehbar, erleichtern Fehlersuche und Code-Reviews und helfen dabei, bestimmte Änderungen später schnell wiederzufinden, besonders in Teams.



