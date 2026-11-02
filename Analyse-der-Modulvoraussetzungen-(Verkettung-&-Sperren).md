## Analyse der Modulvoraussetzungen (Verkettung & Sperren)

In der StuPO wird unterschieden zwischen:
* **NV (Notwendige Voraussetzung):** MUSS bestanden sein, um das Modul überhaupt belegen/prüfen zu dürfen.
* **EV (Empfohlene Voraussetzung):** Empfehlung für die Belegungsreihenfolge (fachliche Vorkenntnisse).

### 1. Matrix der Notwendigen Voraussetzungen (Hard Constraints für App-Logik)
Für den Validierungs-Algorithmus der App müssen folgende strikte Sperren eingebaut werden:

| Ziel-Modul | Notwendige Voraussetzung (NV) | Regel / Logik |
| :--- | :--- | :--- |
| **B34 Softwareentwicklungsprojekt** | B11 (Prog 1) | Belegung sperren, wenn B11 fehlt |
| **B56 Projekte in der Wirtschaft** | B34 (Softwareentwicklungsprojekt) | Belegung sperren, wenn B34 fehlt |
| **B43 Fachpraktikum** | Mindestens 60 LP gesamt | Blockieren, wenn `Summe(LP_bestanden) < 60` |
| **B65.1 Bachelorseminar** | Siehe §13 StuPO | Vorbehaltlich Credit-Hürde |
| **B66 Bachelorarbeit** | Siehe §12 StuPO | Vorbehaltlich Credit-Hürde |

---

### 2. Matrix der Empfohlenen Voraussetzungen (Soft Constraints / App-Warnungen)
Diese Abhängigkeiten erzeugen bei Belegungsfehlern eine **Warnung** in der App (z.B. *"Achtung: Für dieses Modul wird empfohlen B11 bestanden zu haben"*):

| Ziel-Modul | Empfohlener Vorgänger (EV) |
| :--- | :--- |
| **B21 Programmierung 2** | B11 (Prog 1), B13 (GkI) |
| **B22 Mathematik 2** | B15 (Mathe 1) |
| **B23 Software-Engineering 1** | B11 (Prog 1), B13 (GkI) |
| **B24 Webtechnologien** | B11 (Prog 1) |
| **B25 BWL 2: Rechnungswesen** | B14 (BWL 1) |
| **B26 Fremdsprache 2** | B16 (Fremdsprache 1) |
| **B31 Data Science** | B13 (GkI) |
| **B32 Software-Engineering 2** | B23 (SWE 1) |
| **B33 Datenbanksysteme** | B24 (Webtech) |
| **B34 Softwareentw.-Projekt** | B21 (Prog 2), B24 (Webtech) |
| **B35 Projektmanagement** | B23 (SWE 1) |
| **B51 Human Computer Interaction** | B32 (SWE 2) |
| **B52 Verteilte Systeme** | B24 (Webtech), B31 (Data Science) |
| **B53 Datenschutz & -sicherheit** | B12 (Rechnerarchitektur/Betriebssys.) |
| **B55 Informatik & Gesellschaft** | B42 (Wiss. Schreiben) |
| **B56 Projekte in der Wirtschaft** | B21 (Prog 2) |
| **B61 Modellierung v. Info-Sys.** | B33 (Datenbanken), B51 (HCI) |
| **B62 BWL 3: Berufspraxis IT** | B14 (BWL 1), B25 (BWL 2) |

---

folgende Grafik ist noch auf Korrektheit zu prüfen:

### 3. Visualisierung der Programmier-Kette (Abhängigkeitsbaum)

```mermaid
graph TD
    B11[B11 Programmierung 1] --> B21[B21 Programmierung 2]
    B11 --> B23[B23 Software-Engineering 1]
    B11 --> B24[B24 Webtechnologien]
    
    B13[B13 Konzepte Informatik] --> B21
    B13 --> B23
    B13 --> B31[B31 Data Science]
    
    B23 --> B32[B32 Software-Engineering 2]
    B23 --> B35[B35 Projektmanagement]
    
    B21 --> B34[B34 SE-Projekt]
    B24 --> B34
    B11 --> B34
    
    B32 --> B51[B51 HCI]
    B51 --> B61[B61 Modellierung Info-Systeme]
    B33[B33 Datenbanken] --> B61