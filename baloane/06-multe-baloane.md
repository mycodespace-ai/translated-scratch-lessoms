[← Pasul anterior: Adăugarea unui scor](05-adaugarea-unui-scor.md) | [Cuprins](README.md) | [Pasul următor: Adăugarea unui cronometru →](07-adaugarea-unui-cronometru.md)

# Pasul 6: Multe baloane

Să spargi un singur balon nu prea e un joc, așa că hai să adăugăm mult mai multe!

O metodă simplă de a obține mai multe baloane este să dai click dreapta pe personajul balon și să alegi **duplică**. Asta merge dacă vrei doar câteva, dar ce faci dacă ai nevoie de 20? Sau de 100? Chiar ai vrea să dai click pe **duplică** de atâtea ori?

O metodă mult mai bună de a obține multe baloane este să *clonezi* personajul balon.

> *Notă: semnul `-` indică blocurile mutate/eliminate, iar semnul `+` indică blocurile noi adăugate.*

- [ ] Mută blocurile din codul balonului de la `când se dă click pe stegulețul verde` sub un bloc nou `când încep ca și clonă` (din categoria **Control**).

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  setează [scor v] la (0)
  - arată
  - schimbă costumul la (balloon1-a v)
  - orientează-te în direcția (alege aleator între (-90) și (180))
  - mergi la x: (alege aleator între (-150) și (150)) y: (alege aleator între (-150) și (150))
  - modifică efectul [culoare v] cu (alege aleator între (0) și (200))
  - la infinit
  -     mergi (1) pași
  -     dacă atinge marginea, ricoșează
  - sfârșit

  + când încep ca și clonă
  arată
  schimbă costumul la (balloon1-a v)
  orientează-te în direcția (alege aleator între (-90) și (180))
  mergi la x: (alege aleator între (-150) și (150)) y: (alege aleator între (-150) și (150))
  modifică efectul [culoare v] cu (alege aleator între (0) și (200))
  la infinit
      mergi (1) pași
      dacă atinge marginea, ricoșează
  sfârșit
  ```

- [ ] Adaugă codul care creează 20 de clone ale balonului sub blocul `când se dă click pe stegulețul verde`.

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  setează [scor v] la (0)
  + ascunde
  + repetă (20)
      creează o clonă a (mea v)
  sfârșit
  ```

- [ ] Ar trebui să înlocuiești și blocul `ascunde` din scriptul de click pe balon cu blocul `șterge această clonă` (din categoria **Control**).

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe acest personaj
  schimbă costumul la (spart v)
  pornește sunetul (Pop v)
  așteaptă (0.3) secunde
  modifică [scor v] cu (1)
  - ascunde
  + șterge această clonă
  ```

- [ ] **Testează proiectul!** Acum, când dai click pe stegulețul verde, personajul balon principal se va ascunde și apoi se va clona de 20 de ori. Când fiecare dintre aceste 20 de clone pornește, ele vor ricoșa aleatoriu pe ecran, la fel ca înainte. Vezi dacă reușești să spargi toate cele 20 de baloane!

---

[← Pasul anterior: Adăugarea unui scor](05-adaugarea-unui-scor.md) | [Cuprins](README.md) | [Pasul următor: Adăugarea unui cronometru →](07-adaugarea-unui-cronometru.md)
