[← Pasul anterior: Provocare: Mai multă aleatoritate](03-provocare-mai-multa-aleatoritate.md) | [Cuprins](README.md) | [Pasul următor: Adăugarea unui scor →](05-adaugarea-unui-scor.md)

# Pasul 4: Spargerea baloanelor

Hai să îi permitem jucătorului să spargă baloanele!

> *Notă: în blocurile de cod de mai jos, semnul `+` indică blocurile noi pe care trebuie să le adaugi.*

- [ ] Dă click pe personajul balon, apoi dă click pe fila **Costume**. Poți șterge toate celelalte costume, lăsând doar un singur costum de balon (`balloon1-a`). Adaugă un costum nou alegând **Desenează** (pentru a picta un costum nou) și creează un costum numit `spart` (în original: `burst`).

  ![Costumul de balon spart](images/balloons-costume.png)

- [ ] Asigură-te că balonul trece la costumul potrivit când începe jocul. Codul tău ar trebui să arate acum așa:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  + schimbă costumul la (balloon1-a v)
  orientează-te în direcția (alege aleator între (-90) și (180))
  mergi la x: (alege aleator între (-150) și (150)) y: (alege aleator între (-150) și (150))
  modifică efectul [culoare v] cu (alege aleator între (0) și (200))
  la infinit
      mergi (1) pași
      dacă atinge marginea, ricoșează
  sfârșit
  ```

- [ ] Pentru a-i permite jucătorului să spargă un balon, adaugă acest cod:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe acest personaj
  schimbă costumul la (spart v)
  pornește sunetul (Pop v)
  ```

- [ ] Testează proiectul. Poți sparge balonul? Funcționează așa cum te așteptai?

  Va trebui să îmbunătățești acest cod, astfel încât atunci când dai click pe balon, el să afișeze costumul `spart` pentru scurt timp, iar apoi să se ascundă.

  Poți face asta modificând codul de la blocul `când se dă click pe acest personaj` astfel:

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe acest personaj
  schimbă costumul la (spart v)
  pornește sunetul (Pop v)
  + așteaptă (0.3) secunde
  + ascunde
  ```

- [ ] Acum că ascunzi balonul atunci când se dă click pe el, va trebui să adaugi și un bloc `arată` (din categoria **Aspect**) la începutul codului de la `când se dă click pe stegulețul verde`.

  ![Personajul balon](images/balloon-sprite.png)

  ```scratchblocks
  când se dă click pe stegulețul verde
  + arată
  schimbă costumul la (balloon1-a v)
  orientează-te în direcția (alege aleator între (-90) și (180))
  ```

- [ ] Încearcă să spargi din nou un balon, ca să verifici dacă funcționează corect.

---

[← Pasul anterior: Provocare: Mai multă aleatoritate](03-provocare-mai-multa-aleatoritate.md) | [Cuprins](README.md) | [Pasul următor: Adăugarea unui scor →](05-adaugarea-unui-scor.md)
