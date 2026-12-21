# ♡ My Little To-Do ♡

Eine kleine, gemütliche To-Do-App für Windows im Kanban-Stil: **Backlog · In Progress · On Hold · Done**.
Gemacht für Menschen, denen Struktur hilft, ohne dass die App selbst Stress macht.

![My Little To-Do im Kawaii-Design](screenshots/board-kawaii.png)

## Herunterladen

👉 **[Neueste Version herunterladen](../../releases/latest)**: dort `My-Little-To-Do-Setup-x.y.z.exe` laden und ausführen.

> **Windows zeigt „Der Computer wurde durch Windows geschützt“?**
> Die App ist nicht kostenpflichtig signiert. Klicke auf **„Weitere Informationen“** → **„Trotzdem ausführen“**.

**Updates kommen automatisch:** Beim Start schaut die App nach einer neuen Version und installiert sie selbst.

## Was sie kann

- 🔁 **Routinen**: wiederkehrende Aufgaben („Katzenklo sauber machen – alle 2 Tage“) tauchen von selbst im Backlog auf, X Tage nachdem du sie erledigt hast
- 🚦 **Ampel**: Karten werden gelb und rot, wenn sie zu lange liegen bleiben, abhängig von der Priorität und vom Fälligkeitsdatum
- 🔒 **Abhängigkeiten**: „erst das eine, dann das andere“; wartende Karten pausieren ihre Ampel
- 📎 **Anhänge**: Links, Bilder (auch per Strg+V oder Drag & Drop) und Dateien
- 🎉 **Kleine Belohnung**: Konfetti, wenn etwas auf Done landet
- 💭 **Sanfte Erinnerungen**, wenn länger nichts passiert ist (abschaltbar)
- ↩️ Rückgängig mit Strg+Z, Archiv, Suche, Fokus-Hinweis bei zu vielen Baustellen
- 📥 **Trello-Import** (Board-Export als JSON) und Trello-kompatibler Export
- 🤖 Optional mit **Claude** verbinden (MCP), um Karten per Chat anzulegen
- 🔐 Alles bleibt **lokal auf deinem Rechner**: kein Konto, keine Cloud

## Vier Designs

| Hell | Dunkel |
|---|---|
| ![Hell](screenshots/board-light.png) | ![Dunkel](screenshots/board-dark.png) |
| **Kawaii** | **Kawaii dunkel** |
| ![Kawaii](screenshots/board-kawaii.png) | ![Kawaii dunkel](screenshots/board-kawaii-dark.png) |

![Karte im Kawaii-Design](screenshots/karte-kawaii.png)

## Häufige Fragen

**Wo liegen meine Daten?** In `%APPDATA%\my-little-todo` (Einstellungen → „Datenordner öffnen“). Jeden Tag wird automatisch eine Sicherung angelegt.

**Wie ziehe ich auf einen anderen PC um?** Einstellungen → „Backup exportieren“ und auf dem neuen PC importieren. Anhänge liegen im Ordner `attachments` im Datenordner; den einfach mitkopieren.

**Kann ich meine Trello-Karten übernehmen?** Ja: in Trello das Board als JSON exportieren, dann in der App Einstellungen → „Von Trello importieren“.

---
Dieses Repository enthält nur die Installer.
