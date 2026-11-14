> 📌 **Status:** `🟡 In Bearbeitung`  
> 👤 **Autorin:** @annika-schwarz  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026  

Im Folgenden halten wir fest, wie wir zusammenarbeiten möchten und auf welche Konventionen wir uns geeinigt haben. Diese Wiki-Seite dient dabei als Single _Source of Truth_, kann aber bei Anpassungsbedarf und nach gemeinsamen Beschlüssen laufend angepasst und erweitert werden.

## Meetings & Kommunikation 

| Wann? | Was? |
| :-- | :-- |
| donnerstags | Projekttag in Präsenz |  
| montags | 17:30 Uhr: Weekly online |
| dienstags | vor Review Code Freeze / alle PRs abgearbeitet |
| mittwochs | vor Review Austausch aktueller Stand / Vorbereitung Review |

Immer donnerstags werden jeweils für eine Woche per Glücksrad die Rollen **Protokoll, Focus Keeper und Time Keeper** festgelegt.

Meetings in größerer Gruppe werden protokolliert und in der HTW Cloud im Ordner Protokolle abgelegt: https://cloud.htw-berlin.de/f/170481207  
Die Dateibenennung folgt dem Schema: yyyy-mm-dd_Protokoll_[Projekttag oder Weekly]


Nach Erstellung PR: kurzer Hinweis in WhatsApp mit Kennzeichnung FE oder BE, #Nr und kurze Beschreibung

Nach Merge: kurzer Hinweis in WhatsApp "bitte BE/FE pullen"

## Git & GitHub

### Branch für eine Task im Kanban-Board erstellen
In der Task rechts unter "Development" "create Branch" klicken. Bei der Erstellung auf die Zuordnung zum richtigen Repository achten! Der Branch ist nun im Remote Repository angelegt. Im lokalen Repository mit "git pull" den aktuellen stand mitsamt aller Branches holen. Danach mit "git switch #[issue n°]-feature-branch" in den Branch wechseln.

### Branches für mehrere Tasks / fixes / refactor etc. erstellen

### Änderungen adden & Commits im feature-branch erstellen (Benennung)

Commit-Regeln:
▪ Umfang: Nicht zu viele kleine Einzelschritte committen. Mindestens 3 Dateien
zusammenfassen.
▪ Format: Am Anfang jedes Commits bitte ein Kürzel (Conventional Commits) 
verwenden:
Code-Änderungen & Entwicklung:
❖ feat: Neue Funktion für den Nutzer.
❖ fix: Fehlerbehebung (Bugfix).
❖ refactor: Code-Änderung ohne Funktionsänderung (aufräumen, 
umbenennen, Struktur verbessern).
❖ perf: Leistungs- oder Geschwindigkeitsverbesserung.
Dokumentation & Qualitätssicherung:
❖ docs: Reine Dokumentationsänderungen (README, Kommentare, Wikis).
❖ test: Tests hinzufügen oder korrigieren (Unit-/Integration-Tests).
❖ style: Formatierung, Leerzeichen, Semikolons (keine Logikänderung).
Infrastruktur & Prozesse:
❖ chore: Routineaufgaben (Build-Tools, .gitignore, Dependencies updaten).
❖ ci: CI/CD-Konfigurationen (GitHub Actions, GitLab CI).
❖ build: Änderungen am Build-System (npm, Maven, Gradle, pip).
Release-Management:
❖ release: Neues Release / Versionsnummer erhöhen.
❖ revert: Vorherigen Commit rückgängig machen.

### Feature-Branch aufs Remote Repository pushen & Pull Request stellen

### Pull Request reviewen & Mergen (mit und ohne Konflikte)

## GitHub-Kanban Board

## GitHub-Wiki

Workflow & Task-Management
1. Zuweisung: Tragt euch selbst den Tasks im GitHub-Board zu.
2. Status: Verschiebt den Task direkt auf „In Progress“, sobald ihr daran arbeitet.
3. Umsetzung: Code bearbeiten unter Beachtung der Commit-Regeln.

## Java.Doc