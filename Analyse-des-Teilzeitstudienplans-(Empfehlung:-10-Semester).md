> 📌 **Status:** `🟢 Freigegeben`  
> 👤 **Autorin:** @annika-schwarz  
> 🔍 **Review:** @MelaniJov  
> 📅 **Zuletzt geprüft:** 06.11.2026

## Analyse des Teilzeitstudienplans (Empfehlung: 10 Semester)

### 1. Rahmendaten & Arbeitslast (ECTS / Workload im Teilzeitmodell)
* **Gesamtzahl ECTS:** 180 LP (Regelstudienzeit im Teilzeitmodell: 10 Semester)
* **Ziel-Verteilung der Arbeitslast pro Semester:**
  * Sem 1: 21 LP | 18 SWS
  * Sem 2: 20 LP | 16 SWS
  * Sem 3: 19 LP | 16 SWS
  * Sem 4: 17 LP | 14 SWS
  * Sem 5: 20 LP | 14 SWS
  * Sem 6: 20 LP | (Fachpraktikum)
  * Sem 7: 20 LP | 16 SWS (Mobilitätssemester)
  * Sem 8: 17 LP | 10 SWS
  * Sem 9: 11 LP | 8 SWS
  * Sem 10: 15 LP | 3 SWS (+ Bachelorarbeit)
* **Validierungsregeln für die App:**
  * `Regel-T01 (Teilzeit-Arbeitslast):` Die Standard-Belegung ist auf **ca. 15–20 LP pro Semester** ausgelegt (statt 30 LP bei Vollzeit). Warnung ausgeben, wenn Belegung in Teilzeit > 22 LP pro Semester steigt.

### 2. Wesentliche Unterschiede & Abweichungen zum Vollzeitmodell
Für das Datenmodell der App müssen folgende Abweichungen in der zeitlichen Reihenfolge berücksichtigt werden:

1. **Entzerrung der Grundlagen (Sem 1–4):**
   * *Mathematik 1* rückt vom 1. in das **3. Semester**.
   * *Mathematik 2* rückt vom 2. in das **4. Semester**.
   * *Wissenschaftliches Schreiben (B42)* rückt vom 4. in das **8. Semester** (wird erst vor der Bachelorarbeit benötigt).
2. **Praktikum (Sem 6):**
   * Das *Fachpraktikum (B43)* ist im **6. Semester** angesiedelt (bei Vollzeit im 4. Semester). Bedingung bleibt: Mindestens 60 LP müssen vorher absolviert sein.
3. **Abschlussphase (Sem 9 & 10):**
   * *Verteilte Systeme (B52)* und *Projekte in der Wirtschaft (B56)* sind auf das **9. Semester** geschoben.
   * Das **10. Semester** ist ausschließlich für die Abschlussphase (*Bachelorseminar B65* & *Bachelorarbeit B66*) reserviert.

### 3. Technische Implikationen für die App-Validierung
* `Regel-T02 (Modell-Wechsel):` Der Belegungsplan-Algorithmus muss zwischen den zwei Profilen (*Vollzeit [6 Sem]* vs. *Teilzeit [10 Sem]*) umschaltbar sein.
* `Regel-T03 (Voraussetzungs-Kette bei Entzerrung):` Da Fächer wie Mathematik zeitlich nach hinten verschoben werden, verschieben sich auch die darauffolgenden Empfehlungen (z.B. *B31 Data Science* liegt im Teilzeitplan im 5. Semester nach *B22 Mathe 2* im 4. Semester).