# Egyenletrendszerek

## #1

Vegyük ezt az egyenletrendszert:

$$
3x + 2y = 13
$$
$$
-5x + 2y = -11
$$

próbáljuk kiejteni (eliminálni) valamelyik változót. Észrevesszük, hogy az
$y$ együtthatói megegyeznek. Pl vonjuk ki az elsőből a másodikat:

$$
(3x + 2z) - (-5x + 2y) = 13 - (-11)
$$

amit kiszámolva

$$
8x = 24
$$

amiből

$$
x = 3
$$

Az elsőbe visszapakolva

$$
3 \cdot 3 + 2y = 13
$$

így

$$
2y = 4
$$

ahonnan

$$
y = 2
$$

Itt azért volt könnyű dolgunk, mert találtunk egy ismeretlent, aminek ugyanaz az együtthatója
mindkét egyenletben.


## #2

Kicsit bonyolultabb:

$$
3x + 6y = 21
$$
$$
-5x + 2y = -11
$$

Keresünk olyan ismeretlent, aminek esetleg véletlen ugyanaz az együtthatója.

- Nincs. Francba.

De jé, a $6y$ az pont háromszorosa a $2y$-nak. Hát akkor esetleg vonjuk ki
a második egyenlet háromszorosát az elsőből, mert akkor a második egyenlet
$2 \cdot 2y = 4y$ pont ki fogja ejteni az $y$-t:


$$
(3x + 6y) - 3(-5x + 2y) = 21 - 3(-11)
$$

amit kiszámolva

$$
18x = 54
$$

amiből

$$
x = 3
$$

Innen már lehet $y$-t is számolni, de kit érdekel most haladjunk.

De előtte figyeljük meg a trükköt:

- Ha van olyan ismeretlen, aminek véletlen ugyanaz az együtthatója mindkét
  egyenletban, azt ejtjük ki.

- Ha van olyan ismeretlen, aminek a két együtthatója egymás többszörösei
  (mint most a 6 többszöröse a 2-nek), akkor a hányadossal szorozzuk
  az egyik egyenletet (mint most $\frac{6}{2}=3$-mal szoroztunk), és akkor
  már az újabb egyenletben ugyanaz az együttható, innen már sima téma. 

## #3 (egyik házi)

Kicsit még bonyolultabb:

$$
3(2x + 5y) - 4(3x + 2y) = -64
$$
$$
5(y - 3x) + 4(x - 5y) = -6
$$

Ez kicsit kacifántos, bontsuk már ki:

$$
6x + 15y -12x - 8y = -64
$$
$$
5y - 15x + 4x - 20y = -6
$$

ami kiszámolva

$$
-6x + 7y = -64
$$
$$
-11x - 15y = -6
$$

Most nézhetjük az együtthatókat:

- egyező együtthatók nincsenek,

- és olyan se, ami egymás többszöröse lenne.

Ó, jaj, most mi legyen?

Most azt csináljuk, hogy _mindkét_ egyenletet
megszorozzuk egy-egy alkalmas számmal - nemcsak az egyiket -,
úgy, hogy az egyik ismeretlennek végül ugyanolyan együtthatója legyen,
és akkor tudunk eliminálni.

Azaz legkisebb közös többszöröst kell keresni.

- A 6 és 11 relatív prímek, legkisebb közös többszörösük a $6 \cdot 11=66$,

- a 7 és 15 ugyancsak relatív prímek, legkisebb közös többszörösük $7 \cdot 15 = 105$.

Válasszuk a kisebbet: 66.

Ez kicsit olyan, amikor a $\frac{1}{6} + \frac{1}{11}=\frac{11}{66} + \frac{6}{66}=\frac{17}{66}$-ot
amikor számoljuk, ugyanúgy legkisebb közös többszöröst választjuk, és mindkettő törtet a
megfelelő számmal szorozzuk, hogy közös nevezőre hozzuk őket.

Itt is, "közös együtthatóra" hozzuk a két egyenletet.

$$
11(-6x + 7y) - 6(-11x - 15y) = 11(-64) - 6(-6)
$$

ami kibontva

$$
-66x +77y + 66x + 90y = -704 + 36
$$

kiszámolva

$$
167y = -668
$$

és szerencsénk van, 167 pont osztója 668-nak: 4.

$$
y=-4
$$

Most én a 

$$
-6x + 7y = -64
$$

-be helyettesítek be:

$$
-6x + 7 \cdot (-4) = -64
$$

a szorzat -28, így

$$
-6x = -36
$$

amiből

$$
x = 6
$$