> 📌 **Status:** `🟢 Freigegeben`  _Themen "Meetings & Kommunikation" & "Git & GitHub"_  
> 👤 **Autorin:** @annika-schwarz  
> 🔍 **Review:** @all    
> 📅 **Zuletzt geprüft:** 16.11.2026  

***  

Im Folgenden halten wir fest, wie wir zusammenarbeiten möchten und auf welche Konventionen wir uns geeinigt haben. Diese Wiki-Seite dient dabei als Single _Source of Truth_, kann aber bei Anpassungsbedarf und nach gemeinsamen Beschlüssen laufend angepasst und erweitert werden.  

_Hinweis: [text] = Platzhalter_  

***  

# Meetings & Kommunikation 

| Wann? | Was? |
| :-- | :-- |
| donnerstags | Projekttag in Präsenz |  
| montags | 17:30 Uhr: Weekly online |
| dienstags | vor Review Code Freeze / alle PRs abgearbeitet |
| mittwochs | vor Review Austausch aktueller Stand / Vorbereitung Review |  

### Protokoll, Focus Keeper und Time Keeper   
Immer donnerstags werden jeweils für eine Woche per Glücksrad die Rollen festgelegt.

### Protokolle  
Meetings in größerer Gruppe werden protokolliert und in der HTW Cloud im Ordner 'Protokolle' abgelegt: https://cloud.htw-berlin.de/f/170481207  
Dateibenennung nach dem Schema: yyyy-mm-dd_Protokoll_[Projekttag oder Weekly]  

### Team informiert halten via WhatsApp-Gruppe  
Nach Erstellung eines Pull Requests kurze Nachricht mit der #Nr des Issues dem Titel (ggf. mit kurzer Beschreibung, wenn nicht allein am Titel verständlich) und Kennzeichnung FE oder BE (Front-/Backend)  

Nach einem Merge kurze Nachricht "Bitte BE/FE pullen"  

***  

# Git & GitHub  

### Einstellung als globaler User

Damit du überall unter demselben Namen und derselben Mail(HTW-Mail) agierst und commitest, öffne dein normales Terminal auf deinem Rechner. Gib nacheinander folgende Befehle ein:  

`git config --global user.name "Dein Name"`  
`git config --global user.email "vorname.nachname@student.htw-berlin.de"`  

Um zu überprüfen, ob es geklappt hat, gib folgenden Befehl ein:  
`git config --global --list`  

***

### Branch für eine Task aus dem Kanban-Board heraus erstellen

[Thema im Skript von Hrn. Freiheit](https://freiheit.f4.htw-berlin.de/swe2/bestpracticesgit/#branch-aus-einem-issue-erzeugen)

**Ausführliche Anleitung von Natalia**  
[Anleitung_FeatureBranches_erstellen_v2.pdf](https://github.com/user-attachments/files/34874941/Anleitung_FeatureBranches_erstellen_v2.pdf)

**Kurzanleitung**  
In der Task rechts unter "Development" "create Branch" klicken. Bei der Erstellung auf die Zuordnung zum richtigen Repository achten! **(Wichtig, da später der Branch auf das hier ausgewählte Repository gepusht wird!)** Der Branch ist nun im Remote Repository angelegt. Im lokalen Repository mit `git pull´ im lokalen main-Branch den aktuellen stand mitsamt aller Branches holen. Danach mit `git switch #[issue n°]-[feature-branch-name]` in den Branch wechseln. 

**Branches für User Story-bezogene Fixes & Refactorings**  
Wenn kleine Fehler oder die Notwendigkeit des Umbennens oder des Umstrukturierens während der Arbeit an einer aktuellen oder kürzlich abgeschlossenen User Story aufgefallen sind, wird eine Task (Sub-Issue) mit aussagekräftigem Titel erstellt und mit dieser US verknüpft und dort heraus ein Branch erstellt. 

**Branches für kleine, allgemeine Fixes & Refactorings**
Handelt es sich um eine rein technische Kleinigkeit, die zu keiner spezifischen Feature-User-Story gehört (z. B. „Umbenennen einer globalen Helper-Klasse“, „Maven-Dependency auf Security-Lücke prüfen“ oder „Tippfehler in der README korrigieren“), wird auch eine Task im aktuellen Sprint erstellt, aber nicht mit einer US verknüpft. Dafür wird sie mit einem passendem Label versehen ('bug fix').

**Warum machen wir das?**  
Das Erstellen von Branches aus einer Task heraus gewährleistet Vollständigkeit im Kanban-Board (jede Code-Änderung ist im Board sichtbar), macht die Commit-Historie nachvollziehbar (Verknüpfung zwischen dem Commit/PR und dem Problem, das gelöst wurde) und bietet den Vorteil der Automatisierung (GitHub verknüpft den Branch, den PR und das Issue automatisch, sodass das Ticket beim Mergen des PRs direkt auf Done springt).  

***

### Änderungen adden & commiten  

In einem Feature-Branch können – je nach Umfang der zugehörigen Task – ein oder mehrere Commits durchgeführt werden.

Änderungen am lokalen Projekt werden mit `git add` für den nächsten Commit vorgemerkt (aus 'untracked bzw. modified Files' werden 'staged Files'). Dabei wählt `git add [Dateiname(n]` gezielt einzelne Dateien aus, während 'git add .' sämtliche Änderungen im aktuellen Verzeichnis inklusive aller Unterordner übernimmt. Die gezielte Auswahl ist zu bevorzugen, damit keine unfertigen Änderungen oder unzusammenhängenden Dateien versehentlich mit-committet werden.

Ein Commit bildet immer eine in sich geschlossene, logische Einheit – unabhängig von der Anzahl der geänderten Dateien – und wird durch eine prägnante Commit-Nachricht (Titel und ggf. etwas längere Beschreibung) beschrieben.  

***

### Aufbau der Commit-Nachricht  

Jede Commit-Nachricht besteht aus einem Kürzel der Conventional Commits, einem kurzen, prägnanten Titel im Imperativ (Befehlsform, z.B. „hinzufügen“ statt „hinzugefügt“) und ggf. eine ausführlichere Beschreibung der Änderung.  

**Kürzel der Conventional Commits:**  

**Code-Änderungen & Entwicklung:**  
* **feat:** Neue Funktion für den Nutzer  
* **fix:** Fehlerbehebung (Bugfix)  
* **refactor:** Code-Änderung ohne Funktionsänderung (aufräumen, umbenennen, Struktur verbessern)  
* **perf:** Leistungs- oder Geschwindigkeitsverbesserung  

**Dokumentation & Qualitätssicherung:**  
* **docs:** Reine Dokumentationsänderungen (README, Kommentare, Wikis)  
* **test:** Tests hinzufügen oder korrigieren (Unit-/Integration-Tests)  
* **style:** Formatierung, Leerzeichen, Semikolons (keine Logikänderung)  

**Infrastruktur & Prozesse:**
* **build:** Änderungen am Build-System oder an Dependencies (z. B. Maven pom.xml, npm)   
* **ci:** CI/CD-Konfigurationen (GitHub Actions) 
* **chore:** Sonstige Routine- und Wartungsaufgaben (z. B. .gitignore, IDE-Einstellungen)  

**Release-Management:**  
* **release:** Neues Release / Versionsnummer erhöhen  
* **revert:** Vorherigen Commit rückgängig machen  

***

### Durchführung des Commits (Terminal vs. Editor)

Je nachdem, wie der git commit-Befehl aufgerufen wird, wird die Nachricht entweder direkt mit dem Befehl übergeben oder es öffnet sich ein Texteditor (standardmäßig oft Vim):

**Direkt im Terminal ohne Editor (Empfohlen für kurze Nachrichten)**  

Nutzung des Flag -m (message), um den Titel direkt anzugeben:  
`git commit -m "feat: Benutzer-Registrierung validieren"`  

Für Titel + Beschreibung lässt sich -m auch zweimal hintereinander nutzen:  
`git commit -m "Titel" -m "Ausführliche Beschreibung"`

**Über den Standard-Editor (z. B. Vim)**  
Gibt man nur git commit (ohne -m) ein, öffnet Git automatisch den konfigurierten Standard-Editor, um dort Titel und Beschreibung einzutragen.  

Woran erkenne ich, dass ich in Vim gelandet bin?  
Das Terminalfenster leert sich, unten links steht kein normaler Prompt mehr, sondern der Dateiname (COMMIT_EDITMSG), und am linken Rand der leeren Zeilen stehen blaue Tilden (~). Zudem sind auskommentierte Zeilen (# Please enter the commit message...) zu sehen.

**So bedienst du Vim für den Commit:**

1. Drücke i (für Insert), um in den Schreibmodus zu wechseln (unten links erscheint -- INSERT --).  

2. Schreibe ganz oben in der ersten Zeile deine Commit-Nachricht (optional nach einer Leerzeile eine Beschreibung).  

3. Drücke Esc, um den Schreibmodus wieder zu verlassen.  

4. Tippe :wq (write & quit) und bestätige mit Enter, um zu speichern und den Commit abzuschließen. (Falls du abbrechen möchtest: :q! und Enter).  

***

### Feature-Branch aufs Remote Repository pushen & Konflikte lokal lösen

[Thema im Skript von Hrn. Freiheit](https://freiheit.f4.htw-berlin.de/swe2/bestpracticesgit/#vorbereitung-der-integeration-eines-branches)

Bevor ein Feature-Branch auf GitHub gepusht und als Pull Request (PR) eingereicht wird, muss sichergestellt sein, dass er auf dem neuesten Stand des Hauptbranches (z.B. main oder develop) ist. Durch einen Rebase holt man sich die aktuellen Änderungen des Remote Repositorys auf GitHub in den eigenen Feature-Branch und löst eventuelle Konflikte direkt lokal.

Warum Rebase statt Merge?  
Ein Rebase „schreibt die Historie neu“, indem er deine Commits oben auf den aktuellen Stand des Hauptbranches setzt. Das erzeugt einen sauberen, linearen Git-Graphen ohne unnötige Merge-Commits und erleichtert das Code-Review.

**Schritt-für-Schritt-Anleitung (Terminal)**  

1. Aktuellen Stand vom Remote-Server laden (ohne zu mergen)  
`git fetch origin`

2. Auf den Feature-Branch wechseln (falls noch nicht geschehen)  
`git checkout [dein-feature-branch]`  

3. Rebase starten (z. B. auf den main-Branch)  
`git rebase origin/main`  

4. Konflikte lösen (falls Git welche meldet)  
Git stoppt den Rebase bei Dateien mit Konflikten. Öffne diese in IntelliJ und löse die Konflikte im Editor.

5. Markiere die gelösten Dateien als erledigt  
`git add [geänderte-datei]`  

6. Setze den Rebase fort  
`git rebase --continue`  
(Falls du den Rebase abbrechen und zum Startpunkt zurückkehren möchtest: `git rebase --abort`)

7. Projekt testen, wenn Rebase durchgelaufen ist  
Prüfe, ob sich das Projekt starten lässt und fehlerfrei läuft sowie ob vorhandene Tests erfolgreich durchlaufen

8. Auf das Remote Repository pushen  
Da ein Rebase die Commit-Historie lokal verändert hat, verlangt Git beim ersten Push nach dem Rebase ein sicheres Überschreiben (--force-with-lease ist sicherer als --force, da es überschreibt, ohne ungespeicherte Remote-Änderungen von anderen zu zerstören)  
`git push origin dein-feature-branch --force-with-lease`

Nach dem erfolgreichen Push steht dein Feature-Branch auf GitHub bereit für einen Pull Request auf den Hauptbranches des Remote Repositorys.

Was tun, wenn der Push abgelehnt wird?  
Sollte der Befehl `git push --force-with-lease` abgelehnt werden, liegt das meist daran, dass sich der Branch auf dem Remote-Server in der Zwischenzeit verändert hat (z.B. weil jemand anderes an demselben Feature-Branch gearbeitet oder du von einem anderen Gerät aus gepusht hast). Fange wieder bei Schritt 1 an und versuche erneut zu pushen.    

***

### Pull Request Reviewen & Mergen (mit und ohne Konflikte)

Sobald der Feature-Branch gepusht ist, wird auf GitHub ein Pull Request (PR) gegen den Hauptbranch (main bzw. develop) erstellt. Bevor neuer Code in den Hauptbranch integriert wird, findet ein Code Review durch ein anderes Teammitglied statt (Vier-Augen-Prinzip).  

**Pull Request erstellen & zuweisen**  
* Öffne das Repository auf GitHub und klicke bei deinem neu gepushten Branch auf 'Compare & pull request'.

* **Titel & Beschreibung:** Vergib einen aussagekräftigen Titel (Conventional-Commits-Stil) und beschreibe kurz, was umgesetzt wurde.  

* **Tipp:** Verknüpfe zugehörige Tasks/Sub-Issues (z.B. 'Closes #2' oder 'Related to #3'), damit sie beim Merge automatisch auf 'Done' gesetzt oder mit einer zusammenhängenden Task verknüpft werden.

* **Rollen festlegen (rechts in der Seitenleiste):**  
  * **Reviewers:** Mindestens ein Teammitglied auswählen, das den Code prüft  
  * (Assignees: Die Maintainerin eintragen, ddie nach erfolgreichem Review den finalen Merge durchführt)  

**Code Review durch anderes Teammitglied (Reviewerin)**  

* Pull Request auf GitHub öffnen und in den Tab 'Files changed' wechseln  

* Prüfen der Änderungen auf Lesbarkeit, Einhaltung der Team-Konventionen, Logikfehler und ob die zugehörigen Tests vorhanden sind bzw. durchlaufen    

* Falls etwas auffällt, mit der Maus über die entsprechende Codezeile fahren und auf das blaue '+' klicken, um einen gezielten Kommentar zu hinterlassen.     

* Oben rechts auf 'Review changes' und wähle eine der drei Optionen:  
  * **Comment:** Nur allgemeines Feedback hinterlassen (ohne formale Freigabe) 
  * **Approve:** Der Code ist sauber und bereit für den Merge
  * **Request changes:** Es müssen vor dem Merge noch Anpassungen vorgenommen werden  

**Mergen: Ohne Konflikte (Sollte der Regelfall sein!)**  

* Wenn das Review positiv war (Approved) und GitHub anzeigt, dass keine Konflikte vorliegen („This branch has no conflicts with the base branch“):  
  * Die zugewiesene Maintainerin klickt auf 'Merge pull request' (bzw. 'Rebase and merge', um die lineare Historie beizubehalten) und bestätigt mit 'Confirm merge'.  
  * Danach kann der Feature-Branch über den Button 'Delete branch' direkt auf GitHub gelöscht werden.

**Mergen: Mit Merge-Konflikten**  

* Zeigt GitHub an, dass der Branch nicht automatisch gemergt werden kann („This branch has conflicts that must be resolved“), wurde der main-Branch in der Zwischenzeit durch einen anderen PR verändert.  

* **Wichtig:** Konflikte sollten nicht im einfachen GitHub-Web-Editor, sondern sauber lokal **! durch die PR-Erstellerin !** auf dem eigenen Rechner über einen erneuten Rebase gelöst werden (damit man den Code danach in IntelliJ direkt testen kann):  
  * Wechsle lokal in deinen Feature-Branch  
`git checkout dein-feature-branch`  

  * Hole den neuesten Stand und starte den Rebase auf den Hauptbranch  
`git fetch origin`  
`git rebase origin/main`  
Löse die angezeigten Konflikte in IntelliJ, füge die Dateien mit `git add [datei]` hinzu und beende den Vorgang mit `git rebase --continue`.  

* Prüfe kurz, ob das Projekt noch fehlerfrei baut und die Tests laufen.  

* Pushe den aktualisierten Stand wieder hoch  
`git push origin dein-feature-branch --force-with-lease`  
(Der Pull Request auf GitHub aktualisiert sich dadurch automatisch und könnte jetzt ohne Konflikte gemergt werden).  

* Nach einem Rebase:
  * Lief der Rebase ohne Konflikte durch, kann der PR direkt gemergt werden.
  * Mussten beim Rebase jedoch Merge-Konflikte manuell gelöst werden, wird die Reviewerin über das 'Re-request review'-Symbol auf GitHub um eine kurze Nachprüfung der betroffenen Stellen gebeten.  

* wird der PR von der Reviewerin 'Approved' kann dieser gemergt werden 

**Abschluss für alle Teammitglieder (Cleanup)**  
Nach jedem erfolgreichen Merge in den Hauptbranch müssen alle Entwicklerinnen ihren lokalen Stand aktualisieren, bevor sie an der nächsten Task weiterarbeiten:  
`git checkout main`  
`git pull`  

## GitHub-Kanban Board

## GitHub-Wiki

Workflow & Task-Management
1. Zuweisung: Tragt euch selbst den Tasks im GitHub-Board zu.
2. Status: Verschiebt den Task direkt auf „In Progress“, sobald ihr daran arbeitet.
3. Umsetzung: Code bearbeiten unter Beachtung der Commit-Regeln.

## Java.Doc