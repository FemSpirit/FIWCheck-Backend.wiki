> 📌 **Status:** `🟢 Abgeschlossen`  
> 👤 **Autorin:** @jessihoang  
> 🔍 **Review:** -- 
> 📅 **Zuletzt geprüft:** 19.11.2026

---

## 1. Übersicht & Zielsetzung
Dieses Entity-Relationship-Modell bildet die zentrale Datenbankstruktur für unsere Semesterplan-Assistent-App **fiwfeck** ab. Ziel des Datenmodells ist es, Studierende bei der individuellen Studienverlaufsplanung zu unterstützen, Studien- und Prüfungsordnungen (StuPo) abzubilden sowie Modulbelegungen, Voraussetzungen und Leistungsstände übersichtlich zu verwalten.

## 2. Entity-Relationship-Modell
Die vollständige grafische Darstellung der Entitäten, Attribute und Beziehungen befindet sich in folgender Datei:
* 📄 [ER Modell.pdf](https://github.com/user-attachments/files/35110440/ER.Modell.pdf)

## 3. Relationales Datenbankschema
Das aus dem ER-Modell abgeleitete relationale Schema umfasst insgesamt **11 Entitäten** inklusive ihrer Primär- und Fremdschlüssel sowie Datentypen:

**Textform:**
```text
Role : { [role_id : BIGINT; name : VARCHAR(50)] }

User : { [user_id : BIGINT; name : VARCHAR(30); email : VARCHAR(50); password : VARCHAR(255); role_id : BIGINT] }

Student : { [student_id : BIGINT; letzterLogin : TIMESTAMP; vollzeit : BOOLEAN; studiumBeginn : VARCHAR(20); aweVariante : INTEGER; stupo_id : BIGINT] }

Lecturer : { [lecturer_id : BIGINT] }

Stupo : { [stupo_id : BIGINT; gueltigAb : INTEGER] }

Modul : { [modul_id : BIGINT; modulnummer : VARCHAR(10); bezeichnung : VARCHAR(50); beschreibung : TEXT; ects : INTEGER; pflichtart : BOOLEAN; angebotssemester : VARCHAR(20); empfohlendesSemester : INTEGER; fliesstInGesamtnote : INTEGER; zeugnisrelevant : BOOLEAN; stupo_id : BIGINT; modulgruppe_id : BIGINT] }

Modulgruppe : { [modulgruppe_id : BIGINT; bezeichnung : VARCHAR(50)] }

Modul_Voraussetzung : { [voraussetzung_id : BIGINT; modul_id : BIGINT; voraussetzung_modul_id : BIGINT; voraussetzungstyp : VARCHAR(10)] }

Modul_Aequivalenz : { [aequivalenz_id : BIGINT; modul_id_alt : BIGINT; modul_id_neu : BIGINT] }

Belegung : { [belegung_id : BIGINT; status : VARCHAR(20); teilnote : DECIMAL(2,1); versuchsnummer : INTEGER; semesterplan_id : BIGINT; modul_id : BIGINT] }

Semesterplan : { [semesterplan_id : BIGINT; semester : INTEGER; student_id : BIGINT] }

```
**Tabellarische Schemadarstellung**
* [Tabellarische Schemadarstellung.pdf](https://github.com/user-attachments/files/35110992/Tabellarische.Schemadarstellung.pdf)
