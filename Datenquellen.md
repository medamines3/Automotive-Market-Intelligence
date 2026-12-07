# Datenquellen und Nachweisstatus

Die folgenden Bezeichnungen stammen aus dem Original-Excel, nicht aus einer unabhängig durchgeführten Quellenprüfung. Die Originaldatei enthält Quellenbezeichnungen, aber keine verifizierten direkten Beleglinks für jede Beobachtung. Die nachstehenden Webseiten dienen deshalb nur als Ausgangspunkte für die noch ausstehende Belegprüfung.

| Daten | Quellenbezeichnung im Original | Zeitraum | Nachweisstatus |
|---|---|---|---|
| Monatliche BEV-Zulassungen und Gesamtmarkt | KBA / Ladestopp | Jan. 2020–Okt. 2026 | genaue Tabellen/Artikel und Abrufdaten offen |
| Szenarioanalyse | KBA / Ladestopp, eigene Berechnungen | Jan.–Okt. 2020–2026 | Rechenlogik reproduziert, externe Basis ungeprüft |
| Modellreihen-Zulassungen | KBA / Ladestopp | Jan.–Okt. 2026 | Modellreihenabgrenzung und Einzelnachweise offen |
| Listenpreise, WLTP, Batterie | ADAC, Opel, Renault, EV Database, EV Guru (je nach Zeile) | Modelljahr 2026 | Varianten, Preisstand, Einzel-URL offen |

## Nachweisplan
- Kraftfahrt-Bundesamt: https://www.kba.de/ — monatliche Pkw-Neuzulassungen, BEV-Abgrenzung, Markenzahlen, Modellreihen.
- ADAC: https://www.adac.de/ — Autokatalog, exakte Modellvariante und technische Daten.
- Opel, Renault, Ladestopp, EV Database und EV Guru: konkrete im Projekt verwendete Seiten identifizieren, nicht pauschal als bestätigte Belege behandeln.
- Originalblatt `Modelle & Preise`, Spalten L–O: Modellvariante, Preisstand, Zulassungszeitraum, Datenquelle. Preisstand überwiegend N.V.; ein gespeicherter Datumswert ist vorhanden.
- Je Quelle direkte URL, Veröffentlichungs-/Abrufdatum, Tabellenname, Zeitraum, Einheiten, Filter und Nutzungsbedingungen dokumentieren. Datenweitergabe erst nach Prüfung der jeweiligen Lizenz.

## Rechenprüfung versus Quellenprüfung
Die 82 Gesamtmarkt-Monatsgruppen stimmen über die neun Marken hinweg überein. Excel-Blatt `Datenvalidierung` enthält Soll-Ist-Prüfungen; deren Übereinstimmung belegt interne Konsistenz, keine unabhängige Bestätigung der Sollwerte. Externe Zahlen nicht als amtlich verifiziert bezeichnen, bis Originalpublikationen abgeglichen wurden.

## Externer Abgleich am 07.12.2026

| Datenbereich | Ergebnis | Beleg |
|---|---|---|
| Deutsche BEV-Pkw-Neuzulassungen, Januar–Oktober | 434.627 (2025) und 698.230 (2026) stimmen mit der BEV-Zeile der Übersicht überein. Die Veränderung beträgt aus diesen Werten berechnet 60,65 %. | VDA/KBA, [Elektro Deutschland, Oktober 2026](https://www.vda.de/dam/jcr%3Ae73e3cb5-dd5d-4ac4-8915-a8b1435e05b3/Elektro%20Deutschland%20202610.pdf) |
| Jahreswerte für den Gesamtmarkt | 380.609 (2024) und 545.142 (2025) stimmen mit der ausgewiesenen BEV-Unterkategorie bei Pkw überein. | VDA/KBA, [Neuzulassungen und Besitzumschreibungen](https://www.vda.de/de/aktuelles/zahlen-und-daten/jahreszahlen/neuzulassungen-und-besitzumschreibungen) |
| Neun ausgewählte Marken | Die neun kumulierten Markenwerte stimmen in beiden Vergleichszeiträumen mit der Tabelle „Elektroautos nach Marke“ überein. | Ladestopp auf Basis von KBA-Daten, [Oktober 2025](https://www.ladestopp.de/zulassungszahlen/2025-10) und [Oktober 2026](https://www.ladestopp.de/zulassungszahlen/2026-10) |
| Historische Monatsreihe und Modellreihen | Vollständiger Einzelabgleich offen. Die KBA-Reihe FZ 28 ist ein amtlicher Ausgangspunkt für Daten zu alternativen Antrieben. | KBA, [FZ 28, Jahrgang 2026 auf GovData](https://data.gov.de/suche/daten/fz-28-2026-neuzulassungen-von-kraftfahrzeugen-mit-alternativem-antrieb) |
| Listenpreise, WLTP und Batterie | Der Nachweis je Variante und Stichtag ist offen. Die Arbeitsmappe nennt je nach Zeile ADAC, Opel, Renault, EV Database oder EV Guru. | [ADAC-Autokatalog](https://www.adac.de/rund-ums-fahrzeug/autokatalog/), [EV Database](https://ev-database.org/), [EV Guru](https://ev.guru/de-de/) |

## Weitergabe und Datenschutz

- Für die vollständigen Arbeitsdateien mit Quellenmaterial aus mehreren Angeboten liegt keine belegte Freigabe zur öffentlichen Weitergabe vor. Die Quellenangaben dienen der Nachvollziehbarkeit. Für eine öffentliche Fassung ist die Erlaubnis für die konkret verwendeten Daten und Inhalte je Anbieter zu klären. Der GovData-Eintrag, das [Ladestopp-Impressum](https://www.ladestopp.de/impressum) und das [EV-Guru-Impressum](https://ev.guru/de-de/impressum/) liefern keine pauschale Weitergabefreigabe für diese Arbeitsdateien.
- Die Excel-Datei enthält Autor- und Bearbeitermetadaten sowie einen gespeicherten Pfad. Diese Angaben sind vor öffentlicher Freigabe zu prüfen und bei Bedarf aus einer bereinigten Kopie zu entfernen.
- Die sichtbaren PBIX-Berichtsdefinitionen wurden stichprobenartig auf Pfade und Kontaktangaben geprüft. Das eingebettete Modell, die Power-Query-Verbindungen und lokale Quellpfade müssen vor einer öffentlichen Freigabe in Power BI Desktop vollständig geprüft werden. Der PDF-Export enthält in den gelesenen Standardfeldern PDFium als Ersteller und Produzent. Vor einer öffentlichen Freigabe sind auch die visuellen Exporte und die Commit-Autorendaten zu prüfen.

Freigabestatus: privat. Quellenabgleich und Weitergaberechte sind für die Veröffentlichung des vollständigen Pakets noch offen.
