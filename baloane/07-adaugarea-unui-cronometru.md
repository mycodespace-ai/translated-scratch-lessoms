[← Pasul anterior: Multe baloane](06-multe-baloane.md) | [Cuprins](README.md) | [Pasul următor: Provocare: Mai multe obiecte →](08-provocare-mai-multe-obiecte.md)

# Pasul 7: Adăugarea unui cronometru

Poți face jocul mai interesant oferindu-i jucătorului doar 10 secunde pentru a sparge cât mai multe baloane.

- [ ] Poți folosi o altă variabilă pentru a păstra timpul rămas. Dă click pe **Scenă** și creează o variabilă nouă numită `timp`.

Iată cum ar trebui să funcționeze cronometrul:

- Cronometrul trebuie să pornească de la `10` secunde;
- Cronometrul trebuie să numere invers în fiecare secundă;
- Jocul trebuie să se oprească atunci când cronometrul ajunge la `0`.

- [ ] Iată codul care face acest lucru și pe care îl poți adăuga pe *Scenă*:

  ![Scena](images/stage-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  setează [timp v] la (10)
  repetă până când <(timp) = [0]>
      așteaptă (1) secunde
      modifică [timp v] cu (-1)
  sfârșit
  stop [totul v]
  ```

- [ ] Trage afișajul variabilei `timp` în partea dreaptă a scenei. De asemenea, poți da click dreapta pe afișajul variabilei și să alegi **afișare în format mare** pentru a schimba modul în care este afișat timpul.

  ![Afișarea variabilei timp în format mare](images/balloons-readout.png)

- [ ] **Testează-ți jocul.** Câte puncte reușești să faci? Dacă jocul este prea ușor, poți:

  - Să îi dai jucătorului mai puțin timp;
  - Să adaugi mai multe baloane;
  - Să faci baloanele să se miște mai repede;
  - Să faci baloanele mai mici.

  Joacă-ți jocul de câteva ori până când ești mulțumit(ă) de nivelul de dificultate.

---

[← Pasul anterior: Multe baloane](06-multe-baloane.md) | [Cuprins](README.md) | [Pasul următor: Provocare: Mai multe obiecte →](08-provocare-mai-multe-obiecte.md)
