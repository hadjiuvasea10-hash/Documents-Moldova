# Actele Mele RM

Catalog cu formulare și modele oficiale din Republica Moldova, adunate într-un singur loc, în stil cartoon.

- Căutare (merge și fără diacritice)
- Filtrare pe domenii: identitate, auto, afaceri, justiție, muncă și social, fiscal, proprietate intelectuală, mediu, servicii online
- Acte salvate cu ⭐ (se păstrează în browser)
- Fiecare act duce la sursa oficială (asp.gov.md, instante.justice.md, anofm.md, cnas.gov.md, agepi.gov.md etc.)

## Cum rulezi

Deschide `index.html` în browser. Nu are nevoie de server sau de instalare.

## Cum adaugi un act

În `index.html`, în lista `DOCS`, adaugă un obiect:

```js
{cat:"auto", t:"Titlul actului", i:"Instituția", f:"PDF", d:"Descriere scurtă", u:"https://link-oficial", k:"cuvinte cheie"}
```

`cat` trebuie să fie una dintre cheile din `CATS`.

## Atenție

Formularele se schimbă din când în când. Verifică versiunea actuală la instituție. Proiectul nu oferă consultanță juridică.
