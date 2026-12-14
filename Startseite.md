 📌 **Status:** `🟡 In Bearbeitung`
 👤 **Autorin:** @s0596415
 🔍 **Review:** 
 📅 **Zuletzt geprüft:** 14.12.2026

# Startseite (Öffentlicher & Geschützter Bereich)

##  Ziel & Überblick
Die Einstiegsseite von **FIWCheck** trennt klar zwischen nicht angemeldeten Besucher*innen und eingeloggten Nutzer*innen:

* 🌐 **Öffentliche Startseite (`OeffStartseite`)** – Dient als Landingpage für Gäste, erklärt die Kernfunktionen des Studienplaners und bietet direkte Einstiege zur Registrierung sowie zur Modulübersicht.
* 🔒 **Geschützte Startseite (`GeschStartseite`)** – Bildet die persönliche Startseite für angemeldete Studierende und Lehrende nach dem Login.

---

##  Komponenten & Routing-Übersicht

| Bereich | Komponente / Datei | Route(n) | Guard | Zugriff |
| :--- | :--- | :--- | :--- | :--- |
| **Öffentliche Startseite** | `OeffStartseite`<br>`src/app/oeff_startseite/` | `/`<br>`/startseite`<br>`/oeff-startseite` | `guestGuard` | Nur nicht eingeloggte Gäste |
| **Geschützte Startseite** | `GeschStartseite`<br>`src/app/gesch-startseite/` | `/gesch_startseite` | `authGuard` | Nur eingeloggte User (`student`, `lecturer`) |
| **Gast-Schutz** | `guestGuard`<br>`src/app/guest-guard.ts` | – | – | Leitet eingeloggte User automatisch auf `/gesch_startseite` |
| **Login-Schutz** | `authGuard`<br>`src/app/auth-guard.ts` | – | – | Leitet Gäste automatisch auf `/login` |

---

## Weiterleitungslogik

* **Nicht eingeloggt (Gast):**
  * Aufruf von `/`, `/startseite` oder `/oeff-startseite` ➡️ `guestGuard` erlaubt Zugriff (`true`) ➡️ **Öffentliche Startseite** wird angezeigt.
  * Aufruf von `/gesch_startseite` ➡️ `authGuard` blockiert Zugriff ➡️ Weiterleitung auf **`/login`**.
* **Eingeloggt (`student` / `lecturer`):**
  * Aufruf von `/`, `/startseite` oder `/oeff-startseite` ➡️ `guestGuard` erkennt aktives JWT ➡️ Weiterleitung auf **`/gesch_startseite`**.
  * Aufruf von `/gesch_startseite` ➡️ `authGuard` erlaubt Zugriff (`true`) ➡️ **Geschützte Startseite** wird angezeigt.

---

## 🧩 Aufbau der Komponenten

### 1. Öffentliche Startseite (`OeffStartseite`)
* **Hero-Bereich:** Begrüßungstext, Studiengangs-Badge (*FIW*), visuelle Fortschrittsvorschau (LP, Notenschnitt, Beispielmodule) sowie Call-to-Action-Buttons zu `/registrierungsformular` und `/moduluebersicht`.
* **Feature-Karten:** Übersicht der drei Hauptfunktionen (*Semester planen*, *Fortschritt sehen*, *Module nachschlagen*).
* **Einstiegsanleitung („So startest du“):** Drei Schritte von der Registrierung mit HTW-Mail bis zur Semesterplanung.

### 2. Geschützte Startseite (`GeschStartseite`)
* Persönlicher Einstiegsbereich nach dem Login, geschützt über `authGuard` mit Rollenfreigabe `['student', 'lecturer']`.

### 3. Dynamische Sidebar-Navigation (`SidebarComponent`)
In `src/app/sidebar/sidebar.ts` passt sich der Menüpunkt **„Startseite“** automatisch an den Login-Status an:
* **Ausgeloggt (`publicNavItems`):** verweist auf `/oeff_startseite`
* **Eingeloggt (`mainNavItems`):** verweist auf `/gesch_startseite` *(auch in der mobilen Bottom-Navigation aktiv)*

---

## 🧪 Unit-Tests
Die Zugriffskontrolle des `guestGuard` ist in `src/app/guest-guard.spec.ts` getestet:
* ✅ Nicht angemeldete Gäste werden durchgelassen (`true`).
* ✅ Gäste mit abgelaufenem JWT-Token werden durchgelassen (`true`).
* ✅ Bereits angemeldete Nutzer*innen werden automatisch weitergeleitet.