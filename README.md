# 🚒 Firefit Split Tool

Browser-Tool zum Analysieren von FireFit- und Firefighter-Challenge-Laufvideos:
Zwischenzeiten (Splits) auf die Hundertstel taggen, als Tabelle auswerten und
das Video mit **laufender Rennzeit und Split-Einblendungen** neu exportieren —
fertig für Instagram.

## Features

- 🎬 **Video-Tagging:** Video laden (Drag & Drop), mit Zeitlupe (bis 0,1×) und
  0,01-s-Schritten durchgehen, bei jedem Stationswechsel `Enter` drücken
- ⏱ **8-Split-Schema** für FireFit/FCC vorkonfiguriert (UP, ROPE, DOWN, HAMMER,
  HYDRANTS, HOSE, TRANSITION, DUMMYDRAG) — frei editierbar, eigene Schemata möglich
- 🏁 **Offizielle Zielzeit:** Die veröffentlichte Laufzeit wird eingegeben, der
  letzte Split berechnet sich daraus — das Video passt zur offiziellen Wertung
- ⚠️ **Penalty-Unterstützung:** Strafzeit wird rot eingeblendet und auf die
  Gesamtzeit addiert
- 📱 **Instagram-Reels-sicherer Export:** Alle Einblendungen (Wettkampf, Name,
  Team, Rennzeit, Splits) sitzen links im sicheren Bereich — keine Überlagerung
  mit Kamera-Icons, Caption oder Aktionsleiste
- 📝 **Optionaler Markdown-Export** der Lauf-Notiz mit allen Splits im
  Frontmatter (z. B. für Obsidian/Dataview)
- 🌍 **Deutsch / English:** Sprachumschalter oben rechts — auch die
  Split-Presets wechseln mit / language toggle top right, split presets
  switch along
- 🔒 **100 % lokal:** Kein Upload, kein Server, keine Installation — eine
  einzige HTML-Datei

## Nutzung

**🌐 Direkt im Browser starten — ohne Download:**
👉 **[bfleischer1985.github.io/Firefit_Split_Tool/lauf-analyse.html](https://bfleischer1985.github.io/Firefit_Split_Tool/lauf-analyse.html)**

Auch dabei bleibt alles lokal: Das Video wird nur in deinem Browser verarbeitet,
nichts wird hochgeladen.

1. Tool über den Link oben öffnen — oder [`lauf-analyse.html`](lauf-analyse.html)
   herunterladen und per Doppelklick öffnen (empfohlen: **Chrome oder Edge**
   → MP4-Export; Firefox erzeugt WebM)
2. Video reinziehen, Wettkampf/Name/Team/Datum eintragen, Disziplin-Preset wählen
3. Video abspielen und Marken setzen: `Enter` beim Start und bei jedem
   Split-Ereignis (das Tool zeigt immer das nächste erwartete Ereignis an)
4. Offizielle **Zielzeit** und ggf. **Penalty** eintragen
5. **„Video mit Overlay exportieren"** — der Export läuft in Echtzeit ab
   (3 s Vor-/Nachlauf) und lädt die fertige Datei herunter

## Tastatur

| Taste | Funktion |
|---|---|
| `Leertaste` | Play/Pause |
| `←` / `→` | ±5 Sekunden |
| `,` / `.` | 0,01 s zurück/vor |
| `−` / `+` | Abspieltempo |
| `Enter` | Marke setzen |
| `U` | Letzte Marke löschen |

## Splits anpassen

Die Split-Liste ist frei editierbar — eine Zeile pro Split im Format
`NAME = Ereignis am Split-Ende`, z. B.:

```
UP = Hand am Seil
ROPE = Schlauchpaket über Brüstung
DOWN = Hand am Hammer
```

Der letzte Split braucht keine Marke — er endet an der eingegebenen Zielzeit.

## Hinweise

- Der Video-Export ist eine Neukodierung (8 Mbit/s) — das Originalvideo
  behalten. Exportformat: MP4 (Chrome/Edge) bzw. WebM (Firefox)
- Das Videobild wechselt bauartbedingt nur im Frame-Raster des Videos
  (~alle 33 ms bei 30 fps); Marken werden trotzdem auf die Hundertstel gesetzt

---

Erstellt für die Feuerwehrsport-Community. Fragen und Verbesserungsvorschläge
gerne als GitHub Issue.
