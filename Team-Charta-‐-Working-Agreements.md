> 📌 **Status:** `🟡 In Bearbeitung`  
> 👤 **Autorin:** @annika-schwarz  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026  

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

### Branch für eine Task aus dem Kanban-Board heraus erstellen

**Ausführliche Anleitung**  
[Anleitung_FeatureBranches_erstellen_v2.pdf](https://github.com/user-attachments/files/34874941/Anleitung_FeatureBranches_erstellen_v2.pdf)

**Kurzanleitung**  
In der Task rechts unter "Development" "create Branch" klicken. Bei der Erstellung auf die Zuordnung zum richtigen Repository achten! Der Branch ist nun im Remote Repository angelegt. Im lokalen Repository mit "git pull" im lokalen main-Branch den aktuellen stand mitsamt aller Branches holen. Danach mit "git switch #[issue n°]-[feature-branch-name]" in den Branch wechseln. 

**Branches für User Story-bezogene Fixes & Refactorings**  
Wenn kleine Fehler oder die Notwendigkeit des Umbennens oder des Umstrukturierens während der Arbeit an einer aktuellen oder kürzlich abgeschlossenen User Story aufgefallen sind, wird eine Task (Sub-Issue) mit aussagekräftigem Titel erstellt und mit dieser US verknüpft und dort heraus ein Branch erstellt. 

**Branches für kleine, allgemeine Fixes & Refactorings**
Handelt es sich um eine rein technische Kleinigkeit, die zu keiner spezifischen Feature-User-Story gehört (z. B. „Umbenennen einer globalen Helper-Klasse“, „Maven-Dependency auf Security-Lücke prüfen“ oder „Tippfehler in der README korrigieren“), wird auch eine Task im aktuellen Sprint erstellt, aber nicht mit einer US verknüpft. Dafür wird sie mit einem passendem Label versehen ('bug fix').

**Warum machen wir das?**  
Das Erstellen von Branches aus einer Task heraus gewährleistet Vollständigkeit im Kanban-Board (jede Code-Änderung ist im Board sichtbar), macht die Commit-Historie nachvollziehbar (Verknüpfung zwischen dem Commit/PR und dem Problem, das gelöst wurde) und bietet den Vorteil der Automatisierung (GitHub verknüpft den Branch, den PR und das Issue automatisch, sodass das Ticket beim Mergen des PRs direkt auf Done springt).

### Änderungen adden & commiten  

In einem Feature-Branch können – je nach Umfang der zugehörigen Task – ein oder mehrere Commits durchgeführt werden.

Änderungen am lokalen Projekt werden mit 'git add' für den nächsten Commit vorgemerkt (aus 'untracked bzw. modified Files' werden 'staged Files'). Dabei wählt 'git add [Dateiname(n]' gezielt einzelne Dateien aus, während 'git add .' sämtliche Änderungen im aktuellen Verzeichnis inklusive aller Unterordner übernimmt. Die gezielte Auswahl ist zu bevorzugen, damit keine unfertigen Änderungen oder unzusammenhängenden Dateien versehentlich mit-committet werden.

Ein Commit bildet immer eine in sich geschlossene, logische Einheit – unabhängig von der Anzahl der geänderten Dateien – und wird durch eine prägnante Commit-Nachricht (Titel und ggf. etwas längere Beschreibung) beschrieben.  

### Aufbau der Commit-Nachricht  

Jede Commit-Nachricht besteht aus einem Kürzel der Conventional Commits und einem kurzen, prägnanten Titel im Imperativ (Befehlsform, z.B. „hinzufügen“ statt „hinzugefügt“).  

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

### Feature-Branch aufs Remote Repository pushen & Pull Request stellen

### Pull Request reviewen & Mergen (mit und ohne Konflikte)

## GitHub-Kanban Board

## GitHub-Wiki

Workflow & Task-Management
1. Zuweisung: Tragt euch selbst den Tasks im GitHub-Board zu.
2. Status: Verschiebt den Task direkt auf „In Progress“, sobald ihr daran arbeitet.
3. Umsetzung: Code bearbeiten unter Beachtung der Commit-Regeln.

## Java.Doc