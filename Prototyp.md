<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Prototyp</h1>
<p>📌 Status: <code>🟡 In Bearbeitung</code><br>
👤 Autorin: @s0596415<br>
🔍 Review: @teammitglied<br>
📅 Zuletzt geprüft: dd.mm.2026</p>



## Zweck

Der klickbare Prototyp zeigt, wie FiwCheck aussehen und funktionieren soll. Er dient dazu, Funktionen, Navigation und Abläufe im Team und mit den Betreuer_innen abzustimmen, bevor sie in Angular und Spring Boot umgesetzt werden.

- Umfang: eine einzelne HTML-Datei, ohne Backend und ohne Datenbank
- Alle Daten sind Beispieldaten im Skript (Studentin „Marie", 3. Semester)
- Das Design bleibt bewusst nah an unserem Figma-Entwurf der Startseite

**Link:** https://www.figma.com/design/O1m2W1zXky7cyxwBtfT98n/Low-FI-Wireframe?node-id=142-48892&t=UsxQOwi0j6KbS23u-1

## Rollen

| Rolle | Sieht |
|---|---|
| Studentin | Home, Profil, Stundenplan, Modulübersicht, Noten, Statistik (eigener Fortschritt), Kalender, Hilfe, Einstellung |
| Professor_in | Profil, Statistik, Hilfe, Einstellung |

## Leitprinzip: eine Aufgabe pro Bereich

| Bereich | Aufgabe | Nicht möglich dort |
|---|---|---|
| Home | Überblick | nichts ändern |
| Stundenplan | Semester planen | keine Noten eintragen |
| Modulübersicht | Nachschlagen (Module, StuPO) | nichts belegen oder benoten |
| Noten | Ergebnisse eintragen | nichts belegen |
| Statistik | Fortschritt ansehen | nichts ändern |
| Kalender | Termine | nichts ändern |

## Ablauf eines Moduls

1. **offen** (blau): noch nichts geplant
2. **geplant / belegt** (gelb): im Stundenplan eingeplant, im aktuellen Semester heißt das „belegt"
3. **bestanden** (grün) mit Note 
4. **durchgefallen** (rot): Module erscheinen im Stundenplan wieder als „wiederholen"

## Bezug zu den Anforderungen

| Anforderung | Im Prototyp |
|---|---|
| Registrieren und anmelden | Login mit Rollenwahl, Registrierung in zwei Schritten |
| Valider Stundenplan nach StuPO | Stundenplan prüft Voraussetzungen (z. B. Prog 1 für das Softwareentwicklungsprojekt) |
| Fortschritt je Lehrveranstaltung vermerken | Noten: Dropdown pro Modul |
| Anonymisierte Statistiken für Profs | Statistik in der Rolle Professor_in |
| Vorschlagsalgorithmus (nice-to-have) | Button „Vorschlag aus der StuPO" (einfache Version) |
| Vorhersage Notendurchschnitt (nice-to-have) | „Prognose Endnote" (vereinfacht, ohne Gewichtung der Bachelorarbeit) |
| Hinweise Frontend: StuPO, Voll-/Teilzeit, AWE-Variante | Registrierung und Profil; StuPO gesperrt, AWE-Variante änderbar |
| Rückmeldung nach dem 1. Semester | Kennzahl in der Prof-Statistik |
| Geplante Modulbelegungen für Profs | Balken je Modul in der Prof-Statistik |
| Unter 30 LP nach drei Semestern | Hinweis mit Button „Beratung wünschen" auf Home |
| Beratungswunsch erkennbar | Checkbox im Profil, Anzahl in der Prof-Statistik |
| Weiterstudium über Log-Dateien | Kennzahl „in den letzten 30 Tagen eingeloggt" |
| Gründe für Abbruch oder Exmatrikulation | Optionale anonyme Frage beim Konto löschen |

## Entscheidungen im Prototyp

- StuPO wird bei der Registrierung festgelegt und ist danach gesperrt. Alle weiteren Angaben (Studienmodell, AWE-Variante, Startsemester) folgen in einem zweiten Schritt, der übersprungen werden kann.
- Zukünftige Semester sind nur Pläne. Erst das aktuelle Semester zählt als „belegt".

