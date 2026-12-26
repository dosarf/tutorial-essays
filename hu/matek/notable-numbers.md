# Fontos számok, összefüggések

Gyakorlati feladatmegoldásnál _nagyon_ hasznos,
ha bizonyos számokat _fejből_ tudunk. Nemcsak azért
mert akkor nem kell kiszámolni valamit, hanem azért is,
mert egy számot (vagy számpárt, vagy számhármast)
_felismerve_ ötletet kaphatunk arra, hogy miféle
megoldása lehet egy adott feladatnak.

## Négyzetszámok

1-től 20-ig:

| $n$ | $n^2$ | | $n$ | $n^2$ |
| --- | --- | --- | --- | --- |
| 1 | 1 | | 11 | 121 |
| 2 | 4 | | 12 | 144 |
| 3 | 9 | | 13 | 169 |
| 4 | 16 | | 14 | 196 |
| 5 | 25 | | 15 | 225 |
| 6 | 36 | | 16 | 258 |
| 7 | 49 | | 17 | 289 |
| 8 | 64 | | 18 | 324 |
| 9 | 91 | | 19 | 361 |
| 10 | 100 | | 20 | 400 |


## Prímtényezőkre bontás

### Prímszámok

_Definíció_: Azok az 1-nél nagyobb egész számok, amelyeknek
csak kettő osztójuk van (önmaguk és 1), azokat prímszámoknak
hívjuk.

### 20 alatti prímszámok: 2, 3, 5, 7, 11, 13, 17, 19

- Az 1 _nem_ prímszám!

### Prímtényezős szorzat alak

Egy $n$ pozitív egész szám prímtényezős szorzat alakja az a
$n = p_1^{e_1} \cdot p_2^{e_2} \cdot ... \cdot p_k^{e_k}$ szorzat alakot
jelenti, ahol $p_1, p_2, .., p_k$ mind prímszám  -- lehetőleg növekvő
sorrendben -- és $e_1, e_2, .., e_k$ pozitív egész kitevők. Például

$$
140 = 2^2 \cdot 5 \cdot 7
$$

### Oszthatósági szabályok

| szám | szabály |
| --- | --- |
| 2 | Ha az utolsó számjegy páros: nn0, nn2, nn4, nn6, nn7 |
| 3 | Ha a szám jegyeinek az összege osztható 3-al |
| 4 | Ha az utolsó két számjegy osztható 4-el: nn00, nn04, .., n40, .., n96 |
| 5 | Ha az utolsó számjegy osztható 5-el: nn0, nn5 |
| 6 | Ha osztható 2-vel is és 3-al is |
| 8 | Ha az utolsó három számjegy osztható 8-al: nn000, nn008, .., nn992 |
| 9 | Ha a szám jegyeinek ay összege osztható 9-el |
| 10 | Ha a szám utolsó jegye 0 |

Ha egy szám -- pl 121 -- nem oszhtató pl 3-vel (mert $1+2+1 = 4$ nem oszhtató
3-al), akkor 3 többszöröseivel sem osztható, azaz 6-al, 9-el, 12-vel, ...
sem osztható. Emiatt mindig csak prímszámokkal próbálunk osztani egy számot,
amikor prímtényezőire akarjuk bontani.

Másrészt, ha $n$-et akarjuk prímtényezőire akarjuk bontani, akkor
legfeljebb $\sqrt{n}$-ig kell próbálgatni.

>> Mert tegyük fel, hogy $b$ _valódi_ osztója $n$-nek (azaz $b \ne n$),
>> és $b > \sqrt{n}$. Azaz kell egy olyan $a \ne 1$ számnak,
>> hogy $ab = n$. De mivel $b > \sqrt{n}$, így $a < \sqrt{n}$, mert ha különben
>> két, $\sqrt{n}$-nél nagyobb szám szorzata nagyobb lenne $n$-nél.
>> De ha már $b$-nél tartunk a probálkozásainkban, akkor már $a$-t is meg
>> kellett volna korábban találnunk.


#### Pl 373 prímtényezős felbontása:

Kezdjünk 2-től kezdve prímszámokkal oszthatóságot tesztelni:

- 2: nem osztható, mert az utolsó számjegy nem osztható 2-vel
  - tehát ezekkel sem: 4, 6, 8, 10, ...
- 3: nem osztható, mivel $3 + 7 + 3 = 13$, ami nem oszhtató 3-al
  - tehát ezekkel sem osztható: 6, 9, 12, 15, 18, ...
- 5: nem osztható, mert az utolsó számjegy nem osztható 5-el
  - tehát ezekkel sem osztható: 10, 15, ...
- 7: legegyszerűbb meegpróbálni elosztani
  - de gondoljuk arra, hogy $5 \cdot 7 = 35$, tehát 350 osztható 7-el
  - akkor már csak a $373 - 350 = 23$-at kell nézni, ami nem osztható 7-el
  - azaz 373 sem osztható 7-el
- 11, 13, 17, 19: legegyszerűbb megpróbálni elosztani
  - egyikkel sem osztható

És ezen a ponton meg is állunk, mivel $361 < 373 < 400$, azaz
$19^2 < 373 < 20^2$, és 20 már nem is prímszám. Ha eddig nem találtunk
prím osztóját 373-nek, ezután sem fogunk. Tehát 373 prímszám.


#### Pl 420 prímtényezős felbontása:

- 2: 420 páros, sőt, 20-ra végződik, azaz még 4-el is osztható lesz.
  - osszuk el: $4 = 4 \cdot 105$
- Most 105-at nézzük
  - megint 2: páratlan, nem osztható 105 2-vel
  - 3: számjegyeinek összege $1+0+5=6$, osztható 3-mal
    - osszuk el: $105 = 3 \cdot 35$
- Most 35-öt nézzük
  - szorzótábla: $35 = 5 \cdot 7$

Azaz $420 = 4 \cdot 3 \cdot 5 \cdot 7 = 2^2 \cdot 3 \cdot 5 \cdot 7$.

## PI

$\pi = 3.1415...$, irracionális, azaz végtelen, nem periódikus tizedes tört.

## Pitagoraszi számhármasok

Olyan $(a, b, c)$ pozitív egész számokból álló hármasok, amikre igaz, hogy
$a^2 + b^2 = c^2$. Ha ilyen oldalakból szerkesztünk háromszöget, akkor
derékszögű lesz, Pitagorasz tétele alapján.

A legkisebb, legegyszerűbb számhármas a (3, 4, 5), mert
$3^2 + 4^2 = 5^2$, hiszen $9 + 16 = 25$.

- Ilyen számhármasokból _végtelen_ sok van.

- Ha egy $(a, b, c)$ hármas egy Pitagoraszi számhármas, akkor
  $(ka, kb, kc)$ ($k$ pozitív egész szám) is az lesz. Pl
  (6, 8, 10) is Pitagoraszi számhármas.

Érdemes nagyjából emlékezni a 20 alatt Pitagoraszi-számhármasokra:

| $a$ | $b$ | $c$ | megjegyzés |
| --- | --- | --- | --- |
| 3	| 4	| 5 |  |
| 6	| 8	| 10 | a (3, 4, 5) 2-szerese |
| 5	| 12	| 13 |  |
| 9	| 12	| 15 | a (3, 4, 5) 3-szorosa |
| 8	| 15	| 17 |  |
| 12 | 16	| 20 | a (3, 4, 5) 4-szerese |


## 100 / n

Érdemes megjegyezni a $\frac{100}{n}$ kábé értékét
$n < 10$ esetére.

| $n$ | $\frac{100}{n}$ | szorzat |
| --- | --- | --- |
| 2 | 50 | $2 \cdot 50 = 100$ |
| 3 | ~33 | $3 \cdot 33 = 99$ |
| 4 | 25 | $4 \cdot 25 = 100$ |
| 5 | 20 | $5 \cdot 20 = 100$ |
| 6 | ~17 | $6 \cdot 17 = 102$ |
| 7 | ~14 | $7 \cdot 14 = 98$ |
| 8 | 12,5 | $8 \cdot 12,5 = 100$ |
| 9 | ~11 | $9 \cdot 11 = 99$ |

Például a táblázat alapján 
gyorsan fejben meg lehet becsülni, hogy
$\frac{2}{7} \approx 2 \cdot 0,14 = 0,28$.

## Gyök kettő

$\sqrt{2} \approx 1,4142$, ennyi egy 1 (egység) méretű négyzet
átlójának a hossza.

## Főbb szögek szinuszai

| $\alpha$ | $\sin \alpha$ | $\sin \alpha$ (M) | $\sin \alpha$ |
| --- | --- | --- | --- |
|   |   |
| 0° | 0 | $\frac{\sqrt{0}}{2}$ | 0 |
|   |   |
| 30° | $\frac{1}{2}$ | $\frac{\sqrt{1}}{2}$ | 0.5 |
|   |   |
| 45° | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{2}}{2}$ | ~0.71 |
|   |   |
| 60° | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{3}}{2}$ | ~0.87 |
|   |   |
| 90° | 1 | $\frac{\sqrt{4}}{2}$ | 1 |
|   |   |


A harmadik oszlop jól memorizálható, mert csak elszámolunk - ha fura módon
is - 0-tól 4-ig. De érdemes a 45° és 60° szinuszait kettő tizedes jegyig
megjegyezni, felismerni.

