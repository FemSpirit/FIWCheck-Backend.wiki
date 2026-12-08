> 📌 **Status:** `🟢 Abgeschlossen`  
> 👤 **Autorin:** @jessihoang  
> 🔍 **Review:** @annika-schwarz 
> 📅 **Zuletzt geprüft:** 08.12.2026

zu Canva (Read-Only-Link): https://canva.link/kvgvpqpwwctbj45

---

## 1. Übersicht & Zielsetzung
Dieses Entity-Relationship-Modell bildet die zentrale Datenbankstruktur für unsere Semesterplan-Assistent-App **fiwfeck** ab. Ziel des Datenmodells ist es, Studierende bei der individuellen Studienverlaufsplanung zu unterstützen, Studien- und Prüfungsordnungen (StuPo) abzubilden sowie Modulbelegungen, Voraussetzungen und Leistungsstände übersichtlich zu verwalten.

## 2. Entity-Relationship-Modell
Die vollständige grafische Darstellung der Entitäten, Attribute und Beziehungen befindet sich in folgender Datei:
<img width="1000" alt="ERD-Team FemSpirit  FIWCheck (1)" src="https://github.com/user-attachments/assets/593c378a-e9cb-46fc-8669-12c231c7984a" />


## 3. Relationales Datenbankschema
Das aus dem ER-Modell abgeleitete relationale Schema umfasst insgesamt **11 Entitäten** inklusive ihrer Primär- und Fremdschlüssel sowie Datentypen:

**Textform:**
```text
Role : { [role_id : BIGINT; name : VARCHAR(50)] }

User : { [user_id : BIGINT; name : VARCHAR(30); email : VARCHAR(50); password : VARCHAR(255); role_id : BIGINT] }

Student : { [student_id : BIGINT; letzter_login : TIMESTAMP; vollzeit : BOOLEAN; studium_beginn : VARCHAR(20); awe_variante : INTEGER; stupo_id : BIGINT] }

Lecturer : { [lecturer_id : BIGINT] }

Stupo : { [stupo_id : BIGINT; gueltig_ab : INTEGER] }

Modul : { [modul_id : BIGINT; modulnummer : VARCHAR(10); modul_bezeichnung : VARCHAR(50); modul_beschreibung : TEXT; ects : INTEGER; pflichtart : BOOLEAN; angebotssemester : VARCHAR(20); empfohlendes_semester : INTEGER; fliesst_in_modulgruppennote : INTEGER; zeugnisrelevant : BOOLEAN; stupo_id : BIGINT; modulgruppe_id : BIGINT] }

Modulgruppe : { [modulgruppe_id : BIGINT; modulgruppe_bezeichnung : VARCHAR(50)] }

Fachgruppe : { [fachgruppe_id : BIGINT; fachgruppe_bezeichnung] }

Modul_Voraussetzung : { [voraussetzung_id : BIGINT; modul_id : BIGINT; voraussetzung_modul_id : BIGINT; voraussetzungstyp : VARCHAR(10)] }

Modul_Aequivalenz : { [aequivalenz_id : BIGINT; modul_id_alt : BIGINT; modul_id_neu : BIGINT] }

Belegung : { [belegung_id : BIGINT; status : VARCHAR(20); teilnote : DECIMAL(2,1); versuchsnummer : INTEGER; semesterplan_id : BIGINT; modul_id : BIGINT] }

Semesterplan : { [semesterplan_id : BIGINT; semester : INTEGER; student_id : BIGINT] }

```
**Tabellarische Schemadarstellung**
<img width="1000" alt="ERD-Team FemSpirit  FIWCheck (2)" src="https://github.com/user-attachments/assets/6b5f67a5-adfb-4170-9148-8242c394f6b6" />

