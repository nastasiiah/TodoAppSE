# TodoApp - Main version 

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



**## Szenario 5**



1. **Was passiert bei einem Merge?**

Git führt die Änderungen zweier Branches zusammen. Dabei wird entweder nur der Branch-Zeiger vorgerückt (Fast-Forward) oder ein neuer Merge-Commit mit zwei Eltern-Commits erzeugt. Bei widersprüchlichen Änderungen an derselben Stelle entsteht ein Merge-Konflikt.



2\. **Was versteht man unter einem Fast-Forward-Merge?**

Hat der Ziel-Branch (main) seit der Abzweigung keine neuen Commits erhalten, setzt Git den Zeiger von main einfach auf den letzten Commit des Feature-Branches. Es entsteht kein Merge-Commit, und die Historie bleibt linear. In diesem Repository war kein Fast-Forward möglich, da main durch einen weiteren Commit vorangeschritten war. Deshalb wurde ein Merge-Commit erzeugt.



3\. **Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**

Ein Branch ist nur ein Zeiger auf einen Commit. Nach dem Merge sind alle seine Commits über main erreichbar, es geht also keine Historie verloren. Nur der nicht mehr benötigte Zeiger wird entfernt.

### Szenario 6: Einen Merge-Konflikt lösen

1\. **Wann entsteht ein Merge-Konflikt?** 
Wenn zwei Branches dieselbe Stelle derselben Datei unterschiedlich geändert haben und Git nicht automatisch entscheiden kann, welche Version gelten soll.

2\.  **Wie kennzeichnet Git widersprüchliche Änderungen?** 
Git fügt Konfliktmarker direkt in die Datei ein: `<<<<<<< HEAD` (aktueller Branch), `=======` (Trennlinie) und `>>>>>>> branch-name` (einzubindender Branch).

3\. **Wie kann ein Merge-Konflikt aufgelöst werden?** 
Man bearbeitet die Datei manuell, wählt oder kombiniert die gewünschte Version, entfernt alle Konfliktmarker und schließt den Merge mit `git commit` ab.
 
 ### Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren
 
1\. **Wie funktioniert `git revert`?** `git revert` erstellt einen neuen Commit, der genau die gegenteiligen Änderungen eines früheren Commits anwendet und diesen dadurch sicher rückgängig macht.

2\. **Warum wird beim Revert ein neuer Commit erzeugt?** Damit die bestehende Versionsgeschichte vollständig und unverändert bleibt. Das ist besonders wichtig, wenn Commits bereits im Team geteilt wurden.

3\. **Was ist der Unterschied zwischen `git revert` und `git reset`?** `git revert` macht Änderungen über einen neuen Gegen-Commit rückgängig und behält die Historie bei. `git reset` setzt den Branch-Zeiger zurück und entfernt Commits (und mit `--hard` auch Dateiänderungen) aus der Historie.

### Szenario 8: Änderungen vorübergehend sichern (Stashing)

1\. **Wozu dient `git stash`?** `git stash` legt aktuelle, noch nicht committete Änderungen temporär auf einem Zwischenspeicher-Stapel ab und setzt das Arbeitsverzeichnis auf den letzten Commit zurück.

2\. **Wann ist Stashing sinnvoll?** Wenn man mitten in einer unfertigen Aufgabe kurz auf einen anderen Branch wechseln muss, aber noch keinen unvollständigen Commit erstellen möchte.

3\. **Was ist der Unterschied zwischen `git stash apply` und `git stash pop`?** Beide stellen die gespeicherten Änderungen wieder her. `git stash apply` behält den Eintrag danach in der Stash-Liste, während `git stash pop` ihn direkt aus der Liste entfernt.

### Szenario 9: Mit einem Remote-Repository arbeiten

1\. **Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?** Ein lokales Repository liegt auf dem eigenen Computer und erlaubt Offline-Arbeit. Ein Remote-Repository liegt auf einem Server (z. B. GitHub) und dient als zentraler Austausch- und Sicherungspunkt.

2\. **Worin unterscheiden sich `git fetch` und `git pull`?** `git fetch` lädt nur die neuesten Änderungen vom Server herunter, ohne lokale Dateien zu verändern. `git pull` führt zuerst `git fetch` aus und integriert die Änderungen direkt per Merge in den aktuellen Branch.

3\. **Was passiert bei `git push`?** Lokale Commits werden auf das Remote-Repository hochgeladen, sodass der Server und andere Teammitglieder den aktuellen Stand erhalten.

### Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

1\. Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Jeder Entwickler arbeitet lokal in einem eigenen Branch an seiner Funktion und überträgt ihn mit `git push` auf das gemeinsame Remote-Repository. Mit `git fetch` bzw. `git pull` holt man die Änderungen der anderen. Anschließend werden die Branches in main zusammengeführt.

2\. Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist eine Anfrage, einen Branch in einen anderen (meist main) zu übernehmen. Er ermöglicht Code-Review, Diskussion und Freigabe vor dem Merge und dokumentiert, welche Änderungen aus welchem Grund übernommen wurden.

3\. Warum sollte der Hauptbranch möglichst stabil bleiben?**
main ist die Grundlage für Releases und der Ausgangspunkt aller neuen Branches. Ein fehlerhafter main beeinträchtigt die Arbeit aller Entwickler. Deshalb gelangen Änderungen erst nach Review und Tests über Pull Requests in main.