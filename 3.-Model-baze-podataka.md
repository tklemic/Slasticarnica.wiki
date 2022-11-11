U ovom poglavlju prikazan je ERA model aplikacije namijenjene slastičarnici. Model se može vidjeti na priloženoj Slici 2.

![image](https://user-images.githubusercontent.com/48361533/199920183-6363727f-c887-4fc3-8421-f986a69f1a06.png)

Slika 2: ERA MODEL (Izvor: Vlastita izrada)

Kao što je vidljivo iz priložene slike, ERA model sadrži 15 tablica, od čega su 3 međutablice koje sadrže samo vanjske ključeve tablica koje povezuju. Također, modelu je pridruženo 5 pogleda i 3 okidača o kojima će više riječi biti napisano u idućim poglavljima.

# Tablice

U ovom poglavlju bit će objašnjeno što sadrže i čemu služi 12 tablica iz prethodno prikazanog modela.

## zaposlenik
Tablica zaposlenik sadrži podatke o svim zaposlenicima. Sastoji se od 6 atributa: id, ime, prezime, oib, vrsta_zaposlenja_id i datum zaposlenja. Dok je 5 od 6 navedenih atributa je samoobjašnjivo, vrsta_zaposlenja_id je vanjski ključ na tablicu vrsta_zaposlenika koja sadrži podatak o kojem radnom mjestu određenog zaposlenika se radi.

## vrsta_zaposlenika
Tablica vrsta_zaposlenika sadrži samo jedan glavni podatak, a to je podatak o radnom mjestu zaposlenika, u atributu naziv. Osim toga, sadrži i atribut id.
 
## poslovni_partner
Tablica poslovni_partner sadrži podatke o poslovnim partnerima. Sastoji se od 5 atributa: id, vrsta_poslovnog_partnera_id, naziv, oib, adresa. Atribut vrsta_poslovnog_partnera_id je ujedno vanjski ključ povezan s tablicom vrsta_poslovnog_partnera koja sadrži podatak o kojoj vrsti poslovnog partnera se radi, tj. je li dobavljač ili kupac.

## vrsta_poslovnog_partnera
Tablica vrsta_poslovnog_partnera sadrži samo jedan glavni podatak, a to je podatak o vrsti poslovnog partnera, u atributu naziv. Osim toga, sadrži i atribut id.

## kontakt
Tablica kontakt sadrži podatke o kontaktu. Sastoji se od 3 atributa: id, vrsta_kontakta_id i vrijednost. Atribut vrsta_kontakta_id ujedno je i vanjski ključ na tablicu vrsta_kontakta koja sadrži podatak o kojoj vrsti kontakta se radi, tj.  je li riječ npr. o e-mailu ili telefonu. Atribut vrijednost sadrži konkretnu vrijednost tog kontakta.

## vrsta_kontakta
Tablica vrsta_kontakta sadrži samo jedan glavni podatak, a to je podatak o vrsti kontakta, u atributu naziv. Osim toga, sadrži i atribut id.

## proizvodi
Tablica proizvodi sadrži podatke o proizvodima. Sastoji se od 4 atributa: id, naziv_proizvoda, vrsta_proizvoda_id i cijena.  Atribut vrsta_proizvoda_id ujedno je i vanjski ključ na tablicu vrsta_proizvoda koja sadrži podatak o kojoj vrsti proizvoda se radi, tj.  je li riječ o, npr.  kolaču, torti, sladoledu i sl.

## vrsta_proizvoda
Tablica vrsta_proizvoda sadrži samo jedan glavni podatak, a to je podatak o vrsti proizvoda, u atributu naziv. Osim toga, sadrži i atribut id.

## sastojci
Tablica sastojci sadrži podatke o sastojcima. Sastoji se od 4 atributa: id, naziv, mjerna_jedinica i cijena. Atribut mjerna jedinica označava podatak o tome je li sastojak u kilogramima, litrama ili nekoj drugoj mjernoj jedinici.
 
## skladiste
Tablica skladiste sadrži podatke o tome što se sve nalazi na skladištu u nekom trenutku. Sastoji se od 5 atributa: id, kolicina, rok_trajanja, proizvod_id te sastojci_id. Atributi proizvod_id i sastojci_id ujedno su vanjski ključevi na tablicu proizvodi, odnosno sastojci kako bi se znalo je li na skladištu riječ o nekom proizvodu ili sastojku.

## racun
Tablica racun sadrži podatke o dosad izdanim računima. Sastoji se od 6 atributa: id, datum_racuna, zaposlenik_id, poslovni_parnter_id, proizvod_id te kolicina.

## narudzba
Tablica narudzba sadrži podatke o dosad napravljenim narudžbama. Sastoji se od 6 atributa: id, datum_narudzbe, zaposlenik_id, poslovni_parnter_id, sastojak_id te kolicina.

