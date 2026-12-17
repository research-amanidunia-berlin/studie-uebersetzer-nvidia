[English](README.md) · [Deutsch](README.de.md)

# NVIDIA Riva Translate auf einer Forschungswebsite

Wie gut hat NVIDIA `riva-translate-4b-instruct-v2` die Website [research.amanidunia.berlin](https://research.amanidunia.berlin) übersetzt? Zwei automatische Prüfungen durch andere Modelle, gelaufen vom 12. bis 20. November 2026. Lizenz CC BY 4.0 (siehe [LICENSE](LICENSE)).

**Was hier fehlt:** die Übersetzungen selbst. Sie kamen vom kostenlosen Testzugang auf build.nvidia.com, und die NVIDIA API Trial Terms of Service (§4.2) erlauben nicht, erzeugte Inhalte an andere weiterzugeben. Hier liegen Zählungen, Prüfwerte, unsere eigenen Quelltexte und die Urteile der Prüfer. Die Beispiele geben den Sinn der Riva-Fassung in unseren Worten wieder, nicht den Riva-Text.

**Stand:** Kein Mensch hat die Übersetzungen abgenommen. Geprüft haben andere Modelle, keine Menschen.

## Was übersetzt wurde

| Lauf | Quelle | Zielsprachen | Aufrufe | Ergebnis |
|---|---|---|---|---|
| Fragen | 311 Forschungsfragen, Englisch | 17: ar es fr hi id it ja ko nl pl pt ru th tr uk vi zh | 5 287 | alle HTTP 200 |
| Website | die ganze Website, 2 625 Abschnitte, Englisch | 15, die die Website noch nicht hatte: bg cs da el et fi hr hu lt lv no ro sk sl sv | 39 375 | alle HTTP 200 |
| Zusammenfassungen | 50 Berichtszusammenfassungen in vier Längen, Deutsch | Englisch, auf drei Arten (siehe Prüfung 2) | | |

Bei der Website bekam Riva nur Text: Die Seiten wurden an Block-Tags zerlegt, Tags, Platzhalter und Namen vor dem Senden geschützt. Hebräisch und Malaiisch kann Riva nicht. Zählung je Sprache: [riva/aufrufe.json](riva/aufrufe.json).

## Prüfung 1: clef:27b liest jeden Abschnitt der Website (9 Sprachen)

Je Abschnitt drei Ja/Nein-Fragen: Gibt die Übersetzung den Sinn vollständig wieder (*sinn*), ist sie in der Zielsprache (*sprache*), sind Tags, Platzhalter, Zahlen und Namen unverändert (*form*)? 10 Abschnitte je Aufruf; die Werte sind die Wahrscheinlichkeit für „ja“. Gestapelt rücken die Werte zur Mitte, darum liegen die Grenzen niedrig: unter 0,2 hakt es, 0,2 bis 0,35 prüfen, darüber kein Befund.

Je Sprache wurden 4 absichtlich falsche Paare eingemischt (2 vertauscht, 2 unübersetzt). Im Endstand liegen alle 36 unter der Grenze. Beim ersten lettischen Anlauf erkannte clef nur 2 von 4; der Lauf hielt an und wurde neu gestartet.

| Sprache | Sinn ohne Befund | prüfen | hakt |
|---|---|---|---|
| Dänisch | 92,2 % | 154 | 52 |
| Norwegisch | 90,4 % | 187 | 64 |
| Rumänisch | 90,4 % | 210 | 41 |
| Tschechisch | 87,2 % | 243 | 92 |
| Litauisch | 85,5 % | 290 | 91 |
| Ungarisch | 85,3 % | 258 | 128 |
| Lettisch | 84,4 % | 291 | 118 |
| Finnisch | 77,6 % | 378 | 211 |
| Griechisch | 73,1 % | 474 | 231 |
| **Alle 23 625 Abschnitte** | **85,1 %** | 2 485 | 1 028 |

Beispiele mit dem Sinn der Riva-Fassung in unseren Worten:

| Sprache | Quelle | Was die Riva-Fassung sagt |
|---|---|---|
| no | What kind of entity is a model, … | Was für eine Entität ist ein menschliches Beispiel, … |
| cs | The life of a model | Das Leben eines (Foto-)Models |
| cs | … dated, newest first. | … nach Datum, älteste zuerst |
| da | a model which only performs concern | ein Modell, das nur Einfluss ausübt |
| ro | tamper-evident benchmarks | offensichtlich sichtbare Benchmarks |

Häufigste Falle ist „model“ im Sinn von KI-Modell: Riva bekommt jeden Abschnitt ohne die Seite drumherum.

## Prüfung 2: GPT-6 Luna vergleicht Apple und Riva (Deutsch → Englisch)

50 Berichtszusammenfassungen in vier Längen, übersetzt von Apple Übersetzung und von Riva auf drei Arten: ganzer Text in einem Aufruf, Satz für Satz, in Satzgruppen. GPT-6 Luna (Denkstufe high) prüfte jede Fassung gegen das deutsche Original.

| | Treu | Vollständig | Fakten richtig | Sprache (0–3) | Fehler | davon weggelassen | Länge der ausführlichen Fassung (Median, EN/DE) |
|---|---|---|---|---|---|---|---|
| Apple | 39,5 % | 79,5 % | 62,5 % | 2,15 | 361 | 8 | 94 % |
| Riva, am Stück | 37,9 % | 61,0 % | 77,4 % | 2,54 | 284 | 117 | **27 %** |
| Riva, satzweise | 29,6 % | 58,2 % | 56,1 % | 2,20 | 431 | 21 | 93 % |
| Riva, Satzgruppen | 43,5 % | 68,0 % | 65,0 % | 2,38 | 348 | 22 | 91 % |

Am Stück schreibt Riva das natürlichste Englisch, lässt aber das meiste weg: Die ausführlichen Fassungen sind im Median nur 27 % so lang wie das Deutsche. Satzweise fehlt nichts mehr, dafür der Zusammenhang, und die Sinnfehler nehmen zu. Satzgruppen waren in dieser Stichprobe der beste Mittelweg.

## Grenzen

- Maschine prüft Maschine. „Kein Befund“ heißt, der Prüfer fand nichts, nicht dass die Übersetzung stimmt.
- Ein Teil der Fehler folgt aus unserem Aufbau: Riva bekam einzelne Abschnitte ohne die Seite drumherum.
- Die 13 älteren Sprachen der Website (Apple Übersetzung und GLM) hat Claude Haiku 5.5 (Denkstufe high, Batch) gesondert geprüft; daraus wurden 781 Korrekturen übernommen. Dieser Lauf gehört nicht zu diesem Repo.
- Impressum und Datenschutz fehlen, weil dort persönliche Kontaktdaten stehen.

Dateien und Formate: siehe [englische Fassung](README.md#files-and-formats).
