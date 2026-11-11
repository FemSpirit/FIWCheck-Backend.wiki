# Farben und Typografie
 
📌 Status: `🟡 In Bearbeitung`  
👤 Autorin: @s0596415  
🔍 Review: @teammitglied-name  
📅 Zuletzt geprüft: dd.mm.2026
 
---
 
Im Prototyp sind alle Farben als CSS-Variablen definiert. Es gibt ein helles und ein dunkles Farbschema.
 
## Farben
 
| Token | Verwendung | Hell | Dunkel |
|---|---|---|---|
| `--bg` | Seitenhintergrund | `#F8FBD8` | `#1B2214` |
| `--side` | Sidebar, aktive Tabs | `#C9E27F` | `#2C3A1D` |
| `--act` | Buttons, aktiver Menüpunkt, Balken | `#A4C639` | `#5C7A22` |
| `--card` | Karten, Listenzeilen | `#FFFFFF` | `#252F1B` |
| `--ink` | Text | `#23301A` | `#EEF3D6` |
| `--mut` | Sekundärtext | `#5D6B4A` | `#AAB88C` |
| `--line` | Linien, Balkenhintergrund | `#D9E3A8` | `#3A4A28` |
 
## Statusfarben
 
| Status | Farbe | Textfarbe darauf |
|---|---|---|
| offen | `#A9C1DD` (dunkel: `#3D5472`) | Standardtext |
| belegt / geplant | `#E9C04A` | `#2A2008` |
| bestanden | `#8FB36B` | `#10220A` |
| durchgefallen | `#D9786A` | `#2B0C07` |
 
Hinweisboxen: Warnung `#FBE3DC` mit Text `#5A1B10`, Erfolg `#E0EFC9` mit Text `#1D3A0B`, Tipp mit gelbem Rand `#E9C04A`.
 
**Regel:** Der Status wird nie nur über die Farbe vermittelt, sondern immer zusätzlich als Text (z. B. „bestanden").
 
**To do:** Kontraste vor der Abgabe mit einem Prüftool kontrollieren (Ziel: WCAG AA).
 
## Typografie
 
- Schrift: **Nunito** (Gewichte 400, 600, 800), Fallback `system-ui`, `sans-serif`
- Gewichte: 400 Fließtext, 600 Navigation und Zusatztexte, 800 Überschriften und Kennzahlen

| Element | Größe |
|---|---|
| Überschrift H1 | 1,9 rem (ca. 30 px) |
| Überschrift H2 | 1,15 rem (ca. 18 px) |
| Kennzahl | 1,8 rem (ca. 29 px) |
| Fließtext | 1 rem (16 px) |
| Sekundärtext | 0,85–0,9 rem |
| Modulkacheln, Pills, Legende | 0,78–0,82 rem |
 