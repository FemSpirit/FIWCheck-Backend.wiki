> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @annika-schwarz  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026

In der Datenbank werden beim Starten der Anwendung folgende Tabellen via Seeder in der angegeben Reihenfolge befüllt bzw. geupdatet, da sie abhängig von einander sind:  

1. Stupo
2. Modulgruppe
3. Fachgruppe
4. Modul (Basisdaten mit Platzhaltertexten im Feld 'modul_beschreibung')
5. Modulbeschreibungen
6. ModulVoraussetzung

Unabhängig davon wird die Tabelle 'Role' befüllt.

***

# Role-Dateneinträge

1. `"student"`  
2. `"lecturer"`
3. `"admin"`

***

# Stupo-Dateneinträge (ORDER 1)

1. `gueltig_ab = 2024`
2. `gueltig_ab = 2014`

***

# Modulgruppe-Dateneinträge (ORDER 2)

1. `modulgruppe_bezeichnung = Betriebswirtschaftslehre`
2. `modulgruppe_bezeichnung = Mathematik`
3. `modulgruppe_bezeichnung = Programmierung`
4. `modulgruppe_bezeichnung = Software-Engineering`
5. `modulgruppe_bezeichnung = Gewählte Fremdsprache`
6. `modulgruppe_bezeichnung = Vertiefte Fremdsprache`

> Anmerkung:  
> MG Gewählte Fremdsprache gilt für AWE-Varianten 1 und 2  
> MG Vertiefte Fremdsprache gilt für AWE-Variante 3

***

# Fachgruppe-Dateneinträge (ORDER 3)

1. `fachgruppe_bezeichnung = Informatik`
2. `fachgruppe_bezeichnung = Wirtschaft`
3. `fachgruppe_bezeichnung = Praxis`
4. `fachgruppe_bezeichnung = Fachübergreifend`

> Anmerkung:
> Die Zuordnung der Fachgruppen erfolgt nur bei den Hauptmodulen aus der Stupo 2024

***

# Modul-Dateneinträge (Basisdaten) (ORDER 4)

1. `"B11", "Programmierung 1", "Hier kommt die Beschreibung für Modul B11 hin", 6, "4/2", "SL/PCÜ", true, "WiSe", 1, 0, false, false, stupo2024, fgInformatik, mgProg`
2. `"B12", "Rechnerarchitektur/Betriebssysteme", "Hier kommt die Beschreibung für Modul B12 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 1, null, true, false, stupo2024, fgInformatik, null`
3. `B13", "Grundlegende Konzepte der Informatik", "Hier kommt die Beschreibung für Modul B13 hin", 5, "4", "SL", true, "WiSe", 1, null, true, false, stupo2024, fgInformatik, null`
4. `"B14", "BWL 1: Grundlagen der BWL", "Hier kommt die Beschreibung für Modul B14 hin", 5, "4", "SL", true, "WiSe", 1, 0, false, false, stupo2024, fgWirtschaft, mgBwl`
5. `"B15", "Mathematik 1", "Hier kommt die Beschreibung für Modul B15 hin", 5, "2/2", "SL/PÜ", true, "WiSe", 1, 0, false, false, stupo2024, fgInformatik, mgMathe`
6. `"B16", "1. Fremdsprache 1", "Hier kommt die Beschreibung für Modul B16 hin", 4, "4", "PÜ", false, "WiSe", 1, 0, false, false, stupo2024, fgFachuebergreifend, mgGewFS`

7. `"B21", "Programmierung 2", "Hier kommt die Beschreibung für Modul B21 hin", 5, "2/2", "SL/PCÜ", true, "SoSe", 2, 100, true, true, stupo2024, fgInformatik, mgProg`
8. `"B22", "Mathematik 2", "Hier kommt die Beschreibung für Modul B22 hin", 6, "2/2", "SL/PÜ", true, "SoSe", 2, 100, true, true, stupo2024, fgInformatik, mgMathe`
9. `"B23", "Software-Engineering 1", "Hier kommt die Beschreibung für Modul B23 hin", 5, "2/2", "SL/PCÜ", true, "SoSe", 2, 50, true, true, stupo2024, fgInformatik, mgSwe`
10. `"B24", "Webtechnologien", "Hier kommt die Beschreibung für Modul B24 hin", 5, "2/2", "SL/PCÜ", true, "SoSe", 2, null, true, true, stupo2024, fgInformatik, null`
11. `"B25", "BWL 2: Rechnungswesen", "Hier kommt die Beschreibung für Modul B25 hin", 5, "2/2", "SL/PCÜ", true, "SoSe", 2, 50, true, true, stupo2024, fgWirtschaft, mgBwl`
12. `"B26", "1. Fremdsprache 2", "Hier kommt die Beschreibung für Modul B26 hin", 4, "4", "PÜ", true, "SoSe", 2, 100, true, true, stupo2024, fgFachuebergreifend, mgGewFS`

13. `"B31", "Data Science", "Hier kommt die Beschreibung für Modul B31 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 3, null, true, true, stupo2024, fgInformatik, null`
14. `"B32", "Software-Engineering 2", "Hier kommt die Beschreibung für Modul B32 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 3, 50, true, true, stupo2024, fgInformatik, mgSwe`
15. `"B33", "Datenbanksysteme", "Hier kommt die Beschreibung für Modul B33 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 3, null, true, true, stupo2024, fgInformatik, null`
16. `"B34", "Softwareentwicklungsprojekt", "Hier kommt die Beschreibung für Modul B34 hin", 10, "4/2", "PS/PS", false, "WiSe", 3, null, true, true, stupo2024, fgInformatik, null`
17. `"B35", "Projektmanagement", "Hier kommt die Beschreibung für Modul B35 hin", 5, "2/2", "PÜ/PÜ", true, "WiSe", 3, null, true, true, stupo2024, fgInformatik, null`

18. `"B41", "Wahlpflichtmodul (Wirtschafts-)Informatik 1", "Hier kommt die Beschreibung für Modul B41 hin", 5, "4", "PCÜ", false, "SoSe", 4, null, true, true, stupo2024, fgWirtschaft, null`
19. `"B42", "Wissenschaftliches Schreiben", "Hier kommt die Beschreibung für Modul B42 hin", 5, "2", "PÜ", true, "SoSe", 4, null, true, true, stupo2024, fgFachuebergreifend, null`
20. `"B43", "Fachpraktikum", "Hier kommt die Beschreibung für Modul B43 hin", 20, "", "", false, "SoSe", 4, null, true, false, stupo2024, fgPraxis, null`

21. `"B51", "Human Computer Interaction", "Hier kommt die Beschreibung für Modul B51 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 5, null, true, true, stupo2024, fgInformatik, null`
22. `"B52", "Verteilte Systeme", "Hier kommt die Beschreibung für Modul B52 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 5, null, true, true, stupo2024, fgInformatik, null`
23. `"B53", "Datenschutz und Datensicherheit", "Hier kommt die Beschreibung für Modul B53 hin", 5, "2/2", "SL/PCÜ", true, "WiSe", 5, null, true, true, stupo2024, fgInformatik, null`
24. `"B54", "Wahlpflichtmodul (Wirtschafts-)Informatik 2", "Hier kommt die Beschreibung für Modul B54 hin", 5, "4", "PCÜ", false, "WiSe", 5, null, true, true, stupo2024, fgWirtschaft, null`
25. `"B55", "Informatik und Gesellschaft", "Hier kommt die Beschreibung für Modul B55 hin", 5, "4", "SL", true, "WiSe", 5, null, true, true, stupo2024, fgFachuebergreifend, null`
26. `"B56", "Projekte in der Wirtschaft", "Hier kommt die Beschreibung für Modul B56 hin", 6, "4", "PS", false, "WiSe", 5, null, true, true, stupo2024, fgPraxis, null`

27. `"B61", "Modellierung von Informationssystemen", "Hier kommt die Beschreibung für Modul B61 hin", 5, "2/2", "SL/PCÜ", true, "SoSe", 6, null, true, true, stupo2024, fgInformatik, null`
28. `"B62", "BWL 3: Berufspraxis IT-Wirtschaft", "Hier kommt die Beschreibung für Modul B62 hin", 5, "2", "PÜ", true, "SoSe", 6, 50, true, true, stupo2024, fgWirtschaft, mgBwl`
29. `"B63", "AWE-Modul 1", "Hier kommt die Beschreibung für Modul B63 hin", 2, "2", "PÜ", false, "SoSe", 6, null, true, true, stupo2024, fgFachuebergreifend, null`
30. `"B64", "AWE-Modul 2", "Hier kommt die Beschreibung für Modul B64 hin", 2, "2", "PÜ", false, "SoSe", 6, null, true, true, stupo2024, fgFachuebergreifend, null`
31. `"B65", "Bachelorseminar und Abschlusskolloquium", "Hier kommt die Beschreibung für Modul B65 hin", 3, "1", "PS", true, "SoSe", 6, null, true, false, stupo2024, fgPraxis, null`
32. `"B66", "Bachelorarbeit", "Hier kommt die Beschreibung für Modul B66 hin", 12, "", "", true, "SoSe", 6, null, true, false, stupo2024, fgPraxis, null`

***

# Modulbeschreibungen-Dateneinträge (ORDER 5)

Die Modulbeschreibungen werden im Seeder aus den Markdown-Dateien unter `src > main > resources > modul-beschreibungen` ausgelesen und jeweils im Feld `modul_beschreibung` auf Basis der Modulnummer eingetragen. Dafür wird aus den Dateienamen der Markdown-Dateien jeweils die Modulnummer durch eine Methode extrahiert, d.h. zum Beispiel die Datei `B11.md` wird dem Modul mit der Modulnummer B11 zugeordnet.

***

# Modul Voraussetzungen-Dateneinträge (ORDER 6)

> NV ( Notwendige Voraussetzungen )  
1. `"B34", "B11", "NV"`  
2. `"B56", "B34", "NV"`  

> EV ( Empfohlene Voraussetzungen )  ohne Wahlpflichtmodule sowie Praktikum, Bachelorarbeit und Kolloquium  
3. `"B21", "B11", "EV"`  
4. `"B21", "B13", "EV"`  
5. `"B22", "B15", "EV"`  
6. `"B23", "B11", "EV"`  
7. `"B23", "B13", "EV"`  
8. `"B24", "B11", "EV"`  
9. `"B25", "B14", "EV"`  
10. `"B26", "B16", "EV"`  
11. `"B31", "B13", "EV"`  
12. `"B32", "B23", "EV"`  
13. `"B33", "B24", "EV"`  
14. `"B34", "B21", "EV"`  
15. `"B34", "B24", "EV"`  
16. `"B35", "B23", "EV"`  
17. `"B51", "B32", "EV"`  
18. `"B52", "B24", "EV"`  
19. `"B52", "B31", "EV"`  
20. `"B53", "B12", "EV"`  
21. `"B55", "B42", "EV"`  
22. `"B56", "B21", "EV"`  
23. `"B61", "B33", "EV"`  
24. `"B61", "B51", "EV"`  
25. `"B62", "B14", "EV"`  
26. `"B62", "B25", "EV"`