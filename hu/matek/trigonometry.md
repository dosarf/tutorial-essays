# Trigonometria

## Egyszerű sin, cos

A szinusz, koszinusz egyszerű definiciója (Figure 1, bal oldal):

- Egy $\alpha$ (< 90°) szög szinusza a derékszögű háromszögben
  az $\alpha$ szöggel szembeni befogó és az átfogó aránya,
  $\sin(\alpha) = \frac{a}{c}$,

- és a $\alpha$ (< 90°) szög koszinusza a derékszögű háromszögben
  az $\alpha$ szöggel szomszédos befogó és az átfogó aránya,
  $\cos(\alpha) = \frac{b}{c}$,

>> Bármely két derékszögű háromszög, aminek egy másik szöge megegyezik
>> (itt $\alpha$), a harmadik szögében is meg fog egyezni, hiszen egy
>> háromszög belső szögeinek összege mindig 180°. Két efféle,
>> _hasonló_ háromszög egymásnak megfelelő oldalainakk aránya
>>  is _állandó_: $\frac{a}{c} = \frac{a'}{c'}$ illetve
>> $\frac{b}{c} = \frac{b'}{c'}$  (Figure 1, jobb felül). Emiatt van
>> értelme szinuszról beszélni egyáltalán: ha egy
>> derékszögű háromszög egy másik szöge $\alpha$, akkor a $\frac{a}{c}$
>> mennyiség mindig ugyanakkora lesz _a háromszög méretétől függetlenül_,
>> és ezt az állandó arányt neveztük el $\sin(\alpha)$-nak. Ugyanez érvényes
>> a koszinuszra is.

Ha a derékszögű háromszög átlója _egység_ hosszú, akkor az
$\alpha$ szöggel szembeni befogó hossza $\sin(\alpha)$,
illetve a szomszédos befogó hossza $\cos(\alpha)$ (Figure 1, jobb alul).

![Egyszerű cos, sin](./trigonometry-02-sincos-simpler.svg)

A szögfüggvények elsődleges haszna az, hogy derékszögű háromszögek
oldalait ezek után tudjuk számolni a szögeiből. Mivel egy szög
belső szögeinek az összege 180°, és derékszögű háromszögek esetében
ezek közül egy 90°, ezért ha egyetlen másik szögét ismerjük, akkor
mindhárom szögét ismerjük. A szögfüggvények a befogók és az
átló arányát határozzák meg a szögek függvényében. Pl legegyszerűbb
a $\sin$ függvényre egy táblázatként gondolni:

| $\alpha$ | sin($\alpha$) |
| --- | --- | 
| 0° | 0 |
| 1° | 0.017452 |
| 2° | 0.034899 |
| ... | ... |
| 89° | 0.999847 |
| 90° | 1 |

mint ahogy régen így is publikálták.

Ha a szögein kívül egyetlen oldalát is ismerjük a derékszögű
háromszögnek, akkor _mindhárom_ oldalát ki tudjuk számolni.

Például a Figure 1 baloldali ábrán képzeljük el, hogy $\alpha$
szögön kívül ismerjük az átló hosszát ($c$), és ki akarjuk
találni az $\alpha$ szöggel szemközti oldal hosszát ($a$).

\begin{align}
\sin \alpha & = \frac{a}{c} \\
a & = c \sin \alpha
\end{align}

## Hány táblázat kell a sin, cos föggvényekhez?

Egyetlen táblázat elég, pl a szinusz.

Ez azért
van, mert ha $\alpha$ és $\beta$ egy derékszögű háromszög két
(nem derékszögű) szöge, akkor azok összege 90° (mivel egy háromszög
belső szögeinek az összege mindig 180°). Másrészt, a befogó, ami $\alpha$
szöggel szemben van (szinusza), az a $\beta$ szöggel szomszédos
(koszinusza). Illetve fordítva is, ami a $\beta$ szöggel szemközti
(szinusza) az az $\alpha$ szöggel szomszédos (koszinusza), amint
a Figure 2 ábrán is látható.

![cos, sin összefüggése](./trigonometry-03-sin-and-cos.svg)

Azaz,

\begin{align}
\sin(\alpha) = \cos(90-\alpha) \\
\cos(\alpha) = \sin(90-\alpha)
\end{align}

Így hát, ha _csak_ szinusz táblázatunk van, és pl 13° _koszinuszára_
van szükségünk, akkor a 90° - 13° = 77° szög _szinuszát_
kell csak kikeresnünk, és az a 13° koszinusza.

## Neves szögek szinusza

A 0° és 90° szinusza könnyű (lásd lentebb, a szögfüggvények
általános definíciójánál)), 0 és 1.

A 45°-hoz képzeljünk el egy derékszögű egyenlő szárú háromszöget, aminek a befogói
hossza 1 (Figure 3).

![45° szinusza](./trigonometry-04-isosceles-right-triangle.svg)


- Mivel egyenlő szárú, ezért az alapon levő szögei egyenlőek. És mivel
  e két szög összege 90°, ezért mindkettő 45°.

- Mivel derékszögű, Pitagorasz tételével számolhatjuk az átlója hosszát,
  $1^2 + 1^2 = c^2$, amiből $2 = c^2$, amiből $c = \sqrt{2}$.

Így hát $\sin$ 45° = $\frac{1}{\sqrt{2}}$, és mivel nem szeretünk
nevezőben irracionális számokat, ezért bővítsünk $\sqrt{2}$-vel
a törtet, amiből $c = \frac{\sqrt{2}}{2}$.

A 30° (és 60°) szöghöz képzeljünk egy egység oldalú szabályos háromszöget!

![60° szinusza](./trigonometry-05-equilateral-triangle.svg)

- Szimmmetria okok miatt, a szabályos háromszög magassága egyben szögfelező
  egyenes is, emiatt a csúcs szöge a 60° fele, 30°.

- Ugyancsak szimmmetria okok miatt, a szabályos háromszög magassága egyben 
  az alap oldalfelező merőlegese is. Emiatt az alap felénél, $\frac{1}{2}$-nél
  metszi az alapot a magasság, innen $\sin$ 30° = $\frac{1}{2}$

- Pitagorasz tétele miatt a magasságra felírhatjuk, hogy $m^2 + \big(\frac{1}{2}\big)^2 = 1^2$,
  amiből $m^2 = \frac{3}{4}$, amiből $m = \frac{\sqrt{3}}{2}$. Azaz
  $\sin$ 60° = $\frac{\sqrt{3}}{2}$.

Gyűjtsük össze ezeket a szinusz értékeket egy táblázatba.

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

Nézd meg jól a 3. oszlopot ($\sin \alpha$ (M))! Ez jól memorizálható, mert
csak elszámolunk -- ha fura módon is -- 0-tól 4-ig.

![Neves szögek](./trigonometry-06-notable-angles.svg)

>> Ez a szabályosság _nem_ jelent semmit más, köztes szögekre nézve, ha
>> például 20° vagy 40° szinusza kell, akkor irány a táblázat / kalkulátor.

## Trigonometrikus háromszög terület

Egy háromszög területe

$$
T = \frac{am}{2}
$$

ahol $a$ a háromszög egy oldala (alapja), és $m$ a háromszög ehhez az oldalhoz tartozó
magassága. Ha az $a$ és egy másik oldal, $c$, között a bezárt szög $\beta$, akkor
az $m$ magasságot fel lehet írni $c \sin \beta$ alakban, mivel az $m$ magasság
az $a$ alapra merőleges. Ebből:

$$
T = \frac{a c \sin \beta}{2}
$$

![Háromszög területe](./trigonometry-07-trig-area.svg)

Azaz, egy háromszög területe számolható bármely két oldala és az általuk
közrezárt szögük szinuszának felének szorzataként.

## Szinusz-tétel

A mókás dolog a fenti trigonometrikus háromszög területképletben az,
hogy tetszőleges háromszőg tetszőleges két oldala és közrezárt szögére
igaz.

Mi jönne ki abból, ha egy adott háromszög több oldalpárjára is
felírnánk?

![Szinusz tétel](./trigonometry-08-law-sines.svg)

\begin{align}
T & = \frac{a c \sin \beta}{2} \\
T & = \frac{a b \sin \gamma}{2}
\end{align}

mivel ugyannarról a $T$ területről van szó:

\begin{align}
\frac{a c \sin \beta}{2} & = \frac{a b \sin \gamma}{2} \\
c \sin \beta & = b \sin \gamma \\
\frac{c}{\sin \gamma} & = \frac{b}{\sin \beta}
\end{align}

De igazából ugyanezt eljátszhatjuk az $(a, c)$ és $(c. b)$ oldalpárokkal
is, amiből meg az jönne ki, hogy

$$
\frac{a}{\sin \alpha} = \frac{b}{\sin \beta}
$$

Végtére mindezeket összerendezve azt kapjuk, hogy

$$
\frac{a}{\sin \alpha} = \frac{b}{\sin \beta} = \frac{c}{\sin \gamma}
$$

amit _szinusz-tételnek_ hívunk.

### Egy kis szinusz-tétel gyakorlat

![Feladat 1](./trigonometry-09-law-sines-exercise.svg)

Egy háromszög $\alpha$ szöge 95°, vele szembeni $a$ oldal 11 cm hosszú, és egy másik
($c$) oldala 7 cm. Mennyi a háromszög többi szöge, oldal hossza?

\begin{align}
\frac{a}{\sin \alpha} & = \frac{c}{\sin \gamma} \\
\sin \gamma & = \frac{c \sin \alpha}{a} \\
\sin \gamma & = \frac{7 \cdot 0,9962}{11}
\end{align}

amiből $\gamma \approx$ 39,34°.

Mivel a háromszögünk kettő szöge ismert, a harmadikat tudjuk számolni, hiszen
a belső szögek összege 180°, és onnan akkor tudjuk a $b$ oldalt is számolni,
hasonlóképpen, szinusz-tétellel - amit most nem csinálunk meg.

>> Ezt a feladatmegoldást azért tettem ide, mert _helyes_. De ha az $a$ oldal
>> hossza ici-picivel rövidebb lenne, pl 7 cm, akkor a feladatnak _két_, azaz
>> kettő megoldása is lenne. Erről lentebb.


## Trigonometrikus Pitagorasz-tétel

Nézzünk rá a Figure 1, jobb alsó háromszögére. Írjuk fel az
ott szereplő oldalakra a Pitagorasz-tételt, mivel ez is csak egy
derékszögű háromszög:

$$
(\sin\alpha)^2 + (\cos\alpha)^2 = 1^2
$$

ahol az $1^2$-et egyszerűsítve, illetve a szögfüggvények hatványainak
hagyományos jelölését alkalmazva így írunk:

$$
\sin^2\alpha + \cos^2\alpha = 1
$$

amit a trigonometrikus Pitagorasz-tételnek hívunk.

## Koszinusz-tétel

Vegyük a Figure 9 háromszöget: $a$ és $b$ oldal között
a $\gamma$ szöggel. Egészítsük ki egy derékszögű háromszöggé
a jelzett módon, és írjuk fel a Pitagorasz tételt a sarokban
keletkezett kis derékszögű háromszögre:

![Koszinusz-tétel bizonyítása](./trigonometry-11-law-cosines.svg)

\begin{align}
c^2 & = \big(b \cos(\gamma) - a\big)^2 + \big(b \sin (\gamma)\big)^2 \\
c^2 & = b^2 \cos^2 \gamma - 2ab\cos\gamma + a^2 + b^2\sin^2\gamma \\
c^2 & = b^2 (\cos^2 \gamma + \sin^2\gamma) - 2ab\cos\gamma + a^2 \\
c^2 & = b^2 \cdot 1 - 2ab\cos\gamma + a^2
\end{align}

Amiből kicsinosítva azt kapjuk, hogy

$$
c^2 = a^2 - 2ab\cos\gamma + b^2
$$

ami a koszinusz-tétel.

>> Igazából ez nemcsak hasonlít a Pitagorasz tételre,
>> hanem a Pitagorasz-tétel egy általánosítása: ha $\gamma$
>> derékszög (90°), akkor $\cos\gamma = 0$, és a $-2ab\cos\gamma$ tag
>> is 0-vá válik, ami már a megszokott $c^2 = a^2 + b^2$ formát adja.

De a koszinusz-tétel működik tetszőleges háromszögekre, nem
kell hozzá derékszögű.


## Általános sin, cos

Egy általános szög szögfüggvényeit a legegyszerűbb az _origóból_
indított _egységvektor_ elforgatásaival definiálni.

>> Origó: a $(0, 0)$ koordináta, egy Descartes-koordináta rendszer
>> kiinduló pontja (_origo_: latinul eredetet, forrást jelent).
>> 
>> Egységvektor: egységnyi (azaz 1) hosszú vektor.

_Definíció (általános)_: Egy, az origóból indított, $\alpha$ szöggel
elforgatott egységvektor csúcsának az $x$-koordinátája
$\cos(\alpha)$, az $y$-koordinátája pedig $\sin(\alpha)$ (Figure 10).

![Általános cos, sin](./trigonometry-01-sincos.svg)


- Az egyszerű definíció csak 0° és 90° közötti szögekre definiálja
  a szinuszt és koszinuszt.

- Az általános definíció (az $\alpha$ szöggel megforgatott egységvektoros)
  minden más szögre is definiálja, sőt, az is látszik ebből a definícióból,
  hogy mindkét függvény periódikus, 360° ($2\pi$ radián) periódussal.
  Illetve az is látszik, hogy mindkét függvény értékkészlete $[-1, 1]$.


![Szinusz, koszinusz függvények](./trigonometry-12-sincos-func.svg)


Sok trigonometriai azonosság van, de néhány legfontosabb:

- A szinusz függvény _páratlan_: $\sin(-\alpha) = - \sin(\alpha)$

- A koszinusz függvény _páros_: $\cos(-\alpha) = \cos(\alpha)$

- mellékszögek szinusza egyenlő: $\sin(180\circ - \alpha) = \sin(\alpha)$

- mellékszögek koszinusza ellentét: $\cos(180\circ - \alpha) = - \cos(\alpha)$


## Egy másik szinusz-tétel gyakorlat

Fentebb említettem, hogy vannak olyan
szinusz-tételes feladatok, amiknek _kettő_ megoldása is lehet!

Egy háromszög $\beta$ szöge 45°, vele szemközti $b$ oldal hossza
5.4 cm. Egy másik $c$ oldal hossza 7 cm. Mekkorák a háromszög
szögei, oldai?

\begin{align}
\frac{b}{\sin \beta} & = \frac{c}{\sin \gamma} \\
\sin \gamma & = \frac{c \sin \beta}{b} \\
\sin \gamma & = \frac{7 \cdot 0.7071}{5.4} \\
\sin \gamma &= 0.9166 \\
\end{align}

bepötyögve a kalkulátorba megkapjuk, hogy $\gamma =$ 66.44°. Megvan
a $\gamma$, onnan számolható $\alpha$, és onnan az $a$ oldal. Kész
lennénk?

Nem, ennek a feladatnak a fenti megoldása csak az
_egyik_ (a Figure 12 ábrán az $ABC_2$ háromszög.)

![Feladat 2](./trigonometry-10-law-sines-exercise2.svg)

A másik megoldás nyitja a fenti azonosságok közül a
$\sin(180\circ - \alpha) = \sin(\alpha)$. Itt, ebben az esetben,
az ábrán a $C_1$ pont körüli két mellékszögre
($\gamma$ és 180° - $\gamma$) igaz, hogy a szinuszuk _egyenlő:_
$\sin(180\circ - \gamma) = \sin(\gamma)$.

Márpedig a szinusz tétel _nem_ a szögekre, hanem
a szögek _szinuszára_ tesz állítást, azaz:

$$
\frac{b}{\sin \beta} = \frac{c}{\sin \gamma} = \frac{c}{\sin(180\circ - \gamma)}
$$

Képzeljük el, hogy szerkesztenénk a háromszöget, nem pedig
számolnánk. Egy alap egyenesre 45°-ot szerkesztünk ($\beta$),
és erre a szög szárra ($c$) felmérünk 7 cm. Most fogjuk a körzőt,
és 5.4 cm-re beállítjuk. Az $A$ pontból indítva, hány helyen
fogja tudni metszeni az alap egyenesét?

- Ha a $b$ oldal az $m$ magassággal egyenlő lenne, akkor pont _érintené_
  az alapot, azaz egyetlen, derékszögű háromszög lenne.

- Ha a $b$ oldal hossza az $m$ magasság és $c$ oldal hossza között van
  ($m < b < c$), akkor a körzőnk két helyen metszi az alapot:
  $C_1$-ben és $C_2$-ben. Ekkor nemcsak a $\triangle ABC_2$ háromszög,
  hanem $\triangle ay ABC_1$ is megoldás.

  - $m$ magasság: $7 \cdot \sin(45\circ) \approx 7 \cdot 0,71 = 4,97$ cm,
    azaz 4,97 < 5,4 < 7, azaz jelen feladat is ez az eset.

  - Nyilván, az  $A$ csúcsnál levő szög teljesen más lesz a két
    háromszögben: $\angle{BAC_1} \ne \angle{BAC_2}$, és így a hozzá
    tartozó $A$-val szembeni oldalakra is teljesen más hossz
    jön ki ($BC_1 \ne BC_2$).

- Ha a $b$ oldal hossza legalább $c$ oldal hossza ($c \le b$) akkor
  a $B$, $A$, és $C_1$ pontok által kijelölt háromszőg kifordul, és
  a $B$-nél levő szöge már nem 45°, hanem 135°, azaz az eredeti
  feladatkiírásnak már nem felel meg.

  - Az igaz, hogy e kettő szög - 45° és 135° - szinuszai ugyanakkorák!
    Ha a feladat úgy szólt volna, hogy ``egy szög _szinusza_
    $\frac{\sqrt{2}}{2}$ és vele szemben levő oldal 5.4 cm, mellette
    levő pedig 7 cm'', akkor még $c \le b$ esetben is _két_
    megoldás létezne!
