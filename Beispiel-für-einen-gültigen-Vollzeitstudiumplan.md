> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @MelaniJov  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026

# Beispiel: Ablauf der Studienplanerstellung, wie ein Studierender im **FIWCheck-Frontend** einen gültigen Studienplan zusammenstellt und wie die Anwendung die Eingaben automatisch validiert.

---

## 1. Nutzeraktion im Frontend
 Ziel der Studierenden ist es, ihren Studienplan für das 1. und 3. Fachsemester im System festzulegen:

1. **1. Semester:** Die Studierende wählt die regulären Pflichtmodule aus (Summe: 30 ECTS):
   * `B11` Programmierung 1 (5 ECTS)
   * `B12` Rechnerarchitektur & Betriebssysteme (5 ECTS)
   * `B13` Grundlegende Konzepte der Informatik (5 ECTS)
   * `B14` BWL 1 (5 ECTS)
   * `B15` Mathematik 1 (5 ECTS)
   * `B16` 1. Fremdsprache 1 (4 ECTS)

2. **3. Semester:** Die Studierende wählt unter anderem das Modul:
   * `B34` Softwareentwicklungsprojekt (10 ECTS)

---

## 2. Automatische Validierung durch das System

Sobald ein Modul hinzugefügt wird, führt das System folgende Prüfungen durch:
* **Voraussetzungsprüfung:** Das Backend prüft über die Entity `ModulVoraussetzung`, ob alle notwendigen Voraussetzungen erfüllt sind. Für `B34` wird geprüft, ob `B11` im 1. Semester eingeplant/bestanden ist. $\rightarrow$ **Ergebnis: Erfolgreich (B11 vorhanden)**
* **Workload-Prüfung:** Das System prüft, ob die Semesterlast genau 30 ECTS beträgt. $\rightarrow$ **Ergebnis: Erfolgreich**

---
## 3. API-Antwort vom Backend (JSON Response)

Bei erfolgreicher Validierung würde der Server an das Frontend mit folgender JSON-Struktur antworten:

```json
{
  "isValid": true,
  "studentId": "s0512345",
  "planType": "VOLLZEIT",
  "totalEcts": 60,
  "validationErrors": [],
  "warnings": []
}