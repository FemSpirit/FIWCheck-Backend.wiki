
> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @annika-schwarz *Kommentar: bitte auf Vollständigkeit & Korrektheit prüfen*  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026


## Analyse der Modulvoraussetzungen (Verkettung & Sperren)

### 0. Module ohne Voraussetzung

**1. Fachsemester:**

`B11 Prog 1`

`B12 RABS`

`B13 GKI`

`B14 BWL1`

`B15 Mathe 1`

`B16 Fremdsprache 1`

**6. Fachsemester:**

`B63 AWE 1`

`B64 AWE 2`

**Wahlpflichtmodule (Wirtschafts-)Informatik (`B41 WI 1`& `B54 WI 2`)**

`WP4 Vertiefung in Datenschutz und Datensicherheit`

`WP5 IT-Security`

`WP10 Ethik in Informatik`

`WP14 Besondere Kapitel der Informatik`

`WP15 Besondere Kapital der Wirtschaftsinformatik`

***

### 1. Differenzierung der Voraussetzungstypen

Die StuPO unterscheidet drei Typen von Voraussetzungen, die im Code unterschiedlich behandelt werden müssen:

| Typ | Beschreibung im UI | Verhalten der App-Engine |
| :--- | :--- | :--- |
| **Notwendige Voraussetzung (NV)** | Harte Sperre (z. B. rote Blockade) | Modul **kann nicht** belegt werden, solange die NV-Prüfungsleistung nicht als bestanden markiert ist. |
| **Empfohlene Voraussetzung (EV)** | Weiche Warnung (z. B. gelber Hinweis) | Modul **kann** belegt werden; die App zeigt lediglich einen Empfehlungshinweis an. |
| **ECTS-Schwellenwert (ECTS-Cap)** | Fortgeschrittenensperre | Modul setzt eine globale Mindestanzahl an absolvierten ECTS voraus (z. B. Fachpraktikum). |
| **Rahmen-StuPO-Bestimmung** | Fortgeschrittenensperre | Anmeldung zur BA-Arbeit setzt das erfolgreiche Bestehen aller Module aus Semester 1-3 voraus |

***

### 2. Matrix der Notwendigen Voraussetzungen (Hard Constraints für App-Logik)
Für den Validierungs-Algorithmus der App müssen folgende strikte Sperren eingebaut werden:

| Ziel-Modul | Notwendige Voraussetzung (NV) | Regel / Logik |
| :--- | :--- | :--- |
| **B34 Softwareentwicklungsprojekt** | `B11 Prog 1` | Belegung sperren, wenn B11 fehlt |
| **B56 Projekte in der Wirtschaft** | `B34 Softwareentw.-Projekt` | Belegung sperren, wenn B34 fehlt |
| **B43 Fachpraktikum** | Min. `60 ECTS` gesamt | Blockieren, wenn `Summe(LP_bestanden) < 60` |
| **B65 Bachelorseminar und Abschlusskolloquium / B65.1 Bachelorseminar** | Min. `177 ECTS` (einschl. erfolgreich bestandener BA-Arbeit) (s. §13 StuPO) | Vorbehaltlich Credit-Hürde |
| **B66 Bachelorarbeit** | Min. `151 ECTS` (außerdem noch "Sonderregelung" (s. §12 StuPO) | Vorbehaltlich Credit-Hürde |

***

### 3. Matrix der Empfohlenen Voraussetzungen (Soft Constraints / App-Warnungen)
Diese Abhängigkeiten erzeugen bei Belegungsfehlern eine **Warnung** in der App (z.B. *"Achtung: Für dieses Modul wird empfohlen B11 bestanden zu haben"*):

| Ziel-Modul | Empfohlene Voraussetzung (EV) |
| :--- | :--- |
| **B21 Programmierung 2** | `B11 Prog 1` **AND** `B13 GKI` |
| **B22 Mathematik 2** | `B15 Mathe 1` |
| **B23 Software-Engineering 1** | `B11 Prog 1` **AND** `B13 GKI` |
| **B24 Webtechnologien** | `B11 Prog 1` |
| **B25 BWL 2: Rechnungswesen** | `B14 BWL 1` |
| **B26 Fremdsprache 2** | `B16 Fremdsprache 1` |
| **nur bei Variante 3: B36 Fremdsprache 3** (Alternative für `B63 AWE 1` & `B64 AWE 2` | `B26 Fremdsprache 2` |
| **B31 Data Science** | `B13 GKI` |
| **B32 Software-Engineering 2** | `B23 SWE 1` |
| **B33 Datenbanksysteme** | `B24 Webtech` |
| **B34 Softwareentw.-Projekt** | `B21 Prog 2` **AND** `B24 Webtech` |
| **B35 Projektmanagement** | `B23 SWE 1` |
| **B51 Human Computer Interaction** | `B32 SWE 2` |
| **B52 Verteilte Systeme** | `B24 Webtech` **AND** `B31 Data Science` |
| **B53 Datenschutz & -sicherheit** | `B12 RABS` |
| **B55 Informatik & Gesellschaft** | `B42 Wiss. Schreiben` |
| **B56 Projekte in der Wirtschaft** | `B21 Prog 2` |
| **B61 Modellierung v. Info-Sys.** | `B33 Datenbanken` **AND** `B51 (HCI)` |
| **B62 BWL 3: Berufspraxis IT** | `B14 BWL 1` **AND** `B25 BWL 2` |
| **_Wahlpflichtmodule (Wirtschafts-)Informatik_** | | 
| **WP1 Machine Learning** | `B31 Data Science` |
| **WP2 Deep Learning** | `B31 Data Science` |
| **WP3 Vertiefung in Datenbanken und Datenstrukturen** | `B33 Datenbanken` |
| **WP6 Programmierung mit Python** | `B24 Webtech` |
| **WP7 DevOps** | `B32 SWE 2` |
| **WP8 Cloud Computing** | `B24 Webtech` |
| **WP9 Micro-Service-Architekturen** | `B24 Webtech` |
| **WP11 Business Intelligence** | `B33 Datenbanken`|
| **WP12 Design Patterns** | `B22 Mathe 2`|
| **WP13 Progressive Web Apps** | `B24 Webtech` |  

***

### 4. Komplexitätsgruppen & Regeln

### Module mit Kombination harter und weicher Voraussetzungen
| Ziel-Modul | Kombination NV & EV |
| :--- | :--- |
| **B34 Softwareentwicklungsprojekt** | NV: `B11 Prog 1` & EV: `B21 Prog 2` **AND** `B24 Webtech` |
| **B56 Projekte in der Wirtschaft** | NV: `B34 Softwareentw.-Projekt` & EV: `B21 Prog 2` |

### Module mit mehreren Voraussetzungen (NV & EV)
| Ziel-Modul | NV | | EV |
| :--- | :--- | :--- | :--- |
| **B21 Programmierung 2** | NV: `B11 Prog 1` **AND** `B13 GKI` | | |
| **B23 Software-Engineering 1** | | | EV: `B11 Prog 1` **AND** `B13 GKI` |
| **B34 Softwareentw.-Projekt** | NV: `B11 Prog 1` | **AND** | EV: `B21 Prog 2` **AND** `B24 Webtech` |
| **B52 Verteilte Systeme** | | | EV: `B24 Webtech` **AND** `B31 Data Science` |
| **B56 Projekte in der Wirtschaft** | NV: `B34 Softwareentw.-Projekt` | **AND** | EV: `B21 Prog 2` |
| **B61 Modellierung Informationssys.** | | | EV: `B33 Datenbanken` **AND** `B51 HCI` |
| **B62 Projekte in der Wirtschaft** | | | `B14 BWL 1`**AND** `B25 BWL 2` |

---

### 3. Modulgruppen
| Modulgruppe | Modul(e) und Notengewichtung |
| :--- | :--- |
| Betriebswirtschaftslehre | `B14 BWL 1`=0
| | `B25 BWL 2` = 50 |
| | `B62 BWL 3` = 50 |
| Mathematik | `B15 Mathe 1` = 0 |
| | `B22 Mathe 2` = 100 |
| Software-Engineering | `B23 SWE 1` = 50 |
| | `B32 SWE 2` = 50 |
| gewählte Fremdsprache (Varianten 1 & 2) | `B16 Fremdspr. 1` = 0 |
| | `B26 Fremdspr. 2` = 100 |
| Vertiefte Fremdsprache (Variante 3) | `B16 Fremdspr. 1` = 0 |
| | `B26 Fremdspr. 2` = 50 |
| | `B63+64 Fremdspr. 3` = 50 |

---

### 4. Visualisierung der Programmier-Kette (Abhängigkeitsbaum)

```mermaid
graph TD

    %% --- FARB-DEFINITIONEN (CLASSDEFS) ---
    classDef bwl fill:#e65100,stroke:#ffb300,stroke-width:2px,color:#fff;
    classDef mathe fill:#1b5e20,stroke:#66bb6a,stroke-width:2px,color:#fff;
    classDef prog fill:#01579b,stroke:#29b6f6,stroke-width:2px,color:#fff;
    classDef swe fill:#004d40,stroke:#26a69a,stroke-width:2px,color:#fff;
    classDef sprache-awe fill:#4a148c,stroke:#ab47bc,stroke-width:2px,color:#fff;
    classDef it fill:#283593,stroke:#7986cb,stroke-width:2px,color:#fff;
    classDef praxis fill:#bf360c,stroke:#ffa726,stroke-width:2px,color:#fff;
    classDef ectsRequirement fill:#b71c1c,stroke:#ff5252,stroke-width:2px,color:#fff,stroke-dasharray: 5 5;
    classDef wissenschaft fill:#880e4f,stroke:#ff80ab,stroke-width:3px,color:#fff;
    classDef optional fill:#424242,stroke:#bdbdbd,stroke-width:2px,color:#fff;

    subgraph Semester1 [1. Semester: keine Voraussetzungen]
        B11[B11 Prog 1]
        B12[B12 RABS]
        B13[B13 GKI]
        B14[B14 BWL 1]
        B15[B15 Mathe 1]
        B16[B16 Fremdsprache 1]
    end

    subgraph Semester2 [2. Semester]
        B21[B21 Prog 2]
        B22[B22 Mathe 2]
        B23[B23 SWE 1]
        B24[B24 WebTech]
        B25[B25 BWL 2]
        B26[B26 Fremdsprache 2]
    end

    subgraph Semster3 [3. Semester]
        B31[B31 Data Science]
        B32[B32 SWE 2]
        B33[B33 Datenbanksysteme]
        B34[Softwareent.-Projekt MG]
        B34.1[Softwareent.-Projekt]
        B34.2[Arbeitswelt IT]
        B35[Projektmanagement]
        B35.1[Agiles Projektmanagement]
        B35.2[Konfliktm. & Mediation]
    end

    subgraph Semester4 [4. Semester: Praktikum]
        B41[B41 WP Wirtschaftsinf. 1]
        B42[B42 Wissensch. Schreiben]
        B43[Fachpraktikum]
    end

    subgraph Semester5 [5. Semester: Mobilitätssemester]
        B51[B51 HCI]
        B52[B52 Verteilte Systeme]
        B53[B53 Datenschutz & -sicherh.]
        B54[B54 WP Wirtschaftsinf. 2]
        B55[B55 Informatik & Gesellschaft]
        B56[B56 Projekte in der Wirtschaft]
    end

    subgraph Semester6 [6. Semester: BA-Arbeit]
        B61[B61 Modellierung Inf.-Systeme]
        B62[B62 BWL 3]
        B63[B63 AWE1]
        B64[B64 AWE2]
        B65[B65 Bachelorseminar & Kolloquium]
        B65.1[B65.1 Bachelorseminar]
        B66[B66 Bachelorarbeit]
    end

    subgraph ECTS [geforderte ECTS & Module]
        ECTS60[Min. 60 ECTS]
        ECTS151[Min. 151 ECTS]
        ECTS177[Min. 171 ECTS]
        ModuleSem1-3[Module aus Semester 1-3]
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
    class B14,B25,B62 bwl;
    class B15,B22 mathe;
    class B11,B21 prog;
    class B23,B32 swe;
    class B16,B26,B63,B64 sprache-awe;
    class B12,B13,B24,B31,B33,B41,B51,B52,B53,B54,B61 it;
    class B34,B34.1,B34.2,B35,B35.1,B35.2,B43,B56 praxis;
    class B42,B55,B65,B65.1,B66 wissenschaft;
    class ECTS60,ECTS151,ECTS177,ModuleSem1-3 ectsRequirement;