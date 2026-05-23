# ODGOVORI

## Zadatak 1

- Green znači da svi primarni i replica shardovi rade ispravno.
- Yellow znači da primarni shardovi rade, ali replica shardovi nisu dodijeljeni.
- Red znači da neki primarni shardovi nisu dostupni i podaci nisu potpuno dostupni.

## Zadatak 2

- Polje naslov je tipa text jer omogućava full-text pretragu.
- naslov.keyword služi za točnu usporedbu, sortiranje i agregacije.
- autor i zanr su keyword jer se koriste za točno filtriranje.
- opis ne treba biti keyword jer želimo pretraživati riječi unutar teksta.

## Zadatak 3

- Pretraga cuprija pronalazi ćuprija zbog asciifolding filtera.
- _score označava relevantnost dokumenta prema upitu.

## Zadatak 5

- Tokeni za 'Na Drini ćuprija' su: na, drini, cuprija.
- lowercase pretvara tekst u mala slova.
- asciifolding uklanja dijakritike.
- Analyzer omogućuje kvalitetnu full-text pretragu.

## Završni zadatak

Elasticsearch ima prednost nad SQL LIKE pretragom jer koristi invertirani indeks i omogućuje vrlo brzu full-text pretragu nad velikim količinama podataka. Podržava relevanciju rezultata pomoću _score sustava te jezičnu analizu pomoću analyzera. Elasticsearch lakše skalira na više servera i optimiziran je za pretragu teksta, dok je SQL LIKE sporiji kod velikih baza podataka.
