# Povezivanje na bazu
Nakon što je baza zajedno sa svim tablicama, vezama među relacijama, pogledima i okidačima kreirana, prelazi se na Visual Studio 2019 i izradu aplikacije u programskom jeziku C#. Prije kreiranja samih formi i onoga kako će aplikacija izgledati, potrebno je kreirati klasu koja će omogućiti spajanje na željenu bazu podataka. Stoga je kreirana klasa PovezivanjeNaBazu.cs u kojoj se veza prema bazi kako otvara, tako i zatvara. Također, kako bi klasa ispravno radila, potrebno je preuzeti Npgsql NuGet paket unutar alata Visual Studio 2019. Izrada klase napravljena je na slijedeći način:

![image](https://user-images.githubusercontent.com/48361533/199931208-4d6163b0-fe70-4cf0-b975-5de1d86dc628.png)

Slika 11: Klasa povezivanja na bazu (Izvor: Vlastita izrada)

# Unos vrijednosti u tablice
U ovom poglavlju prikazani su upiti za unos podataka tablice. Taj korak mogao se učiniti ili prije ili poslije stvaranja klase PovezivanjeNaBazu.cs, a u ovom slučaju odrađeno je nakon. Na koji način je to učinjeno i koji podaci su u pitanju, prikazano je na idućim slikama:

![image](https://user-images.githubusercontent.com/48361533/199931375-6b6ae30a-bb71-41c2-aa81-b18aa8c14811.png)

Slika 12: Unos podataka (Izvor: Vlastita izrada)

![image](https://user-images.githubusercontent.com/48361533/199931393-896deefa-c529-4b2c-93cf-c1a011981589.png)

Slika 13: Unos ostatka podataka (Izvor: Vlastita izrada)

# Izgled sučelja
Početni prikaz sučelja aplikacije izgleda tako da omogućuje korisniku opcije pregleda popisa zaposlenika, poslovnih partnera, proizvoda, stanja na skladištu, računa te narudžbi. Osim toga, postoji opcija za pregled analize, tj. statistike skladišta te na kraju opcija za Izlaz iz aplikacije.

![image](https://user-images.githubusercontent.com/48361533/199931511-4efdf8b3-f480-445b-90d2-bfeeb2ad2d12.png)

Slika 14: Početni zaslon aplikacije (Izvor: Vlastita izrada)

Pritiskom na gumb "Pregled zaposlenika", otvara se forma koja prikazuje popis zaposlenika. O zaposleniku se tako može saznati, ali i pomoću text box-ova pretražiti, njegovo ime, prezime, oib, vrsta posla, dan kada se zaposlio te njegove kontakt podatke.

![image](https://user-images.githubusercontent.com/48361533/199931854-ece190ce-fe05-4d52-91b7-326c79d79164.png)

Slika 15: Pregled zaposlenika (Izvor: Vlastita izrada)

Pritiskom na gumb "Pregled poslovnih partnera", otvara se forma koja prikazuje popis poslovnih partnera.  O njima se tako može saznati, ali i pomoću text box-ova pretražiti, njihov naziv, adresu, oib, vrstu, tj. jesu li dobavljačˇ ili kupac te kontakt podatke.

![image](https://user-images.githubusercontent.com/48361533/199931946-2a4eed46-f584-4675-8d8d-44f8b7106ca4.png)

Slika 16: Pregled poslovnih partnera (Izvor: Vlastita izrada)

Pritiskom na gumb "Pregled proizvoda", otvara se forma koja prikazuje popis proizvoda. O njima se tako može saznati, ali i pomoću text box-ova pretražiti, njihov naziv, cijenu, vrstu proizvoda, kao i sastojke koje sadrži.

![image](https://user-images.githubusercontent.com/48361533/199932011-489cb321-3fbd-4c2e-a1bf-f951b36be36d.png)

Slika 17: Pregled proizvoda (Izvor: Vlastita izrada)

Ostali pregledi stanja skladišta, narudžbi, računa te analize skladišta bit ce prikazani u idućem poglavlju u svrhu primjera korištenja.

