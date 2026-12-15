# Verda Stelo – Ideensammlung

Dec 15, 2026 · @Antonius

Bevor Neues dazukommt, wird Version 0.4.1-beta auf dem Handy gründlich geprüft. Alles Weitere unten ist eine Sammlung für später, ohne Zeitplan.

## Zuerst: Version 0.4.1 prüfen

- [x] Update über die alte Version installiert, Fortschritt, Serie und Tagesziel sind noch da
- [ ] App-Icon im Launcher sieht gut aus (runde und abgerundete Form)
- [ ] Dunkelmodus: bei „Automatisch“ folgt die App dem Handy, auch beim Umschalten im laufenden Betrieb; Status- und Navigationsleiste passen
- [ ] Einstellungen: Tagesziel, Erinnerung (kommt zur gewählten Uhrzeit, nur wenn das Ziel noch offen ist), Ton aus, Esperanto-Tastatur, Darstellung
- [ ] Ton: Stimme „Spomenka“, Antippen liest vor (Bildkarten, Sätze, Wortbausteine, Wörter im Satz), nach dem Prüfen wird die Lösung vorgelesen
- [x] Lektionen: genug Abwechslung, Wiederholungen sind markiert, Vulpos Meldungen stören nicht
- [ ] Abschluss: „Perfekte! Alles richtig.“ bei einer fehlerfreien Lektion
- [ ] Wort des Tages erscheint nach 20 Sekunden Stillstand auf der Startseite, höchstens einmal am Tag
- [ ] Offline im Flugmodus: alle Lektionen, Bilder und Töne funktionieren
- [ ] Zurück-Taste verhält sich sinnvoll (Einstellungen, Wort des Tages, mitten in der Lektion)
- [ ] Eintipp-Aufgaben mit offener Tastatur: Frage, Eingabe und Sonderzeichen bleiben sichtbar

## Inhalte

Der Kurs hat heute 137 Wörter und 122 Sätze in 16 Lektionen. Ziel sind über 1000 Wörter.

| Idee | Worum es geht | Aufwand | Zu bedenken |
| --- | --- | --- | --- |
| Themenpakete | Zusatzmodule wie „Auf der Party“, „Im Restaurant“, „Flirten“, je 2 bis 4 Lektionen | Mittel | Mit dem Kurswerkzeug machbar; Sprachdateien entstehen automatisch |
| Derbe Wörter | Umgangssprache und Schimpfwörter als eigenes Paket | Klein | Nur auf Wunsch einschaltbar, standardmäßig aus |
| Wörterbuch | Alle Wörter des Kurses nachschlagen, Suche Deutsch und Esperanto, mit Anhören und Bild | Mittel | Daten liegen schon im Kurs; offen: auch Wörter noch nicht begonnener Lektionen zeigen? |
| Mehr Vokabeln | Kurs von 137 auf über 1000 Wörter ausbauen | Groß | Größter Brocken; am besten Lektion für Lektion mit Rückmeldung der Tester |
| Kursprüfung | Esperanto-Sprechende lesen Sätze und Übersetzungen gegen | Klein | Wichtig, weil der Kurs mit KI-Hilfe entstand; Rückmeldungen z. B. als GitHub-Issues |
| Weitere Ausgangssprachen | Kurs und Oberfläche z. B. auf Englisch | Groß | Oberfläche ist bisher fest auf Deutsch geschrieben und müsste übersetzbar werden; je Sprache ein eigener Kurs |

## Erster Start: Intro mit Vulpo

Statt eines echten Videos ein kurzes animiertes Intro mit Vulpo: wenige Bildschirme, die nebenbei die Grundeinstellungen abfragen. Das bleibt klein, funktioniert offline und lässt sich später übersetzen. Aufwand: mittel, mit Einstufungstest groß.

1. Saluton! Vulpo stellt sich vor: was Esperanto ist und wie die App funktioniert
2. Ausgangssprache wählen (sobald es mehrere gibt)
3. Vorkenntnisse: Anfänger, etwas Erfahrung oder schon gut
   1. Bei „schon gut“ ein kurzer Einstufungstest, der passende Module überspringt
4. Tagesziel und Erinnerung
5. Ton, Esperanto-Tastatur, Darstellung
6. Erste Lektion starten

Das Intro kommt nur beim ersten Start und hat einen Knopf zum Überspringen. Alles bleibt später unter ⚙️ änderbar.

## Üben und Motivation

Das Lektions-Quiz mit Sternen ist der stärkste Anreiz, auch alte Lektionen zu wiederholen.

| Idee | Worum es geht | Aufwand | Zu bedenken |
| --- | --- | --- | --- |
| Lektions-Quiz mit Sternen | Pro Lektion etwa 10 Fragen ohne Hilfen: keine Übersetzung beim Antippen, kein Vorlesen. 1, 2 oder 3 Sterne je nach Fehlern | Mittel | Sterne an jeder Lektion auf der Startseite zeigen; „alles auf 3 Sterne bringen“ lockt zum Wiederholen |
| Minispiele | Galgenmännchen, Wortsalat (Buchstaben ordnen), Memory (Bild und Wort), 60-Sekunden-Rennen | Mittel | Nur Wörter aus begonnenen Lektionen; Vulpo als Spielleiter; Aufwand je Spiel |
| Lernstatistik | Gelernte Wörter, Übungstage, Trefferquote, die schwierigsten Wörter | Klein | Daten liegen größtenteils schon vor |
| Zwei Sprechtempi | Normal und langsam, z. B. mit Schildkröten-Taste | Klein | Sprachdateien doppelt, heute etwa 4 MB mehr |
| Abzeichen | Vulpo-Abzeichen für Serien, Sterne und fertige Module | Klein | Sparsam einsetzen, damit es nicht vom Lernen ablenkt |

## Sprache und Aussprache

Antworten per Sprache ist machbar, aber der aufwendigste Punkt der Liste.

| Idee | Worum es geht | Aufwand | Zu bedenken |
| --- | --- | --- | --- |
| Antworten per Sprache | Hör- und Übersetzungsaufgaben mündlich beantworten | Groß | Offline geht es mit [Vosk](https://alphacephei.com/vosk/models): Es kann Esperanto, kleine Modelle sind etwa 50 MB groß und stehen unter Apache 2.0. Alternative: ein [auf Esperanto trainiertes Whisper-Modell](https://huggingface.co/tarob0ba/whisper-small-eo-v0.2), das aber größer ist. Aussprache zu bewerten wäre noch eine Stufe schwieriger |
| Echte Aufnahmen | Online-Aufnahme-Studio auf GitHub Pages: Helfer nehmen im Browser auf und schicken eine ZIP-Datei | Mittel | Kein offener Port am Pi nötig; jede Aufnahme wird vor dem Einspielen angehört |

## Technik und Verteilung

Fortschritt sichern gehört vor den Wechsel zu F-Droid, sonst verlieren Tester beim Umstieg ihren Stand.

| Idee | Worum es geht | Aufwand | Zu bedenken |
| --- | --- | --- | --- |
| Fortschritt sichern | Lernstand als Datei exportieren und wieder einlesen | Klein | F-Droid signiert mit eigenem Schlüssel, also ist eine Neuinstallation nötig; auch beim Handywechsel |
| F-Droid-Antrag | Merge Request bei fdroiddata | Klein | Verlangt 3 bis 6 Monate öffentliche Entwicklung, also frühestens etwa März bis Juni 2027; IzzyOnDroid nimmt keine Apps mit KI-generiertem Code |
| Vulpo in hoher Auflösung | Einzelbilder statt der Übersichtsbilder | Klein | Schärfere Icons und Bilder; neue Posen lassen sich mit design/vulpo/make\_assets.py einbauen |
| Einfarbiges App-Icon | Icon, das sich ab Android 13 dem Farbschema anpasst | Klein | Braucht eine einfarbige Vulpo-Silhouette |

## Vorschlag zur Reihenfolge

Zuerst das Kleine, das Testern sofort hilft, dann die Inhalte, zuletzt die großen Brocken.

1. Version 0.4.1 prüfen und Rückmeldungen der Beta-Tester sammeln
2. Kursprüfung durch Esperanto-Sprechende und Fortschritt sichern
3. Mehr Vokabeln und Themenpakete, dazu das Wörterbuch
4. Lektions-Quiz mit Sternen
5. Intro mit Vulpo
6. Minispiele und Lernstatistik
7. F-Droid-Antrag, frühestens im Frühjahr 2027
8. Weitere Ausgangssprachen und Antworten per Sprache

Quellen: [Vosk-Modelle](https://alphacephei.com/vosk/models), [Whisper Small Esperanto](https://huggingface.co/tarob0ba/whisper-small-eo-v0.2), [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/), [IzzyOnDroid Inclusion Policy](https://izzyondroid.org/docs/general/AppInclusionPolicy/)\
\
Beim Tippen auf den Grünen Stern oben links oder der SChrift Verda Stelo kann man sich das Wort des Tages nochmal anzeigen lassen