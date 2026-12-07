# Methodik – Automotive Market Intelligence

Stand: 07.12.2026 | Interne Rechenprüfung anhand der Originaldateien `Automotive_Market_Intelligence.xlsx` und `AUTOMOTIVE.pbix`. Die externen Quelldaten sind noch nicht unabhängig verifiziert.

## 1. Ziel und Datenstruktur
Analyse der BEV-Pkw-Neuzulassungen in Deutschland (keine Bestandszahlen, keine Umsätze). Neun ausgewählte Marken: Volkswagen, BMW, Mercedes-Benz, Audi, Opel, Tesla, Hyundai, Renault, BYD. Die Auswahl ist nicht als vollständige Top-9 des deutschen Marktes belegt.

| Excel-Blatt | Inhalt |
|---|---|
| tbl_Monatliche_Marktdaten | 63 Hersteller-Jahr-Zeilen, 2020–2026; trotz Blattname Jahresdaten; 2026 nur Jan.–Okt. |
| Monatliche Marktdaten | 738 Hersteller-Monat-Zeilen, 82 Monate Jan. 2020–Okt. 2026, 9 Marken |
| Modelle & Preise | 18 ausgewählte Modellvarianten, je zwei pro Marke |
| Datenvalidierung | Soll-Ist-Abgleich, 18 gespeicherte Prüfungen mit Status OK |
| Wettbewerbsanalyse | 9 Marken, Jan.–Okt. 2025 vs. 2026 |
| Marktprognose | Hochrechnung 2026, Szenarien 2027–2030, historische CAGR und Quartile |

Die Gesamtmarktzahlen sind je Monat in allen neun Herstellerzeilen identisch; daher darf man sie nicht über sämtliche Hersteller summieren. Alle 82 Monatsgruppen wurden auf identische Gesamtmarktzahlen geprüft. Fehlende Beobachtungen (z. B. BYD vor 2023) nicht mit Null gleichsetzen; numerische Zulassungsbeobachtungen laut Validierungsblatt: 702. Die konkreten ursprünglichen Bereinigungsschritte sind nicht vollständig rekonstruierbar.

## 2. Kennzahlen und Wettbewerb

Gesamtmarkt Jan.–Okt. 2025: 434.627; Jan.–Okt. 2026: 698.230. Wachstum: `(698230/434627)-1 = 60,6504 %` (Anzeige 60,65 %).

Monatliche Werte: Blatt `Monatliche Marktdaten`, A=Hersteller-ID, B=Hersteller, C=Jahr, D=Monat, E=Datum, F=Markenzulassungen, G=Gesamtmarkt. Beispiel für 2026: `=SUMMEWENNS('Monatliche Marktdaten'!G2:G739;'Monatliche Marktdaten'!A2:A739;"H001";'Monatliche Marktdaten'!C2:C739;2026)` (2026 umfasst nur Januar bis Oktober). Für 2025 zusätzlich Nov./Dez. ausschließen.

Wettbewerbsanalyse A2:I10: Rang (nach Zulassungen 2026 absteigend), Marke, Zulassungen 2025, Zulassungen 2026, absolute Veränderung, Wachstum, Marktanteil 2025, Marktanteil 2026, Differenz in Prozentpunkten. Rechenlogik für Zeile 2: `=D2-C2`, `=D2/C2-1`, `=C2/434627`, `=D2/698230`, `=(H2-G2)*100`. Diese Formeln sind Reproduktionsbeispiele; die Originaltabelle enthält gespeicherte Zahlen statt Zellformeln. Die neun Markenwerte wurden gegen die monatlichen Zulassungen abgeglichen; Wachstum und Marktanteilsdifferenzen stimmen auf zwei Dezimalstellen.

| Marke | 2025 Jan.–Okt. | 2026 Jan.–Okt. | Wachstum | Marktanteil 2025 | Marktanteil 2026 | Veränderung pp |
|---|---:|---:|---:|---:|---:|---:|
| Volkswagen | 85718 | 87907 | 2,55 % | 19,72 % | 12,59 % | -7,13 |
| BMW | 39414 | 56717 | 43,90 % | 9,07 % | 8,12 % | -0,95 |
| Mercedes-Benz | 26976 | 53099 | 96,84 % | 6,21 % | 7,60 % | 1,40 |
| Tesla | 15595 | 47742 | 206,14 % | 3,59 % | 6,84 % | 3,25 |
| Audi | 31417 | 46058 | 46,60 % | 7,23 % | 6,60 % | -0,63 |
| Hyundai | 22260 | 25575 | 14,89 % | 5,12 % | 3,66 % | -1,46 |
| Renault | 10024 | 22996 | 129,41 % | 2,31 % | 3,29 % | 0,99 |
| Opel | 14466 | 22868 | 58,08 % | 3,33 % | 3,28 % | -0,05 |
| BYD | 7770 | 18716 | 140,88 % | 1,79 % | 2,68 % | 0,89 |

Marktanteile beziehen sich auf den gesamten deutschen BEV-Markt, nicht nur auf die neun Marken. Prozentpunkte sind nicht relative Prozentänderungen. Kleine Rundungsdifferenzen zwischen angezeigten Anteilen und Differenz sind möglich.

## 3. Szenarioanalyse 2026–2030

Zielgröße: jährliche BEV-Neuzulassungen. Vergleich historisch auf identische Monate beschränkt (Januar–Oktober).

| Jahr | Jan.–Okt. | Gesamtjahr laut Excel |
|---|---:|---:|
| 2020 | 121527 | 194163 |
| 2021 | 267255 | 355961 |
| 2022 | 308254 | 470559 |
| 2023 | 424623 | 524219 |
| 2024 | 311881 | 380609 |
| 2025 | 434627 | 545142 |
| 2026 | 698230 | noch nicht vollständig |

### 3.1 Historische Dreijahres-CAGR
`CAGR = (Endwert/Startwert)^(1/3)-1`.

| Fenster | Berechnung | CAGR |
|---|---|---:|
| 2020–2023 | (424623/121527)^(1/3)-1 | 51,74355 % |
| 2021–2024 | (311881/267255)^(1/3)-1 | 5,28206 % |
| 2022–2025 | (434627/308254)^(1/3)-1 | 12,13366 % |
| 2023–2026 | (698230/424623)^(1/3)-1 | 18,03161 % |

Original: `Marktprognose!C17:C20` enthält gerundete Werte. Die inklusive Quartilsberechnung wurde anhand der ungerundeten Monatsdaten reproduziert. Sortierte Stichprobe: 5,28206 %, 12,13366 %, 18,03161 %, 51,74355 %. Inklusive lineare Interpolation an Position `1+(n-1)*p`:
- Q1: Position 1,75 = 5,28206 % + 0,75 × (12,13366 % − 5,28206 %) = 10,42076 % → 10,42 %.
- Q2: Position 2,5 = Mittel der beiden mittleren Werte = 15,08263 % → 15,08 %.
- Q3: Position 3,25 = 18,03161 % + 0,25 × (51,74355 % − 18,03161 %) = 26,45960 % → 26,46 %.

Excel-Reproduktion: `QUARTILE.INKL(Bereich;1)`, `MEDIAN(Bereich)`, `QUARTILE.INKL(Bereich;3)` mit ungerundeten CAGR-Werten. Die Funktionswahl ist rechnerisch bestätigt, aber nicht als Originalformel gespeichert. Raten stehen in `Marktprognose!C10:C12`.

### 3.2 Hochrechnung 2026
Die Zahl 875.773 ist keine beobachtete Jahreszahl. Reproduzierbare Hochrechnung mit saisonalem Verhältnis des Vorjahres: `RUNDEN(698230*545142/434627;0) = 875773`. Annahme: Anteil Jan.–Okt. am Gesamtjahr entspricht 2025 (rund 79,73 %). Die ursprüngliche Formel ist nicht gespeichert, die Rechnung reproduziert aber exakt den Ausgangswert.

### 3.3 Projektion
`N(t)=RUNDEN(875773*(1+r)^(t-2026);0)` mit auf zwei Prozent-Nachkommastellen gerundeten Raten. Beispiel Excel für pessimistisch, Jahr in A3: `=RUNDEN($B$2*(1+$C$10)^(A3-$A$2);0)`. Basis: C2/C11; optimistisch: D2/C12. Alle 15 gespeicherten Werte in A2:D6 wurden reproduziert.

| Jahr | Pessimistisch | Basis | Optimistisch |
|---|---:|---:|---:|
| 2026 | 875773 | 875773 | 875773 |
| 2027 | 967029 | 1007840 | 1107503 |
| 2028 | 1067793 | 1159822 | 1400548 |
| 2029 | 1179057 | 1334723 | 1771133 |
| 2030 | 1301915 | 1535999 | 2239774 |

Die Szenarien sind bedingte Projektionen, keine Wahrscheinlichkeiten oder Konfidenzintervalle. Vier überlappende historische Fenster, Sondereffekte, konstante Wachstumsannahme, saisonale Hochrechnung anhand eines Vorjahres und keine expliziten Politik-/Preis-/Kapazitätsvariablen begrenzen die Aussagekraft.

## 4. Modell- und Preisanalyse
18 ausgewählte Varianten; X=Listenpreis EUR, Y=WLTP-Reichweite km, Farbe=Hersteller, Punkt=Modell. `Modelle & Preise!J2 = F2/G2` (EUR je km nomineller WLTP-Reichweite), `K2 = I2/698230` (Anteil Modellreihe am Gesamtmarkt). Beide Formeln sind im Original gespeichert. Die Modellreihen-Zulassungen sind nicht notwendigerweise Zulassungen exakt der ausgewählten Variante. WLTP ist ein standardisierter Testwert, keine garantierte Realreichweite. Preisstand häufig N.V.; Varianten, Batteriekapazität und Preise sind vor Publikation anhand der Einzelquellen zu bestätigen.

## 5. Power-BI-Implementierung
Die JSON-Berichtsdefinitionen im PBIX wurden direkt untersucht. Das eingebettete binäre Datenmodell wurde nicht vollständig ausgelesen; Beziehungen, Abfragen und Refresh wurden nicht ausgeführt.

| Visual | Felder und Aggregation laut PBIX |
|---|---|
| BEV-Neuzulassungen | Wettbewerbsanalyse: Hersteller, Summe BEV Jan–Okt 2026, absteigend |
| Wachstum | Hersteller, Summe Wachstum (%), absteigend |
| Marktanteilsveränderung | Hersteller, Summe Marktanteilsveränderung (pp), absteigend; positive/negative Werte |
| Historie | Monatliche Marktdaten: Datum, Maximum BEV-Gesamtmarkt DE, chronologisch; verhindert Mehrfachzählung pro Monat |
| Prognose | Marktprognose: Jahr, Summe je Szenariospalte; eine Datenzeile je Jahr |
| Preis/Reichweite | Modelle & Preise: Modell und Hersteller, Summe Listenpreis und WLTP-Reichweite; bei genau einer Zeile pro Modell/Marke korrekt |
| Gesamtmarkt-Karte | Summe BEV-Gesamtmarkt DE; visuelle Filter Jahr=2026 und Hersteller=Volkswagen, als technische Auswahl einer einzigen Kopie der Gesamtmarktdaten |
| Wachstum-Karte | Summe Markt_KPI.Marktwachstum; angezeigter Wert intern reproduziert; Ursprung der eingebetteten Tabelle nicht ausgelesen |
| Wachstumsführer | Hersteller als Kartenwert; Top 1 auf Rang, sortiert nach Summe Wachstum (%), ergibt bei eindeutigen Rängen Tesla |

Summen von Prozentwerten sind nur bei einer Zeile pro dargestellter Gruppe sinnvoll. Bei Datenaktualisierung Zeitfilter, eindeutige Schlüssel und Wechselwirkungen überprüfen. Die Wachstumsführerkarte verwendet im gespeicherten PBIX den Rang als Top-N-Filter, nicht direkt den Hersteller. Zwei leere Textfelder sind vorhanden; vor Export optional löschen. Die KPI-Karten sollten den Zeitraum Jan.–Okt. 2026 bzw. Vergleich Jan.–Okt. 2025/2026 im Titel nennen. Der Prognosetitel sollte „Szenarioanalyse“ enthalten.

## 6. Interpretation und Prüfstatus
Volkswagen führt bei den neun Marken (87.907), verliert aber 7,13 Prozentpunkte. Tesla hat das höchste relative Wachstum (206,14 %) und gewinnt 3,25 Prozentpunkte. Alle drei Szenarien wachsen aufgrund positiver angenommener Raten. Interne Zahlenprüfung erfolgreich; externe Quellen, Preisstände, Modellvarianten, Datenmodell-Refresh und Freigabe zur Weiterveröffentlichung sind noch offen. Originaldateien nicht ungeprüft öffentlich hochladen: persönliche Dateipfade und Metadaten entfernen bzw. prüfen.
