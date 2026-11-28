[← Pasul anterior: Spargerea baloanelor](04-spargerea-baloanelor.md) | [Cuprins](README.md) | [Pasul următor: Multe baloane →](06-multe-baloane.md)

# Pasul 5: Adăugarea unui scor

Hai să facem jocul mai interesant ținând scorul!

- [ ] Pentru a păstra scorul jucătorului, ai nevoie de un loc în care să îl salvezi. Creează o `variabilă` nouă numită `scor`.

  <details>
  <summary><strong>Cum să adaugi o variabilă în Scratch</strong></summary>

  - Dă click pe **Variabile** în fila **Cod**, apoi dă click pe **Creează o variabilă**.

    ![Blocurile pentru variabile](images/data-blocks.png)

  - Scrie numele variabilei tale (`scor`). Poți alege dacă vrei ca variabila să fie disponibilă **Pentru toate personajele** sau **Doar pentru acest personaj**. Apasă **OK**.

    ![Fereastra de creare a unei variabile](images/create-variable.png)

  - După ce ai creat variabila, aceasta va fi afișată pe Scenă; poți debifa caseta variabilei din lista de blocuri dacă vrei să o ascunzi.

    ![Variabila afișată pe scenă](images/variable-show.png)

  </details>

- [ ] Când începe un joc nou (dând click pe stegulețul verde), ar trebui să setezi scorul jucătorului la `0`. Adaugă acest bloc la începutul codului de la `când se dă click pe stegulețul verde` al balonului:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  + setează [scor v] la (0)
  arată
  schimbă costumul la (balloon1-a v)
  ```

- [ ] De fiecare dată când un balon este spart, trebuie să adaugi `1` la scor:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe acest personaj
  schimbă costumul la (spart v)
  pornește sunetul (Pop v)
  așteaptă (0.3) secunde
  + modifică [scor v] cu (1)
  ascunde
  ```

- [ ] Rulează din nou programul și dă click pe balon. Se schimbă scorul tău?

---

[← Pasul anterior: Spargerea baloanelor](04-spargerea-baloanelor.md) | [Cuprins](README.md) | [Pasul următor: Multe baloane →](06-multe-baloane.md)
