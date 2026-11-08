> 📌 **Status:** `🔵 Bereit für Review`  
> 👤 **Autorin:** @MelaniJov  
> 🔍 **Review:** @teammitglied-name  
> 📅 **Zuletzt geprüft:** dd.mm.2026

## Ein Studierender stellt sich folgenden fehlerhaften Studienplan zusammen:

* **Semester 1 (25 ECTS):** B12, B13, B14, B15, B16 (Hinweis: **B11 Programmierung 1 wurde NICHT belegt**)
* **Semester 2 (25 ECTS):** Belegung von **B34 Softwareentwicklungsprojekt** (10 ECTS) zusammen mit B22, B23, B24
* **Semester 3 (20 ECTS):** Vorzeitige Belegung von **B43 Fachpraktikum** (20 ECTS)
* **Semester 4 (22 ECTS):** Belegung von **B56 Projekte in der Wirtschaft** (10 ECTS)
* **Semester 5 (12 ECTS):** Anmeldung der **B66 Bachelorarbeit** (12 ECTS)

---

## 2. Regelverstöße und Begründung

### Regelverstoß 1: Verletzung notwendiger Modul-Voraussetzungen
* **Fehler:** **B34 (Softwareentwicklungsprojekt)** wird in Semester 2 belegt, obwohl **B11 (Programmierung 1)** noch nicht absolviert/bestanden wurde.
* **Regel laut StuPO:** B11 ist zwingende Voraussetzung für B34.
* **Frontend ValidationError:** `"Modul B34 (Softwareentwicklungsprojekt) kann nicht belegt werden: Modul B11 (Programmierung 1) ist eine notwendige Voraussetzung und wurde bisher nicht bestanden."`

### Regelverstoß 2: Unterschreitung der ECTS für das Fachpraktikum
* **Fehler:** **B43 (Fachpraktikum)** wird in Semester 3 geplant. Zu diesem Zeitpunkt sind im Leistungsstand erst 50 ECTS nachgewiesen.
* **Regel laut StuPO:** Für den Antritt von B43 müssen mindestens **60 ECTS** erfolgreich bestanden sein.
* **Frontend ValidationError:** `"Modul B43 (Fachpraktikum) nicht zulässig: Mindestens 60 ECTS erforderlich (aktueller Stand: 50 ECTS)."`

### Regelverstoß 3: Voraussetzungsverletzung
* **Fehler:** **B56 (Projekte in der Wirtschaft)** wird belegt, obwohl B34 wegen der vorherigen Regelverstöße nicht gültig bestanden werden konnte.
* **Regel laut StuPO:** B34 ist notwendige Voraussetzung für B56.
* **Frontend ValidationError:** `"Modul B56 (Projekte in der Wirtschaft) kann nicht belegt werden: Modul B34 ist eine notwendige Voraussetzung."`

### Regelverstoß 4: Unterschreitung der ECTS für die Bachelorarbeit
* **Fehler:** **B66 (Bachelorarbeit)** wird in Semester 5 eingeplant.
* **Regel laut StuPO:** Für die Zulassung zur Bachelorarbeit müssen mindestens **151 ECTS** nachgewiesen werden (maximal 10 ECTS ausstehend).
* **Frontend ValidationError:** `"Zulassung zur Bachelorarbeit (B66) abgelehnt: Mindestens 151 ECTS erforderlich."`
