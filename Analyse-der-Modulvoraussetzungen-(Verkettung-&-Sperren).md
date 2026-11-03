## Analyse der Modulvoraussetzungen (Verkettung & Sperren)

### 1. Differenzierung der Voraussetzungstypen

Die StuPO unterscheidet drei Typen von Voraussetzungen, die im Code unterschiedlich behandelt werden müssen:

| Typ | Beschreibung im UI | Verhalten der App-Engine |
| :--- | :--- | :--- |
| **Notwendige Voraussetzung (NV)** | Harte Sperre (z. B. rote Blockade) | Modul **kann nicht** belegt werden, solange die NV-Prüfungsleistung nicht als bestanden markiert ist. |
| **Empfohlene Voraussetzung (EV)** | Weiche Warnung (z. B. gelber Hinweis) | Modul **kann** belegt werden; die App zeigt lediglich einen Empfehlungshinweis an. |
| **ECTS-Schwellenwert (ECTS-Cap)** | Fortgeschrittenensperre | Modul setzt eine globale Mindestanzahl an absolvierten ECTS voraus (z. B. Fachpraktikum). |

***

### 2. Matrix der Notwendigen Voraussetzungen (Hard Constraints für App-Logik)
Für den Validierungs-Algorithmus der App müssen folgende strikte Sperren eingebaut werden:

| Ziel-Modul | Notwendige Voraussetzung (NV) | Regel / Logik |
| :--- | :--- | :--- |
| **B34 Softwareentwicklungsprojekt** | `B11 (Prog 1)` | Belegung sperren, wenn B11 fehlt |
| **B56 Projekte in der Wirtschaft** | `B34 (Softwareentw.-Projekt)` | Belegung sperren, wenn B34 fehlt |
| **B43 Fachpraktikum** | Mindestens 60 LP gesamt | Blockieren, wenn `Summe(LP_bestanden) < 60` |
| **B65.1 Bachelorseminar** | Siehe §13 StuPO | Vorbehaltlich Credit-Hürde |
| **B66 Bachelorarbeit** | Siehe §12 StuPO | Vorbehaltlich Credit-Hürde |

---

### 3. Matrix der Empfohlenen Voraussetzungen (Soft Constraints / App-Warnungen)
Diese Abhängigkeiten erzeugen bei Belegungsfehlern eine **Warnung** in der App (z.B. *"Achtung: Für dieses Modul wird empfohlen B11 bestanden zu haben"*):

| Ziel-Modul | Empfohlene Voraussetzung (EV) |
| :--- | :--- |
| **B21 Programmierung 2** | `B11 (Prog 1)` **AND** `B13 (GKI)` |
| **B22 Mathematik 2** | `B15 (Mathe 1)` |
| **B23 Software-Engineering 1** | `B11 (Prog 1)` **AND** `B13 (GKI)` |
| **B24 Webtechnologien** | `B11 (Prog 1)` |
| **B25 BWL 2: Rechnungswesen** | `B14 (BWL 1)` |
| **B26 Fremdsprache 2** | `B16 (Fremdsprache 1)` |
| **B31 Data Science** | `B13 (GKI)` |
| **B32 Software-Engineering 2** | `B23 (SWE 1)` |
| **B33 Datenbanksysteme** | `B24 (Webtech)` |
| **B34 Softwareentw.-Projekt** | `B21 (Prog 2)` **AND** `B24 (Webtech)` |
| **B35 Projektmanagement** | `B23 (SWE 1)` |
| **B51 Human Computer Interaction** | `B32 (SWE 2)` |
| **B52 Verteilte Systeme** | `B24 (Webtech)` **AND** `B31 (Data Science)` |
| **B53 Datenschutz & -sicherheit** | `B12 (Rechnerarchitektur/Betriebssys.)` |
| **B55 Informatik & Gesellschaft** | `B42 (Wiss. Schreiben)` |
| **B56 Projekte in der Wirtschaft** | `B21 (Prog 2)` |
| **B61 Modellierung v. Info-Sys.** | `B33 (Datenbanken)` **AND** `B51 (HCI)` |
| **B62 BWL 3: Berufspraxis IT** | `B14 (BWL 1)` **AND** `B25 (BWL 2)` |

***

### 4. Komplexitätsgruppen & Regeln

### Module mit Kombination harter und weicher Voraussetzungen
| Ziel-Modul | Kombination NV & EV |
| :--- | :--- |
| **B34 Softwareentwicklungsprojekt** | NV: `B11 (Prog 1)` & EV: `B21 (Prog 2)` **AND** `B24 (Webtech)` |
| **B56 Projekte in der Wirtschaft** | NV: `B34 (Softwareentw.-Projekt)` & EV: `B21 (Prog 2)` |

### Module mit mehreren Voraussetzungen (NV & EV)
| Ziel-Modul | NV | | EV |
| :--- | :--- | :--- | :--- |
| **B21 (Programmierung 2)** | NV: `B11 (Prog 1)` **AND** `B13 (GKI)` | | |
| **B23 (Software-Engineering 1)** | | | EV: `B11 (Prog 1)` **AND** `B13 (GKI)` |
| **B34 (Softwareentw.-Projekt)** | NV: `B11 (Prog 1)` | **AND** | EV: `B21 (Prog 2)` **AND** `B24 (Webtech)` |
| **B52 (Verteilte Systeme)** | | | EV: `B24 (Webtech)` **AND** `B31 (Data Science)` |
| **B56 (Projekte in der Wirtschaft)** | NV: `B34 (Softwareentw.-Projekt` | **AND** | EV: `B21 (Prog 2)` |
| **B61 (Modellierung Informationssys.)** | | | EV: `B33 (Datenbanken)` **AND** `B51 (HCI)` |
| **B62 (Projekte in der Wirtschaft)** | | | `B14 (BWL 1)`**AND** `B25 (BWL 2)` |

### Weitere Voraussetzungen
| Ziel-Modul | Voraussetzungsart | Voraussetzung |
| :--- | :--- | :--- |
| **B43 (Fachpraktikum)** | ECTS-basierter Schwellenwert | NV: mindestens `60 ECTS` in absolvierten Modulen (user.earnedECTS >= 60) |
| Prüfungsordnungs-Paragraphen (§)
| **B65 (Bachelorseminar und Abschlusskolloquium)** | ECTS-basierter Schwellenwert & Prüfungsordnungs-Paragraphen (§13) |
| **B66 (Bachelorarbeit)** | ECTS-basierter Schwellenwert & Prüfungsordnungs-Paragraphen (§12) |

---

### 3. Visualisierung der Programmier-Kette (Abhängigkeitsbaum)
folgende Grafik ist noch final auf Korrektheit zu prüfen:

```mermaid
graph TD
    %% Styling / Subgraphen zur besseren Übersicht
    subgraph Grundlagen [1. & 2. Semester: Fundament]
        B11[B11 Programmierung 1]
        B13[B13 Konzepte Informatik]
        B12[B12 Rechnerarchitektur / BS]
        B15[B15 Mathematik 1]
        B14[B14 BWL 1: Grundlagen]
        B16[B16 Fremdsprache 1]
    end

    subgraph Aufbau [2. bis 4. Semester: Vertiefung]
        B21[B21 Programmierung 2]
        B22[B22 Mathematik 2]
        B23[B23 Software-Engineering 1]
        B24[B24 Webtechnologien]
        B25[B25 BWL 2: Rechnungswesen]
        B26[B26 Fremdsprache 2]
        B31[B31 Data Science]
        B32[B32 Software-Engineering 2]
        B33[B33 Datenbanksysteme]
        B35[B35 Projektmanagement]
    end

    subgraph PraxisUndProjekte [Praxis, WP & Abschluss]
        B34[B34 SE-Projekt]
        B41[B41 WP Wirtschaftsinformatik 1]
        B42[B42 Wissenschaftliches Schreiben]
        B51[B51 HCI]
        B52[B52 Verteilte Systeme]
        B53[B53 Datenschutz & -sicherheit]
        B54[B54 WP Wirtschaftsinformatik 2]
        B55[B55 Informatik und Gesellschaft]
        B56[B56 Projekte in der Wirtschaft]
        B61[B61 Modellierung Info-Systeme]
        B62[B62 BWL 3: Berufspraxis IT]
        B63[B63 AWE-Modul 1]
        B64[B64 AWE-Modul 2]
        B65[B65 Bachelorseminar & Kolloquium]
        B66[B66 Bachelorarbeit]
    end

    %% --- VERKNÜPFUNGEN / KANTEN ---

    %% Programmier- & SE-Strang
    B11 --> B21
    B11 --> B23
    B11 --> B24
    B11 --> B34
    
    B13 --> B21
    B13 --> B23
    B13 --> B31

    B21 --> B34
    B21 --> B56
    B24 --> B34
    B24 --> B33
    B24 --> B52

    B23 --> B32
    B23 --> B35
    B32 --> B51

    %% Mathematik-Strang
    B15 --> B22

    %% BWL-Strang
    B14 --> B25
    B14 --> B62
    B25 --> B62

    %% Sprach-Strang
    B16 --> B26

    %% System- & Sicherheits-Strang
    B12 --> B53
    B31 --> B52
    B31 --> B53

    %% Projekt- & Abschluss-Verknüpfungen
    B34 --> B56
    B33 --> B61
    B51 --> B61
    B42 --> B55
    
    %% Abschluss-Kette
    B42 --> B65
    B65 --> B66

    %% Hinweis zu den WP-Moduln B41 & B54:
    %% Sie stehen im System (wie AWE), sind aber oft an Wahlkataloge (Anlage 4) gekoppelt.