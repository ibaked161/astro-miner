# Astro Miner – Space Idle Mining

Baue auf einem fremden Planeten ein Bergbau-Imperium auf: Kleine Raumschiffe fliegen Erze und Kristalle von deinen Minen zum Lager, du verdienst Münzen, schaltest neue Minen frei und verbesserst deine Flotte.

## ▶ Spielen

**[ibaked161.github.io/astro-miner](https://ibaked161.github.io/astro-miner/)**

Läuft komplett im Browser und ist fürs Handy im Hochformat gemacht. Du kannst auch einfach `index.html` herunterladen und öffnen.

**Tipp fürs iPhone:** Öffne den Link in Safari und füge ihn über Teilen → „Zum Home-Bildschirm“ hinzu. Dann startet das Spiel wie eine App mit eigenem Icon.

## So funktioniert's

- **Erkunden:** Wische in alle Richtungen über die Planetenoberfläche und zoome mit zwei Fingern etwas heraus oder wieder hinein. Die Minen liegen bei jedem Spieler und jedem neuen Planeten in anderen Richtungen – ihre Entfernung zum Lager ist aber immer gleich, damit es fair bleibt. Das Lager steht in der Mitte, die Minen liegen spiralförmig drumherum.
- **Abbauen:** Jede freigeschaltete Mine bekommt ein eigenes Raumschiff, das automatisch zwischen Mine und Lager pendelt.
- **Freischalten:** 10 Minen mit immer wertvolleren Ressourcen – von Orangeerz bis Quantenkern. Pfeile am Bildschirmrand zeigen dir den Weg zu deinen Minen und zur nächsten, die du kaufen kannst.
- **Verbessern:** Jede Mine hat ihr eigenes Raumschiff und ihren eigenen Bohrer. Tippe eine Mine an, dann öffnet sich ihr Fenster mit den Upgrades (oder nutze die Leiste unten und wechsle mit ‹ ›):
  - **Kapazität** – mehr Ladung pro Flug für dieses Raumschiff
  - **Speed** – dieses Raumschiff fliegt schneller
  - **Bohrer** – diese Mine baut schneller ab
  - Unter **Info** siehst du, ob gerade das Schiff oder der Bohrer der Engpass ist. Upgrades für wertvollere Minen kosten entsprechend mehr.
- **Kristalle:** Gibt es mit etwas Glück bei Lieferungen. Tausche sie gegen einen 2×-Boost oder gegen Münzen.

## Mehr Features

- **Flotte:** Jede Mine kann bis zu 3 Raumschiffe bekommen (im Minen-Fenster unter „Flotte“).
- **Raumschiff-Stufen:** Mit steigender Kapazität und Speed wird das Schiff größer und bekommt stärkere Triebwerke (Stufe 1–3).
- **Lager-Upgrades:** Tippe aufs Lager – dort verbesserst du den Verkaufspreis (+10 % pro Level) und das Offline-Limit (bis 24 Stunden).
- **Neue Planeten:** Besitzt du alle Minen, fliegst du zum nächsten Planeten: **Leonis** (10 Minen) → **Cyra**, der Eisplanet (15 Minen) → **Vexa**, der Lavaplanet (20 Minen). Jeder Planet bringt 5 neue Minen und dauerhaft ×1,5 auf alle Einnahmen – aber dort kostet alles ×3 mehr. Kristalle und Erfolge behältst du.
- **Meteoriten:** Ab und zu fliegt ein Meteorit übers Bild. Antippen bringt Münzen, einen kurzen 2×-Boost oder Kristalle.
- **Erfolge 🏆:** 24 Ziele mit Kristall-Belohnung (Button oben rechts, die Zahl zeigt abholbare Belohnungen).
- **Tagesbonus:** Jeden Tag Kristalle, die Belohnung steigt bis Tag 7.
- **Aufträge:** Zeitlich begrenzte Lieferungen („Liefere 500 Smaragde in 10 Minuten“) – Belohnung: Kristalle und Münzen. Der aktuelle Auftrag steht oben links.
- **Ereignisse:** Sonnensturm (60 s doppelte Einnahmen), Erzfund (Mine antippen für einen Bonus) und Asteroidenfelder, die eine Route blockieren, bis du sie zerstörst.
- **Piloten:** Jede Mine kann einen Piloten für Kristalle bekommen (+25 % Speed, Kapazität oder Bohrer). Piloten bleiben auch auf neuen Planeten.
- **Forschung:** Beim Planetenwechsel gibt es Sternenstaub. Damit erforschst du dauerhafte Boni wie Effizienz, Startkapital oder Kristallglück (im Lager). Auf dem letzten Planeten kannst du ihn neu besiedeln, um mehr Sternenstaub zu sammeln.
- **Rangliste:** Tritt mit einem Namen bei und vergleiche dich mit anderen (Planet, dann verdiente Münzen). Braucht eine Internetverbindung.
- **Raumschiff-Skins:** Farbvarianten für alle Schiffe im Kristall-Shop.
- **Lager-Stufen:** Das Lager wächst ab 6 und 15 Minen.
- **Statistik, Musik & Einführung:** Statistik und Musik-Schalter in den Einstellungen; neue Spieler bekommen eine kurze Einführung.
- **Sound & Vibration:** In den Einstellungen an- und ausschaltbar (Vibration funktioniert nur unter Android).

## Spielstand

- Wird automatisch auf deinem Gerät gespeichert
- **Offline-Fortschritt:** Deine Minen arbeiten weiter, während das Spiel geschlossen ist (8 Stunden, mit Lager-Upgrades bis 24 Stunden)
- **Backup:** Unter ⚙ Einstellungen → „Spielstand exportieren“ bekommst du einen Code zum Kopieren. Mit „Spielstand importieren“ lädst du ihn auf einem anderen Gerät.
- Unter ⚙ Einstellungen kannst du den Fortschritt auch zurücksetzen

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
| 11–15 | Nebelperle, Sonnenglas, Kometeneis, Magmakern, Polarlicht | 14.000 – 600.000 (ab Cyra) |
| 16–20 | Dunkelmaterie, Sternenstaub, Chronit, Singularit, Urkristall | 1,5 Mio – 66 Mio (ab Vexa) |

## Projektaufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Das komplette Spiel (HTML, CSS, JavaScript und alle Grafiken in einer Datei) |
| `manifest.webmanifest` | App-Infos für „Zum Home-Bildschirm“ |
| `icon-*.png` | App-Icons |

Gezeichnet wird alles auf einem HTML-Canvas, ohne externe Bibliotheken.
