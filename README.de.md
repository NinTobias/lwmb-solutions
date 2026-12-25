# Landeswettbewerb Mathematik Bayern: ausgewählte Lösungen

*[English version](README.md)*

Meine Lösungen zu <!--count-->56<!--/count--> Aufgaben des
[Landeswettbewerbs Mathematik Bayern](https://www.lwmb.de) (LWMB) aus den Jahrgängen
<!--first-->1998/99<!--/first--> bis <!--last-->2026/27<!--/last-->. Gesetzt in LaTeX und in zwei Sprachen mit gleichem Inhalt verfügbar:

- **[Deutsche PDF](lwmb-loesungen-de.pdf)**
- **[Englische PDF](lwmb-solutions-en.pdf)**

## Inhalt

Wenn nicht anders angegeben, stammen die Aufgaben aus der ersten Runde.

<!--table-->
| Jahrgang | Aufgaben |
|---|---|
| [1998/99](de/1998-99.tex) | 2 Vorzeichen im Hunderterfeld · 3 Dreieck im Quadrat · 4 Produkt aller Teiler · 6 Zahlenfolge mit 1001 |
| [1999/2000](de/1999-00.tex) | 6 Die Zahlen 19, 199, 1999, … |
| [2002/03](de/2002-03.tex) | 1 Quadratzahlen in der Kartenreihe · 2 Zwei Kreise, ein Winkel · 3 Diagonalen im Prisma · 5 Stern im Quadrat · 6 101 Kugeln in zwei Schalen |
| [2005/06](de/2005-06.tex) | 1 Papierstücke · 5 Vier Primzahlen |
| [2006/07](de/2006-07.tex) | 1 Ziffernreihe · 2 Der übersehene Winkel · 3 Genau zwei Primteiler · 5 Zocker-Tom |
| [2007/08](de/2007-08.tex) | 1 Gefärbte Würfel |
| [2008/09](de/2008-09.tex) | 1 Zerlegung eines Vierecks · 2 Produkt aller Differenzen · 3 Zahlen wegwischen · 4 Würfel aus Spielwürfeln · 5 Differenz zweier Quadratzahlen |
| [2012/13](de/2012-13.tex) | 1 Drei Zahlen an der Tafel |
| [2013/14](de/2013-14.tex) | 1 Primzahlsummen im Achteck · 2 Drei Punkte auf einer Geraden? · 3 Addition mit Übertrag · 6 Teilbarkeit durch 288 |
| [2014/15](de/2014-15.tex) | 2 Umrahmte Vielecke · 3 Vier Primzahlen · 4 Dreieck im Koordinatensystem · 5 Plus oder Minus |
| [2015/16](de/2015-16.tex) | 1 Pauls Geheimzahl · 2 Winkel am Halbkreis · 4 Schnittpunkt zweier Kreise im Quadrat · 5 Drei Schalen mit Murmeln |
| [2016/17](de/2016-17.tex) | 1 Rechteck aus zwölf Quadraten · 4 Perlenkette · 5 Jahreszahlen und Zweierpotenzen |
| [2019/20](de/2019-20.tex) | 2 Drei gleich lange Stäbe · 3 Pauls merkwürdige Zahl · 4 Doppelt so lang · 5 Kreisbögen zwischen 19-Eck und 20-Eck · 6 Zahlen hintereinander schreiben |
| [2023/24](de/2023-24.tex) | 1 Vertauschte Ziffern |
| [2024/25](de/2024-25.tex) | 3 (2. Runde) Periodische Partner · 4 (2. Runde) Tangenten an einen Umkreis |
| [2025/26](de/2025-26.tex) | 1 Spielstein im Ring · 2 Winkel zwischen Winkelhalbierenden · 3 Sechs Billardkugeln · 4 Eine Länge im Halbkreis · 5 Ameisen an der Kreiskette · 6 27 Schüler auf dem Spielfeld |
| [2026/27](de/2026-27.tex) | 1 Schlangen aus Primzahlen · 2 So lang wie der Radius · 3 Mittelpunkte im Trapez · 6 Gefalteter Crêpe |
<!--/table-->

## Neue Aufgabe hinzufügen

```sh
python update.py new 2019-20 1 "Deutscher Titel" "English title"   # legt das Gerüst an
# TODOs in de/2019-20.tex und en/2019-20.tex ausfüllen
python update.py                                                   # aktualisiert den Rest
```

`update.py` prüft, ob beide Sprachversionen zusammenpassen, aktualisiert Anzahl, Jahre und
Inhaltstabellen und erzeugt beide PDFs neu. Aufgaben der zweiten Runde bekommen `--round 2`.

## PDFs selbst erzeugen

Benötigt wird eine TeX-Distribution mit deutschem Sprachpaket (z. B. TeX Live):

```sh
latexmk -pdf lwmb-loesungen-de.tex
latexmk -pdf lwmb-solutions-en.tex
```

## Aufbau

```
lwmb-loesungen-de.tex   Hauptdatei Deutsch
lwmb-solutions-en.tex   Hauptdatei Englisch
preamble.tex            gemeinsame Pakete, Farben und Umgebungen
generated.tex           automatisch erzeugt (Anzahl, Jahre, Dateiliste)
update.py               prüft und aktualisiert alles
de/, en/                Texte, eine Datei pro Jahrgang
figures/                Abbildungen, von beiden Versionen genutzt
```

Jede Abbildung gibt es nur einmal, eine Änderung wirkt sich also auf beide PDFs aus. Alle
Abbildungen sind in TikZ gezeichnet. Die wenigen Wörter darin wechseln über
`\lang{Deutsch}{Englisch}` mit der Dokumentsprache.

## Hinweis

Die Aufgabentexte stammen vom Landeswettbewerb Mathematik Bayern und sind zur
Nachvollziehbarkeit wiedergegeben. Die Lösungen sind meine eigenen und keine offiziellen
Musterlösungen. Die offiziellen Aufgabenblätter und Lösungsbeispiele stehen im
[Archiv des Wettbewerbs](https://lwmb.de/archiv/).
