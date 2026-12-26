# Másodfokú egyenletek megoldása

A _másodfokú_ egyenlet általános alakja:

$$
ax^2 + bx + c = 0
$$

ahol $a \ne 0$ - mert különben akkor nem is lenne másodfokú -, de $b$ és 
$c$ lehet 0. Például

- $3x^2 + 2x + 1 = 0$,

- $3x^2 + 1 = 0$,

- $3x^2 + 2x = 0$,

mind-mind másodfokú egyenletek. Azért másodfokúnak hívjuk, mert
az $x$ legnagyobb kitevőjű hatványa a 2 ($x^2$).

## 1. Ismétlés: Elsőfokú egyenlet

Emlékeztetőül az _elsőfokú_ egyenlet általános alakja:

$$
ax + b = 0
$$

ahol persze az $a \ne 0$, de $c$ lehet 0. Itt azért hívjuk elsőfokű
egyenletnek, mert az $x$ legmagasabb kitevőjű hatványa az 1 ($x = x^1$). 
Hívják _lineáris_ egyenletnek, mert az $ax + b$ függvény grafikonja
egy egyenes.

Ezt az egyenletet megoldhatjuk $x$-re:

\begin{align}
ax & = -b \\
x & = \frac{-b}{a} = -\frac{b}{a}
\end{align}

Ez azért jó, mert nem kell mindig megoldani egy konkrét egyenletet, pl a

$$
6x + 3 = 0
$$

egyenlet együtthatóit csak belepakoljuk a megoldó képletbe
($a = b, b = 3$), amiből megkapjuk, hogy $x = -\frac{3}{6} = -\frac 1 2$.

Nézd meg a $f(x) = 6x + 3$ függvény grafikonját (Figure 1).

![lineáris egyenlet](./masodfoku-01-linear.svg)

>> A megoldás mellesleg _saccolható_ a grafikonból is: ahol a függvény grafikonja
>> metszi az $x$-tengelyt, ott igaz, hogy $f(x) = 0$, azaz
>> 6x + 3.

Létezik esetleg a másodfokú egyenletnek is valami hasonló mágikus 
megoldó képlete, amibe csak belepakolásszuk rendre az $a$, $b$, és
$c$ együtthatókat, és már meg is van az eredmény?

Igen, van:

### 1.1. Másodfokú egyenlet megoldó képlete

Az $ax^2 + bx + c = 0 (a \ne 0)$ alakú másodfokú
egyenlet megoldóképlete:

$$
x_{1, 2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a},
$$

ahol a $b^2 - 4ac$ mennyiséget _diszkrimináns_ -nak hívunk, mert ez
határozza meg, hány gyöke van a másodfokú egyenletnek:

- ha negatív, a másodfokű egyenletnek nincs valós gyöke

- ha 0, akkor egyetlen gyöke van,

- ha pozitív, akkor kettő gyöke van.

Sajnos ez így szinte megjegyezhetetlen, úgyhogy alább kifejlesztünk
hozzá egy kis intuíciót, illetve le is vezetjük. Ha értjük, honnan
jön, akkor van esélyünk megjegyezni, meg használni, helyesen.

### 1.2. Egyszerűbb alakú másodfokú egyenletek

Van egy pár, egyszerűbb másodfokú egyenlet, amit könnyűszerrel oldunk meg.
Például $ax^2 + bx = 0$:

\begin{align}
ax^2 + bx & = 0 \\
x(ax + b) & = 0
\end{align}

ahol azt mondjuk, hogy egy szorzat akkor és csak akkor nulla,
ha legalább egyik tényezője nulla (ha $uv = 0 \rightarrow u = 0$
vagy $v = 0$). Azaz kettő megoldás van: $x$ vagy 0, vagy
a második tényező nulla, azaz $ax + b = 0$, amiből a másik
megoldás $-\frac{b}{a}$ (mire nem jó egy lineáris egyenlet
megoldó képlet?), azaz $x_{1,2} = 0, -\frac{b}{a}$

Vagy például egy másik alakot, a $x^2 - c = 0$
oldjuk meg az $a^2 - b^2 = (a + b)(a - b)$
azonosságot fejben tartva:

\begin{align}
x^2 - c & = 0 \\
(x + \sqrt{c})(x - \sqrt{c}) & = 0, (c \ge 0)
\end{align}

és itt megint arra gondolunk, hogy egy
szorzat akkor és csak akkor nulla, ha legalább egyik
tényezője nulla. Ebben a speciális esetben a két megoldás
$x_{1,2} = \pm \sqrt{c}$.

Vagy legvégül $x^2 + 2bx + b^2 = 0$ alakot az
$(a + b)^2 = a^2 + 2ab + b^2$ azonosságot fejben tartva oldjuk meg:

\begin{align}
x^2 + 2bx + b^2 = 0 \\
(x + b)^2 = 0
\end{align}

és itt megint arra gondolunk, hogy ha $uv = 0$
akkor vagy $u = 0$ vagy $u = 0$. De most a két
tényező pont ugyanaz, és csak az $x + b = 0$
egyenletet kell megoldani, amiből $x = -b$, és
csak egy gyöke van az egyenletnek.

>> Mellesleg a $(x + b)^2 = 0$ alakot teljes négyzet
>> alaknak hívjuk, mert a baloldalon csak egy kifejezés
>> ($x + b$) négyzete áll. Igazából ez fontos lesz lentebb.

## 2. Ismétlés: függvények transzformációja

Hogy jobban átérezzük, megérezzük a másodfokú egyenleteket,
megoldásukat, és a parabola alakú grafikonjaikkal jobban
megismerkedjünk, előtte függvénytranszformációsdit ismétlünk.

### 2.1. Eltolás az _x_-tengely mentén

Vegyük a $f(x) = x^2$ függvény grafikonját, ami parabola,
és toljuk el az $x$-tengely mentén (horizontálisan) _jobbra_,
kettővel, legyen ez a $g(x)$ függvény. Mi lesz ennek a
függvénynek a képlete? A trükk az, hogy az $x$-ből vonjunk
ki 2-őt, még mielőtt _bármi_ számolás a függvény
képlete szerint, mert akkor minden értéket 2-vel _később_
vesz fel, így kapjuk $g(x) = (x-2)^2$, nézd a Figure 2 ábrát.

![Eltolás: _x_-tengely](./masodfoku-02-xform-horz.svg)

>> Apropó, honnan is olvasható le egy grafikonról pl a
>> $x^2 = 0$ egyenlet megoldása? Hát a $f(x) = x^2$ függvény
>> grafikonját nézve azokat a pontokat kell keresni, ahol az
>> $f(x) = 0$, azaz azok a pontok amik az $x$-tengelyt
>> metszik vagy érintik.
>>
>> Az $f(x)$ esetében ez az $x=0$ pontban van. Az
>> $g(x)$ esetében ez a $x=2$ pontban van.
>>
>> A $g(x)$ - és hát a $f(x)$ is - _teljes négyzet_
>> alakban vannak. Az ilyen parabolák egyetlen
>> pontban érintik az $x$-tengelyt. Ha most standard alakra hozzuk
>> $g(x)$-et, akkor $x^2 - 4x + 4$ lesz.

Ha az $x$-tengely mentén balra akarjuk tolni, akkor
az $x$-hez hozzá kell adni. Például, ha 3-al akarom
balra tolni, akkor $h(x) = (x+3)^2$ lesz függvény.

### 2.2. Eltolás az _y_-tengely mentén

Mi van, ha egy függvényt az $y$-tengely mentén akarom
eltolni valamilyen irányba? Igazából ez még egyszerűbb,
mint az előző eset, az adott értéket hozzá kell adni
a függvény értékéhez, _miután_ minden más számolás megtörténne.

A kettővel felfelé tolt függvény képlete tehát
$g(x) = f(x) + 2 = x^2 + 2$ lesz (Figure 3 ábra).

![Eltolás: _y_-tengely](./masodfoku-03-xform-vert.svg)

Vagy, eggyel lefelé tolva: $h(x) = x^2 - 1$.

>> Hasonlóképpen itt is leolvashatjuk a megfelelő másodfokú egyenletek
>> _gyökeit_ a függvények grafikonjaiból. (Apropó, egy _egyenlet gyöke_
>> ez más néven az egyenlet megoldása.)
>>
>> - Az $x^2 = 0$ egyenletnek egy gyöke van, mivel a hozzá tartozó
>>   $f(x)$ függvény grafikonja egyetlen pontban metszi (érinti) az $x$-tengelyt.
>>
>> - Az $x^2 + 2 = 0$ egyenletnek nincs gyöke, mivel a hozzá tartozó
>>   $g(x)$ függvény grafikonja nem metszi sehol az $x$-tengelyt.
>>
>> - Végül az $x^2 -1 = 0$ egyenletnek kettő gyöke van, mivel a
>>   hozzá tartozó $h(x)$ függvény grafikonja kettő pontban is metszi
>>   az $x$-tengelyt: $x_{1,2} = -1, 1$.

### 2.3. Nyújtás az _y_-tengely mentén

Hogy hogyan is működik egy függvény grafikonjának a nyújtása
részletesen, most vegyünk egy standard alakú parabolát, amit eltoltunk
a $(1, -1)$ pontba, azaz legyen a kezdő parabolánk a $f(x) = (x-1)^2 - 1$
függvény grafikonja. Ennek a grafikonnak az $y$-tengely szerinti
kétszeres nyújtása nem más, mint a teljes függvényértéket
megszorozzuk 2-vel:

$$
g(x) = 2f(x) = 2\big((x-1)^2 - 1\big) = 2(x-1)^2 - 2
$$

azaz $g(x) = 2(x-1)^2 - 2$.

![Nyújtás: _y_-tengely](./masodfoku-04-xform-scale.svg)

Érdemes megfigyelni a Figure 4 ábrán, hogy mik a tulajdonságai az efféle a nyújtásnak:

- A két parabola, $f(x)$ és $g(x)$ függvények grafikonjai _ugyanazon_
  a helyen metszik az $x$-tengelyt.

  - Ez igazából nem meglepő. Ha a függvényt valami szorzat alakban
    képzeljük el, pl $f(x) = (x + a)(x + b)$, akkor egy másik
    függvény, az elsőnek $c$ konstans-szorosa, $g(x) = cf(x) = c(x + a)(x + b)$,
    akkor várható, hogy a $(x + a)(x + b) = 0$ egyenlet és a
    $c(x + a)(x + b) = 0$ egyenlet egészen pontosan ugyanazoknál
    az $x$ értékeknél lesz 0, ha egyáltalán létezik efféle $x$.

- A $g(x)$ pontjai 2-szer olyan távol vannak az $x$-tengelytől
  mint a $f(x)$ pontjai, alul és felül is. Persze, hiszen $g(x) = 2f(x)$.
  A parabola alakja megváltozik.

  - És a parabola "csúcsa" is kétszer olyan messze került az
    $x$-tengelytől. Az eltolásoknál a parabola csúcsát
    toltuk el, de itt, az $x$-tengely metszéspontjait helyben
    tartva - ha léteznek - nyújtunk.

Lehet a parabolát töpöríteni, meg $x$-tengelyre tükrözni is, pl

$$
h(x) = -\frac{1}{2}h(x) = -\frac{1}{2}\big((x-1)^2 - 1\big) = -\frac{1}{2}(x-1)^2 + \frac{1}{2}
$$

azaz $h(x) = -\frac{1}{2}(x-1)^2 + \frac{1}{2}$.

>> Lehet egy függvény grafikonját az $x$-tengely mentén is nyújtani
>> vagy töpöríteni, de ez a továbbiak szempontjából nem annyira izgalmas.

### 2.4. Kis tologatás (teljes négyzetté alakítás)

Most, hogy tudunk parabolákat tologatni _elméletileg_, gyakorlatban is
nézzünk példát.

Toljuk el az $f(x) = x^2$ grafikonja csúcsát a $(-2, -1)$ pontba,
majd nyújtsuk meg a kétszeresére.

- Horizontális eltolás, 2-vel balra: $g(x) = (x + 2)^2$, teljes négyzet
  alakban van, azaz egyetlen pontban érinti a parabola
  az $x$-tengelyt, a $(-2, 0)$ pontban.

- Vertikális eltolás, 1-el le: $h(x) = (x + 2)^2 - 1$, ekkor mär kettő helyen
  metszi az $x$-tengelyt, az $x_{1,2} = -3, -1$ helyeken.

- Nyújtás: $i(x) = 2\big((x+2)^2 - 1\big)$, ekkor
  a parabola $x$-tengelyt ugyanott metszi, mint a
  $h(4)$ parabolája, de a csúcsa igazából a $(-2, -2)$ pontba nyúlik.


Nézd a Figure 5 ábrát.

![Gyakorlás](./masodfoku-05-complete-sqr.svg)

A $h(x) = 2\big((x+2)^2 - 1\big)$ alak gyakorlatilag
instrukciókat ad, amiket vakon követve ábrázolni tudjuk a $h(x)$ grafikonját:

- $(x+2) \rightarrow$ told el balra 2-ővel

- $(x+2)^2 \rightarrow$ ez egy parabola lesz, ami csúcsa a $(-2, 0)$ pontban van

- $(x+2)^2 -1 \rightarrow$ told le 1-gyel, a parabola csúcsa a $(-2, -1)$

- $2\big((x+2)^2 - 1\big) \rightarrow$ nyújtsd meg 2-szeresére! Az $x$-tengelyt
  ugyanott metszi, de a csúcsa a már a $(-2, -2)$ pontban lesz, és karcsúbb
  lesz a parabolánk.

Általában is, egy $f(x) = u\big( (x+v)^2 + w \big)$ alakból könnyen tudunk
grafikont rajzolni: először $v$-vel told balra, utána $w$-vel fel, ha esetleg
ekkor metszi az $x$-tengelyt, azt jelöld be, majd nyújtsd meg $u$-val.

Most hozzuk a végleges, $h(x) = 0$ egyenlet alakot a standard $ax^2 + bx + c = 0$
alakra!

\begin{align}
2\big((x+2)^2 - 1\big) & = 0 \\
2(x + 2)^2 - 2 & = 0 \\
2(x^2 + 4x + 4) - 2 & = 0 \\
2x^2 + 8x + 8 - 2 & = 0 \\
2x^2 + 8x + 6 & = 0
\end{align}

A gond ezzel a $h(x) = 2x^2 + 8x + 6$ alakkal az, hogy ebből nem látszik,
hogyan ábrázoljuk. Ha valaki ezt az alakot mutatná nekünk, képesek lennénk
a jól ábrázolható, eredeti, $2\big((x+2)^2 - 1\big)$, alakot kiokoskodni?

Lépdeljünk visszafelé!

- Kezdő forma: $h(x) = 2x^2 + 8x + 6$.

- Ha az $ax^2 + bx + x$ alakban az $a \ne 1$, akkor ez az $a$ nyújtás,
  _hámozzuk_ le: $h(x) = 2(x^2 + 4x + 3)$.

- Most, ami belül maradt ($x^2 + 4x + 3$) poén lenne, ha abban a $(x+v)^2 + w$
  alakban lenne. Ami lépés most jön, annak van neve: _teljes négyzetté alakítás_
  (_completing the square_). Kis gyakorlat kell hozzá.
  
  - Ehhez a $4x$-et nézzük nagyon, és arra gondolunk, hogy
    $4 = 2 \cdot 2x$. Azaz $(a + b)^2 = a^2 + 2ab + b^2$ alapján,
    ha $(x + 2)$-t emelnénk négyzetre, akkor mind a $x^2$, mind
    a $4x$ jönne, hiszen $(x+2)^2 = x^2 + 4x + 4$.
  
  - A gond itt az, hogy $(x + 2)^2$ az $4$-el több, mint $x^2 + 4$, amit
    mi igazából akarunk. Nem baj, majd levonjuk:
    $x^2 + 4x = x^2 + 4x + 0 = x^2 + 4x + (4 - 4) = (x^2 + 4x + 4) - 4  = (x + 2)^2 - 4$.

  - Azt kapjuk minösszesen, hogy $h(x) = 2\big((x + 2)^2 - 4 + 3\big)$,

  - Amit kicsinosítunk: $h(x) = 2\big((x + 2)^2 - 1\big)$

- Jé, $h(x) = 2\big((x + 2)^2 - 1\big)$ már pont a $u\big( (x+v)^2 + w \big)$
  alakban van, innen olvashatóak az ábrázolási instrukciók: 2-vel told balra,
  utána 1-e le (itt mär lehet okoskodni, hol metszi az $x$-tengelyt), és
  nyújtsuk 2-vel!

## 3. Megoldó képlet levezetése

Az előző 2.4. pontban _gyakorlatilag_ egy grafikus megoldást dolgoztunk
ki a másodfokú egyenletek megoldására, hiszen a _teljes négyzetté alakítás_
trükkel egy olyan alakba tudunk kifejezni egy $ax^2 + bx + x$ standard
alakot, ami instrukciókat ad az ábrázoláshoz, és onnan már az $x$-tengelyt
metsző pontok kiokoskodása elég könnyen megy.

A fenti pontot meg tudjuk csinálni esetleg az általános $ax^2 + bx + x$
alakra is? És esetleg meg tudjuk azt csinálni, hogy ne is kelljen grafikont
rajzolni, hanem csak a fent gyakoroltak alapján tudjunk egyből gyököket számolni?

| példa | általános |
| --- | --- |
| $2x^2 + 8x + 6 = 0$ | $ax^2 + bx + c = 0$ |
|   |   |
| 2-vel osztunk: | mivel $a \ne 0$, osztunk $a$-val: |
|   |   |
| $x^2 + 4x + 3 = 0$ | $x^2 + \frac{b}{a}x + \frac{c}{a} = 0$ |
|   |   |
| $4x = 2 \cdot 2x$, és $2^2 = 4$ | $\frac{b}{a}x = 2 \cdot \frac{b}{2a}x$, és $\big(\frac{b}{2a}\big)^2 = \frac{b^2}{4a^2}$  |
|   |   |
| $x^2 + 4x + (4 - 4) + 3= 0$ | $x^2 + \frac{b}{a}x + \big(\frac{b^2}{4a^2} - \frac{b^2}{4a^2}\big) + \frac{c}{a} = 0$ |
|   |   |
| | teljes négyetté alakítunk: |
|   |   |
| $(x + 2)^2 - 4 + 3 = 0$ | $(x + \frac{b}{2a})^2 - \frac{b^2}{4a^2} + \frac{c}{a} = 0$ |
|   |   |
| | csinosítunk: |
|   |   |
| $(x + 2)^2 - 1 = 0$ | $(x + \frac{b}{2a})^2 - \frac{b^2 - 4ac}{4a^2} = 0$ |
|   |   |
| | diszkrimináns: $b^2 - 4ac \ge 0$? |
|   |   |
| $(x + 2)^2 - 1^2 = 0$ | $(x + \frac{b}{2a})^2 - \sqrt{ \frac{b^2 - 4ac}{4a^2} }^2= 0$ |
|   |   |
| (ugyanaz) |  $\bigg( (x + \frac{b}{2a}) + \sqrt{ \frac{b^2 - 4ac}{4a^2} } \bigg)\bigg( (x + \frac{b}{2a}) - \sqrt{ \frac{b^2 - 4ac}{4a^2} } \bigg)$ |
|   |   |
|   | a nevezőben: $\sqrt{4a^2} = 2a$ |
|   |   |
| $\big( (x+2) - 1 \big)\big( (x+2) + 1 \big)$ | $\bigg( (x + \frac{b}{2a}) + \frac{\sqrt{b^2 - 4ac}}{2a} \bigg)\bigg( (x + \frac{b}{2a}) - \frac{\sqrt{b^2 - 4ac}}{2a} \bigg)$ |
|   |   |
| $(x + 1)(x + 3) = 0$ | $\bigg( x + \frac{b + \sqrt{b^2 - 4ac}}{2a} \bigg)\bigg( x + \frac{b - \sqrt{b^2 - 4ac}}{2a} \bigg)= 0$ |
|   |   |
| | ha $ab = 0$ akkor $a = 0$, vagy $b = 0$ |
|   |   |
| $x_{1, 2} = -3, -1$ | $x_{1, 2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ |

Próbáljuk ki a vadiúj képletünket! A $2x^2 + 8x + 6 = 0$ egyenlet gyökeit tudjuk (-3, -1), de
kiköpi-e ez a képlet?

\begin{align}
x_{1, 2} & = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}, (a = 2, b = 8, c = 6) \\
& = \frac{-8 \pm \sqrt{8^2 - 4 \cdot 2 \cdot 6 }}{2 \cdot 2} \\
& = \frac{-8 \pm \sqrt{64 - 48 }}{4} \\
& = \frac{-8 \pm \sqrt{16}}{4} \\
& = \frac{-8 \pm 4}{4} \\
& = \frac{-12}{4}, \frac{-4}{4} \\
& = -3, -1.
\end{align}

Jéj.