[← Pasul anterior: Animarea unui balon](01-animarea-unui-balon.md) | [Cuprins](README.md) | [Pasul următor: Provocare: Mai multă aleatoritate →](03-provocare-mai-multa-aleatoritate.md)

# Pasul 2: Baloane aleatorii

- [ ] Cu codul pe care îl ai acum, balonul tău va porni mereu din același loc și va urma mereu același traseu.

  Dă click pe stegulețul verde de câteva ori pentru a porni programul și vei vedea că se întâmplă același lucru de fiecare dată.

- [ ] În loc să folosești aceeași poziție `x` și `y` de fiecare dată, poți lăsa Scratch să folosească blocul `alege aleator între ... și ...` (din categoria **Operatori**). Modifică codul balonului astfel încât să arate așa:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  mergi la x: (alege aleator între (-150) și (150)) y: (alege aleator între (-150) și (150))
  orientează-te în direcția (45 v)
  la infinit
      mergi (1) pași
      dacă atinge marginea, ricoșează
  sfârșit
  ```

  Dacă dai click pe stegulețul verde de câteva ori, ar trebui să observi că balonul pornește dintr-un loc diferit de fiecare dată.

- [ ] Poți folosi un număr aleatoriu chiar și pentru a alege o culoare diferită a balonului de fiecare dată:

  ![Personajul balon de culoare roșie](images/balloons-colour.png)

  <details>
  <summary><strong>Am nevoie de un indiciu</strong></summary>

  Codul tău ar trebui să arate așa:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  mergi la x: (alege aleator între (-150) și (150)) y: (alege aleator între (-150) și (150))
  orientează-te în direcția (45 v)
  modifică efectul [culoare v] cu (alege aleator între (0) și (200))
  la infinit
      mergi (1) pași
      dacă atinge marginea, ricoșează
  sfârșit
  ```

  </details>

Ce se întâmplă dacă pui acest bloc la începutul programului? Se întâmplă ceva diferit dacă îl pui *în interiorul* buclei `la infinit`? Care variantă îți place mai mult?

---

[← Pasul anterior: Animarea unui balon](01-animarea-unui-balon.md) | [Cuprins](README.md) | [Pasul următor: Provocare: Mai multă aleatoritate →](03-provocare-mai-multa-aleatoritate.md)
