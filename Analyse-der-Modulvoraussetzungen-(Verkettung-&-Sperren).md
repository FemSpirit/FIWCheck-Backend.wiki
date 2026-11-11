
> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @annika-schwarz *Kommentar: bitte auf Vollständigkeit & Korrektheit prüfen*  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026


## Analyse der Modulvoraussetzungen (Verkettung & Sperren)

### 0. Module ohne Voraussetzung (1. Fachsemester)

`B11 Prog 1`

`B12 Rechnerarchitektur / BS`

`B13 GKI`

`B14 BWL1`

`B15 Mathe 1`

`B16 1. Fremdsprache 1`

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
| **B43 Fachpraktikum** | Min. `60 ECTS` gesamt | Blockieren, wenn `Summe(LP_bestanden) < 60` |
| **B65 Bachelorseminar und Abschlusskolloquium / B65.1 Bachelorseminar** | Min. `177 ECTS` (einschl. erfolgreich bestandener BA-Arbeit) (s. §13 StuPO) | Vorbehaltlich Credit-Hürde |
| **B66 Bachelorarbeit** | Min. `151 ECTS` (außerdem noch "Sonderregelung" (s. §12 StuPO) | Vorbehaltlich Credit-Hürde |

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

---

### 3. Visualisierung der Programmier-Kette (Abhängigkeitsbaum)

```mermaid
graph TD
    %% --- FARB-DEFINITIONEN (CLASSDEFS) ---
    classDef itCore fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000;
    classDef math fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef business fill:#fff8e1,stroke:#ffa000,stroke-width:2px,color:#000;
    classDef language fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000;
    classDef practice fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px,color:#000;
    classDef ectsRequirement fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#c62828,stroke-dasharray: 5 5;
    classDef finalStep fill:#ffcdd2,stroke:#b71c1c,stroke-width:3px,color:#b71c1c;

    subgraph Grundlagen [1. Semester: Fundament]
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
    end

    subgraph ECTS [geforderte ECTS]
        ECTS60[Min. 60 ECTS]
        ECTS151[Min. 151 ECTS]
        ECTS177[Min. 171 ECTS]
    end

    subgraph PraxisUndProjekte [Praxis, WP & Abschluss]
        B34[B34 SE-Projekt]
        B35[B35 Projektmanagement]
        B41[B41 WP Wirtschaftsinformatik 1]
        B42[B42 Wissenschaftliches Schreiben]
        B43[Fachpraktikum]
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
    B11 -->|EV| B21
    B11 -->|EV| B23
    B11 -->|EV| B24
    B11 -->|NV| B34
    
    B13 -->|EV| B21
    B13 -->|EV| B23
    B13 -->|EV| B31

    B21 -->|EV| B34
    B21 -->|EV| B56
    B24 -->|EV| B34
    B24 -->|EV| B33
    B24 -->|EV| B52

    B23 -->|EV| B32
    B23 -->|EV| B35
    B32 -->|EV| B51

    B15 -->|EV| B22

    B14 -->|EV| B25
    B14 -->|EV| B62
    B25 -->|EV| B62

    B16 -->|EV| B26

    B12 -->|EV| B53
    B24 -->|EV| B52
    B31 -->|EV| B52
    B33 -->|EV| B61
    B51 -->|EV| B61

    B34 -->|NV| B56
    B42 -->|EV| B55
    ECTS60 -->|NV| B43
    
    ECTS177 -->|NV| B65
    ECTS151 -->|NV| B66

    %% --- KLASSEN-ZUWEISUNG DER KNOTEN ---
    class B11,B13,B12,B21,B23,B24,B31,B32,B33,B34,B35,B41,B51,B52,B53,B54,B56,B61 itCore;
    class B15,B22 math;
    class B14,B25,B62 business;
    class B16,B26 language;
    class B42,B43,B55,B63,B64,B65 practice;
    class B66 finalStep;
    class ECTS60,ECTS151,ECTS177 ectsRequirement;