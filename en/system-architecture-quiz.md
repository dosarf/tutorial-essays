# System Architecture quiz (IDOM)

# System design 

Csempekereskedelmi rendszer tervezése

## Csempeárusok
- naponta 05:00 am elött leadják az ajánlataikat
  - ár/m2
  - csempe neve
  - kép
- árajánlat nem veszhet el
- 100 csempeárus, 1000 csempe típus / árus
- csempeárusok nem hamisíthatják meg egymás adatait

## Vevők böngésznek
- Böngésznek csempék között, filter opciók
  - min/max ár
  - stb ...
- a vevő megadja a kívánt felületet m2
- szolgáltatás a filter opcióknak megfelelően adja a lehetőségeket, sorra rendezve

## Vevők vásárolnak
- tranzakció kártyás / PayPal fizetéssel
- lehet házhoz szállítást kérni
- az is számlázva
- tranzakció nem veszhet el

## Admin felület
- ??

