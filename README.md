# Bavarian State Mathematics Competition: Selected Solutions

*[Deutsche Version](README.de.md)*

My solutions to <!--count-->56<!--/count--> problems of the
[Landeswettbewerb Mathematik Bayern](https://www.lwmb.de) (LWMB), the state mathematics
competition of Bavaria, from <!--first-->1998/99<!--/first--> to <!--last-->2026/27<!--/last-->. Typeset in LaTeX and available in two
languages with the same content:

- **[English PDF](lwmb-solutions-en.pdf)**
- **[German PDF](lwmb-loesungen-de.pdf)**

## Contents

Unless stated otherwise, the problems are from the first round.

<!--table-->
| Year | Problems |
|---|---|
| [1998/99](en/1998-99.tex) | 2 Signs in the Hundred Square · 3 Triangle in a Square · 4 Product of All Divisors · 6 A Sequence Containing 1001 |
| [1999/2000](en/1999-00.tex) | 6 The Numbers 19, 199, 1999, … |
| [2002/03](en/2002-03.tex) | 1 Square Numbers in a Row of Cards · 2 Two Circles, One Angle · 3 Diagonals in a Prism · 5 Star in a Square · 6 101 Balls in Two Bowls |
| [2005/06](en/2005-06.tex) | 1 Pieces of Paper · 5 Four Primes |
| [2006/07](en/2006-07.tex) | 1 A Row of Digits · 2 The Overlooked Angle · 3 Exactly Two Prime Divisors · 5 Gambler Tom |
| [2007/08](en/2007-08.tex) | 1 Coloured Cubes |
| [2008/09](en/2008-09.tex) | 1 Dividing a Quadrilateral · 2 Product of All Differences · 3 Wiping Out Numbers · 4 A Cube Made of Dice · 5 Difference of Two Squares |
| [2012/13](en/2012-13.tex) | 1 Three Numbers on the Board |
| [2013/14](en/2013-14.tex) | 1 Prime Sums in an Octagon · 2 Three Points on a Line? · 3 Addition with a Carry · 6 Divisibility by 288 |
| [2014/15](en/2014-15.tex) | 2 Framed Polygons · 3 Four Primes · 4 Triangle in the Coordinate System · 5 Plus or Minus |
| [2015/16](en/2015-16.tex) | 1 Paul's PIN · 2 An Angle at the Semicircle · 4 Intersection of Two Circles in a Square · 5 Three Bowls of Marbles |
| [2016/17](en/2016-17.tex) | 1 A Rectangle Made of Twelve Squares · 4 A Necklace of Beads · 5 Years and Powers of Two |
| [2019/20](en/2019-20.tex) | 2 Three Rods of Equal Length · 3 Paul's Curious Number · 4 Twice as Long · 5 Arcs Between a 19-gon and a 20-gon · 6 Writing Numbers One After the Other |
| [2023/24](en/2023-24.tex) | 1 Swapped Digits |
| [2024/25](en/2024-25.tex) | 3 (Round 2) Periodic Partners · 4 (Round 2) Tangents to a Circumcircle |
| [2025/26](en/2025-26.tex) | 1 Piece on a Ring · 2 An Angle between Angle Bisectors · 3 Six Billiard Balls · 4 A Length in the Semicircle · 5 Ants on a Chain of Discs · 6 27 Students on a Board |
| [2026/27](en/2026-27.tex) | 1 Snakes of Primes · 2 As Long as the Radius · 3 Midpoints in a Trapezium · 6 Folded Crêpe |
<!--/table-->

## Adding a problem

```sh
python update.py new 2019-20 1 "Deutscher Titel" "English title"   # creates the skeleton
# fill in the TODOs in de/2019-20.tex and en/2019-20.tex
python update.py                                                   # updates the rest
```

`update.py` checks that both language versions match, updates the number of problems, the
years and the tables of contents, and rebuilds both PDFs. Second-round problems get `--round 2`.

## Building the PDFs

You need a TeX distribution with German language support (e.g. TeX Live):

```sh
latexmk -pdf lwmb-solutions-en.tex
latexmk -pdf lwmb-loesungen-de.tex
```

## Structure

```
lwmb-solutions-en.tex   main file, English
lwmb-loesungen-de.tex   main file, German
preamble.tex            shared packages, colours and environments
generated.tex           generated automatically (count, years, file list)
update.py               checks and updates everything
en/, de/                text, one file per competition year
figures/                figures, used by both versions
```

Every figure exists only once, so a change shows up in both PDFs. All figures are drawn in
TikZ. The few words inside them switch with the document language via
`\lang{German}{English}`.

## Note

The problem statements were written by the Landeswettbewerb Mathematik Bayern. The German
version reproduces them, the English version contains an unofficial translation. The
solutions are my own and not official model solutions. The official problem sheets and
solutions are in the [competition archive](https://lwmb.de/archiv/) (in German).
