# Astro Miner – Space Idle Mining

Baue auf einem fremden Planeten ein Bergbau-Imperium auf: Kleine Raumschiffe fliegen Erze und Kristalle von deinen Minen zum Lager, du verdienst Münzen, schaltest neue Minen frei und verbesserst deine Flotte.

## ▶ Spielen

**[ibaked161.github.io/astro-miner](https://ibaked161.github.io/astro-miner/)**

Läuft komplett im Browser und ist fürs Handy im Hochformat gemacht. Du kannst auch einfach `index.html` herunterladen und öffnen.

**Tipp fürs iPhone:** Öffne den Link in Safari und füge ihn über Teilen → „Zum Home-Bildschirm“ hinzu. Dann startet das Spiel wie eine App mit eigenem Icon.

## So funktioniert's

- **Erkunden:** Wische in alle Richtungen über die Planetenoberfläche und zoome mit zwei Fingern etwas heraus oder wieder hinein. Das Lager steht in der Mitte, die Minen liegen spiralförmig drumherum.
- **Abbauen:** Jede freigeschaltete Mine bekommt ein eigenes Raumschiff, das automatisch zwischen Mine und Lager pendelt.
- **Freischalten:** 10 Minen mit immer wertvolleren Ressourcen – von Orangeerz bis Quantenkern. Pfeile am Bildschirmrand zeigen dir den Weg zu deinen Minen und zur nächsten, die du kaufen kannst.
- **Verbessern:** Jede Mine hat ihr eigenes Raumschiff und ihren eigenen Bohrer. Tippe eine Mine an, dann öffnet sich ihr Fenster mit den Upgrades (oder nutze die Leiste unten und wechsle mit ‹ ›):
  - **Kapazität** – mehr Ladung pro Flug für dieses Raumschiff
  - **Speed** – dieses Raumschiff fliegt schneller
  - **Bohrer** – diese Mine baut schneller ab
  - Unter **Info** siehst du, ob gerade das Schiff oder der Bohrer der Engpass ist. Upgrades für wertvollere Minen kosten entsprechend mehr.
- **Kristalle:** Gibt es mit etwas Glück bei Lieferungen. Tausche sie gegen einen 2×-Boost oder gegen Münzen.

## Spielstand

- Wird automatisch auf deinem Gerät gespeichert
- **Offline-Fortschritt:** Deine Minen arbeiten weiter, während das Spiel geschlossen ist (bis zu 8 Stunden)
- Unter ⚙ Einstellungen kannst du den Fortschritt zurücksetzen

## Ressourcen

| Mine | Ressource | Wert pro Einheit |
|---|---|---|
| 1 | Orangeerz | 1 |
| 2 | Blaukristall | 3 |
| 3 | Smaragd | 8 |
| 4 | Amethyst | 20 |
| 5 | Rubin | 50 |
| 6 | Goldader | 130 |
| 7 | Plasmaquarz | 330 |
| 8 | Sternenstahl | 850 |
| 9 | Voidit | 2.200 |
| 10 | Quantenkern | 5.600 |

## Projektaufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Das komplette Spiel (HTML, CSS, JavaScript und alle Grafiken in einer Datei) |
| `manifest.webmanifest` | App-Infos für „Zum Home-Bildschirm“ |
| `icon-*.png` | App-Icons |

Gezeichnet wird alles auf einem HTML-Canvas, ohne externe Bibliotheken.
