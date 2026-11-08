> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @MelaniJov  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026

# Beispiel: Ablauf der Studienplanerstellung, wie eine Studierende im **FIWCheck-Frontend** einen gültigen Studienplan im Teilzeitmodus (10 Semester) zusammenstellt und wie die Anwendung den bisherigen **Leistungsstand** sowie Notwendige Voraussetzungen prüft.

---

## 1. Ausgangslage & Leistungsstand der Studierenden

Bevor die Studierende ein höheres Modul einplant, ruft das Backend ihren aktuellen Prüfungsstatus aus der Datenbank (Entity `Leistungsstand`) ab:

* **Historie / Absolvierte Semester (Semester 1–4):**
  * `B11 Programmierung 1` $\rightarrow$ Status: **BESTANDEN** (6 ECTS)
  * `B12 Rechnerarchitektur & BS` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * `B13 Grundlegende Konzepte Info` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * `B14 BWL 1: Grundlagen` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * `B21 Programmierung 2` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * `B23 Software-Engineering 1` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * `B24 Webtechnologien` $\rightarrow$ Status: **BESTANDEN** (5 ECTS)
  * **Summe bisher erreichter ECTS:** 36 ECTS

---

## 2. Nutzeraktion im Frontend

Die Studierende plant nun im Frontend ihr **5. Teilzeitsemester** und wählt folgendes Modulpaket aus:
* `B31 Data Science` (5 ECTS)
* `B34 Softwareentwicklungsprojekt` (10 ECTS)
* `B35 Projektmanagement` (5 ECTS)

---

## 3. Automatische Validierungslogik im Backend

Sobald `B34` hinzugefügt wird, führt der `ValidationService` folgende Prüfungen aus:

1. **Abfrage Modulbedingung:** Welches Modul ist in der Entity `ModulVoraussetzung` als notwendige Voraussetzung für `B34` definiert?
   * $\rightarrow$ **Ergebnis:** `B11 Programmierung 1`.
2. **Abfrage Leistungsstand:** Welchen Status hat `B11` in der Datenbank der Studierenden?
   * $\rightarrow$ **Ergebnis:** `Status == "BESTANDEN"` $\rightarrow$ **Voraussetzung erfüllt!**
3. **Prüfung Workload (Teilzeit-Regel):**
   * Die Semesterlast beträgt **20 ECTS**. Im Teilzeitmodus ist dies regulär und löst keine Fehlermeldung bezüglich Unterbelegung aus.

---

## 4. API-Antwort vom Backend (JSON Response)

Bei erfolgreicher Validierung antwortet der Server an das Frontend mit folgender JSON-Struktur:

```json
{
  "isValid": true,
  "studentId": "s0598765",
  "planType": "TEILZEIT",
  "currentEcts": 36,
  "plannedSemesterEcts": 20,
  "validationErrors": [],
  "warnings": [
    {
      "code": "PART_TIME_WORKLOAD_NOTICE",
      "message": "Arbeitslast entspricht dem empfohlenen Teilzeitmodell (Anlage 3 StuPO)."
    }
  ]
}