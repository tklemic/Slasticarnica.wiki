U ovom poglavlju bit će objašnjeno što sadrže i čemu služe 3 okidača pridruženih ERA modelu. Okidači se automatski izvode kada se dogodi neki određeni događaj (INSERT, UPDATE ili DELETE).

# auto_narudzba_racun
![image](https://user-images.githubusercontent.com/48361533/199928205-bec41a4d-82d1-4ec3-9311-5befcae00e05.png)

Slika 8: Prikaz okidača automatska izrada narudžbe i računa (Izvor: Vlastita izrada)

Na priloženoj Slici 8. može se vidjeti kako izgleda kreiranje okidača "auto_narudzba_racun". Okidač je napravljen na način da se aktivira u dvije različite situacije. Jedna od situacija kada se okidač aktivira je kada korisnik u skladištu nekom sastojku doda količinu. Tada se u bazu, tj. u tablicu narudzba zapisuje novi redak. On se sastoji od podataka kao što je datum kada je okidač aktiviran, tj.  kada se dogodila promjena sa sastojkom na skladištu. Također, zapisuje se nasumičnim odabirom zaposlenikov id, kao i id od poslovnog partnera, ali samo onog koji se predstavlja kao dobavljač pošto je riječ o narudžbi. Na kraju se još upisuje id iz tablice sastojci te njegova nova količina. Druga situacija se događa u potpuno obrnutom scenariju. Okidač se aktivira kada korisnik u skladištu nekom proizvodu smanji količinu. Tada se u bazu, tj. u tablicu racun zapisuje novi redak. On se sastoji od podataka kao što je datum kada je okidač aktiviran, tj.  kada se dogodila promjena sa proizvodom na skladištu.  Također, zapisuje se nasumičnim odabirom zaposlenikov id, kao i id od poslovnog partnera, ali samo onog koji se predstavlja kao kupac pošto je riječˇ o kupnji proizvoda. Na kraju se još upisuje id iz tablice proizvodi te njegova nova količina.

# provjera_kolicine_minimalno
![image](https://user-images.githubusercontent.com/48361533/199929062-9706c9b9-1732-42ef-914c-a449b8443938.png)

Slika 9: Prikaz okidacča provjere minimalne količine (Izvor: Vlastita izrada)

Na priloženoj Slici 9. može se vidjeti kako izgleda kreiranje okidača "provjera količine minimalno". Okidač je napravljen na način da se aktivira u jednoj konkretnoj situaciji. Ta situacija se događa kada korisnik na skladištu želi smanjiti nekom proizvodu ili sastojku količinu. Ako bi se nakon smanjenja dogodilo da je nova količina manja od 0, tada se aktivira okidač koji korisniku javlja da nije moguće uklanjanje količine koju je htio jer je trenutna količina takva da bi, oduzimanjem nove od trenutne, bila negativna. Na taj način okidač korisniku ne dopušta željeni unos.

#  provjera_kolicine_maksimalno
![image](https://user-images.githubusercontent.com/48361533/199929488-b21d4bea-13d9-485a-a213-12a3b0689d6d.png)

Slika 10: Prikaz okidača provjere maksimalne količine (Izvor: Vlastita izrada)

Na priloženoj Slici 10. može se vidjeti kako izgleda kreiranje okidača "provjera_kolicine_maksimalno". Okidač je napravljen na način da se aktivira u jednoj konkretnoj situaciji. Ta situacija se događa kada korisnik na skladištu želi povećati nekom proizvodu ili sastojku količinu. Ako bi se nakon povećanja dogodilo da je nova količina veća od 100, tada se aktivira okidač koji korisniku javlja da nije moguće dodavanje količine koju je htio jer je trenutna količina takva da bi, dodavanjem željene, bila veća od 100. Na taj način okidač korisniku ne dopušta željeni unos.