U ovom poglavlju bit će objašnjeno što sadrži i čemu služi 5 pogleda pridruženih ERA modelu.  Pogledi ne sadrže podatke iz tablica niti postoje fizički u bazi, ali pomoću upita, na virtualan način mogu prikazati iste.

# Zaposlenik_v
![image](https://user-images.githubusercontent.com/48361533/199922375-4d5a14c1-132d-4cdf-b327-4116c004fe81.png)

Slika 3: Prikaz pogleda Zaposlenik (Izvor: Vlastita izrada)

Na priloženoj Slici 3. može se vidjeti kako izgleda upit za kreiranje pogleda Zaposlenik_v. Sadrži atribute iz nekoliko različitih tablica. Iz tablice zaposlenik koristi njegov id, ime, prezime, oib, kao i datum zaposlenja. Iz tablice vrsta_zaposlenika koristi podatak o nazivu vrste zaposlenja. Zadnji atribut pogleda Zaposlenik_v sastoji se od podataka iz tablica vrsta_kontakta gdje je preuzet podatak o vrsti kontakta te iz tablice kontakt iz koje traži konkretnu vrijednost samog kontakta.

# Poslovni_partner_v
![image](https://user-images.githubusercontent.com/48361533/199922645-a124c8c3-ee46-4892-9378-a7e3ea0662e3.png)

Slika 4: Prikaz pogleda Poslovni partner (Izvor: Vlastita izrada)

Na priloženoj Slici 4. može se vidjeti kako izgleda upit za kreiranje pogleda Poslovni_partner_v. Pogled sadrži atribute iz nekoliko različitih tablica.  Iz tablice poslovni partner koristi njegov id, naziv, adresu te oib. Iz tablice vrsta_poslovnog_partnera koristi podatak o nazivu vrste poslovnog partnera te iz tablice vrsta_kontakta također uzima naziv. Zadnji atribut pogleda Zaposlenik_v sastoji se od podataka iz tablica vrsta_kontakta gdje je preuzet podatak o nazivu vrste kontakta te iz tablice  kontakt iz koje traži konkretnu vrijednost samog kontakta.

# Proizvodi_v
![image](https://user-images.githubusercontent.com/48361533/199923539-d75d4d83-b86a-4790-9ffd-2dc0b27068d3.png)

Slika 5: Prikaz pogleda Proizvodi (Izvor: Vlastita izrada)

Na priloženoj Slici 5. može se vidjeti kako izgleda upit za kreiranje pogleda Proizvodi_v. Pogled sadrži atribute iz nekoliko različitih tablica. Iz tablice proizvodi koristi njegov id, naziv te cijenu. Iz tablice vrsta_proizvoda koristi podatak o nazivu vrste proizvoda. Zadnji atribut pogleda Zaposlenik_v sastoji se od podataka iz tablica sastojci gdje je preuzet podatak o nazivu i mjernoj jedinici sastojka, dok iz tablice proizvodi_sastojci traži podatak o količini nekog sastojka potrebnog za izradu tog proizvoda.

# Skladiste_v
![image](https://user-images.githubusercontent.com/48361533/199923954-199754fe-d7f5-47fe-97e1-9692f5c72fd0.png)

Slika 6: Prikaz pogleda Skladiste (Izvor: Vlastita izrada)

Na priloženoj Slici 6. može se vidjeti kako izgleda upit za kreiranje pogleda Skladiste_v. Pogled sadrži atribute iz samo jedne tablice, a to je skladiste. Iz te tablice koristi njen id, kolicinu te rok trajanja. Također, da bi se raspoznalo je li na skladištu rijec o proizvodu ili sastojku, postavljen je slučaj korištenja koji, kada u tablici kod atributa proizvod_id nije prazna vrijednost, tada u Skladiste_v pod atribut roba zapisuje naziv proizvoda. U drugom slučaju zapisuje podatak o nazivu sastojka.

# Narudzba_v
![image](https://user-images.githubusercontent.com/48361533/199924309-fc520634-8e98-4566-80f4-e8dabe840f1a.png)

Slika 7: Prikaz pogleda Narudžba (Izvor: Vlastita izrada)

Na priloženoj Slici 7. može se vidjeti kako izgleda upit za kreiranje pogleda Naurdzba_v. Pogled sadrži atribute iz nekoliko različitih tablica. Iz te tablice narudzba koristi podatak o datumu narudžbe, kao i količini. Iz tablice sastojci koristi podatak o nazivu koji je prikazan kao atribut sastojak, podatak o mjernoj jedinici te cijeni. Također, u atribut cijena_ukupno zapisan je podatak o umnošku količine iz tablice narudzba i cijene iz tablice sastojci. Osim toga, u atribut kreirao zapisan je podatak o zaposleniku koji je kreirao tu narudžbu, dok u atributu poslovni_partner koristi naziv poslovnog partnera, kao i oib u idućem atributu.
