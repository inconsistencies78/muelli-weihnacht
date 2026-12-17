# Mülli rettet die Weihnachtsfeier

Ein kleines Jump'n'Run im Pixel-Stil, entstanden in der IT-AG. Die sprechende Mülltonne Mülli hüpft durch die Schule, sammelt Müll und Schneeflocken ein und rettet am Ende die Weihnachtsfeier. Geschossen wird nicht.

Das Spiel läuft im Browser auf PC, Tablet und Handy (quer halten).

**Datenschutz:** Das Spiel ist eine einzige HTML-Datei. Es lädt nichts nach (keine Schriften, keine Bibliotheken, keine Sounddateien), hat kein Tracking und keine Anmeldung. Gespeichert werden nur die Einstellungen (Modus, Ton) und die Bestzeiten, und zwar im Browser des jeweiligen Geräts (localStorage).

## Die Level

1. **Der verschneite Schulhof**: Eisflächen, rollende Schneebälle, ein Trampolin
2. **Der lange Flur**: nasser Boden, Bälle, Papierflieger, Garderobe
3. **Im Klassenzimmer**: über Tische und Stühle springen
4. **Sekretariat und Lehrerzimmer**: Aktenstapel und Kopierer, die Papier spucken. Am Ende wartet die Aula.

Nach jedem Level wird der eingesammelte Müll sortiert: Bio, Papier, Plastik, Glas oder Restmüll. Es gibt 30 verschiedene Müllsorten, die bei jedem Spiel neu gemischt werden. Bei einigen kniffligen Fällen (zum Beispiel Saftkarton oder kaputtes Trinkglas) erklärt ein Tipp, warum sie in eine bestimmte Tonne gehören.

Auf Bälle, Papierflieger und Papierblätter kann man draufspringen, dann verpuffen sie. Die **Wollmütze** schaltet den Doppelsprung frei. Am **Schneemann** merkt sich das Spiel den Zwischenstand.

## Steuerung

| | Tastatur | Controller | Touch |
|---|---|---|---|
| Laufen | Pfeil links/rechts oder A / D | Steuerkreuz oder Stick | ◀ ▶ |
| Springen | Leertaste, Pfeil hoch oder W | eine der vier Haupttasten | Springen |
| Durch Plattform fallen | Pfeil runter oder S | Steuerkreuz unten | – |
| Pause | Esc oder P | Start | II |
| Ton an/aus | M | – | im Menü |
| Vollbild | F | – | im Menü |

**Modus „Leicht“:** Mülli verliert keine Herzen. Gut für die Jüngsten.

Hinweis: In der Artifact-Vorschau auf claude.ai funktionieren Controller nicht, weil die Vorschau den Zugriff sperrt. Direkt im Browser (lokal oder über GitHub Pages) geht es.

## Selbst umbauen

Die Datei `index.html` in einem Editor öffnen (zum Beispiel VS Code oder Notepad++). Ganz oben stehen Werte, die man gefahrlos ändern kann:

| Wert | Bedeutung | Ausprobieren |
|---|---|---|
| `SPRUNGKRAFT = 440` | wie hoch Mülli springt | 600 = Riesensprung |
| `SCHWERKRAFT = 1500` | wie stark Mülli fällt | 600 = wie auf dem Mond |
| `TEMPO = 140` | Laufgeschwindigkeit | 250 = Turbo |
| `TRAMPOLIN = 660` | Kraft des Trampolins | 900 = bis unter die Decke |
| `LEBEN = 3` | Herzen pro Versuch | |
| `ALLE_LEVEL_OFFEN = true` | alle Level im Menü wählbar | `false` = Level werden nach und nach freigeschaltet |
| `WIDMUNG = '...'` | Text im Finale | eigener Weihnachtsgruß |

Danach speichern und die Seite im Browser neu laden (F5).

### Level-Karten

Darunter stehen die Level als Textkarten. Jedes Zeichen ist ein Kästchen mit 16 × 16 Pixeln:

```
#  Boden / Wand            =  Plattform (von unten durchspringbar)
~  rutschig (Eis, Pfütze)  T  Trampolin
*  Schneeflocke            M  Müll zum Einsammeln
H  Wollmütze (Doppelsprung)
o  rollender Ball          p  Papierflieger      K  Kopierer
C  Zwischenstopp           P  Start              Z  Ziel
```

Regeln, damit das Level spielbar bleibt:

- Jedes Level braucht genau ein `P` und ein `Z`.
- Mülli springt ungefähr **3 Kästchen hoch** und **4 Kästchen weit**. Mit Trampolin sind es etwa 8 Kästchen nach oben.
- Bälle (`o`) und der Schneemann (`C`) brauchen Boden unter sich.
- Beim Ändern die Anführungszeichen `'` am Anfang und Ende jeder Zeile stehen lassen.

Wenn nach einer Änderung nur noch ein dunkler Bildschirm kommt, ist meistens ein Anführungszeichen oder Komma verloren gegangen. Mit F12 öffnet sich die Konsole, dort steht die Zeile mit dem Fehler.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `muelli-weihnacht`. Wichtig: Mit einem kostenlosen Konto funktioniert GitHub Pages nur bei **öffentlichen** Repositories.
2. Die Dateien `index.html` und `README.md` hochladen: im Repository **Add file → Upload files**, dann **Commit changes**.
3. **Settings → Pages** öffnen. Unter *Build and deployment* bei *Source* „Deploy from a branch“ wählen, Branch `main` und Ordner `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten ist das Spiel unter `https://DEIN-NUTZERNAME.github.io/muelli-weihnacht/` erreichbar. Die Adresse steht dann auch unter Settings → Pages.

Hinweis: Das Spiel selbst sammelt keine Daten. GitHub als Hoster verarbeitet beim Aufruf aber technisch bedingt die IP-Adresse der Besucher (Server-Logs). Ob das für die Schule so in Ordnung ist, am besten kurz mit der Schulleitung oder der/dem Datenschutzbeauftragten klären. Im Spiel stehen weder Schulname noch Namen von Personen. Das sollte beim Umbauen in einem öffentlichen Repository auch so bleiben.

**Ohne Internet:** `index.html` auf einen USB-Stick kopieren und direkt im Browser öffnen. Das funktioniert auch offline.

## QR-Code lokal erstellen

Der QR-Code wird auf dem eigenen Rechner erzeugt, der Link geht an keinen Online-Dienst:

```bash
pip install "qrcode[pil]"
qr "https://DEIN-NUTZERNAME.github.io/muelli-weihnacht/" > muelli-qr.png
```

## Zur Mülltrennung

Die Zuordnung im Spiel folgt den üblichen Regeln in Deutschland. Einzelne Städte regeln manches anders (zum Beispiel Gelbe Tonne oder Gelber Sack). Im Zweifel gilt der Abfallkalender der eigenen Stadt.

## Tipps für die IT-AG

- Zu zweit: abwechselnd spielen und Bestzeiten vergleichen. Die Rekorde stehen im Titelbild.
- Als Aufgabe: „Baut ein Level, das eure Nachbarin oder euer Nachbar schaffen kann.“ Danach werden die Laptops getauscht.
- Werte verändern und beobachten, was passiert. Was ändert sich bei `SCHWERKRAFT = 500`?
