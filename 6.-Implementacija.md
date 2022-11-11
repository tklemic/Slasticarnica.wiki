U ovom poglavlju objašnjen je redoslijed i način na koji se implementirala, kako baza podataka, tako i sama aplikacija.

# Kreiranje tablica
Prije kreiranja pogleda i okidača, prvo je bilo potrebno kreirati tablice. To je učinjeno pomoću programa pgAdmin na kojem je kreiran server zajedno s pripadajućom bazom podataka. Kreiranje je učinjeno na slijedeći način:
CREATE TABLE kontakt ( id SERIAL PRIMARY KEY, vrsta_kontakta_id int NOT NULL, vrijednost varchar(255) );

CREATE TABLE poslovni_partner ( id SERIAL PRIMARY KEY, vrsta_poslovnog_partnera_id int NOT NULL, naziv varchar(255), oib varchar(20), adresa varchar(255));

CREATE TABLE poslovni_partner_kontakt ( id SERIAL PRIMARY KEY poslovni_partner_id int NOT NULL, kontakt_id int NOT NULL );

CREATE TABLE proizvodi ( id SERIAL PRIMARY KEY, naziv_proizvoda varchar(255), vrsta_proizvoda_id int NOT NULL, cijena decimal NOT NULL );

CREATE TABLE proizvodi_sastojci ( id SERIAL PRIMARY KEY, proizvodi_id int NOT NULL, sastojci_id int NOT NULL, kolicˇina decimal NOT NULL );

CREATE TABLE sastojci ( id SERIAL PRIMARY KEY, naziv varchar(255) NOT NULL, mjerna_jedinica varchar(255) NOT NULL, cijena decimal );

CREATE TABLE skladiste ( id SERIAL PRIMARY KEY, kolicina decimal, rok_trajanja DATE, proizvod_id int, sastojci_id int );

CREATE TABLE vrsta_kontakta ( id SERIAL PRIMARY KEY, naziv varchar(255) );

CREATE TABLE vrsta_poslovnog_partnera ( id SERIAL PRIMARY KEY naziv varc- har(255) );

CREATE TABLE vrsta_proizvoda ( id SERIAL PRIMARY KEY CONSTRAINT vrsta_proizvoda_id NOT NULL, naziv varchar(255) );

CREATE TABLE vrsta_zaposlenika ( id SERIAL PRIMARY KEY, naziv varchar(255) );

CREATE TABLE zaposlenik ( id SERIAL PRIMARY KEY, ime varchar(255), prezime varchar(255), oib varchar(20), vrsta_zaposlenja_id int NOT NULL, datum_zaposlenja DATE );

CREATE TABLE zaposlenik_kontakt ( id SERIAL PRIMARY KEY, zaposlenik_id int NOT NULL, kontakt_id int NOT NULL );

CREATE TABLE narudzba ( id SERIAL PRIMARY KEY, datum_narudzbe DATE, za- poslenik_id int NOT NULL, poslovni_partner_id int, sastojak_id int NOT NULL, kolicina int NOT NULL );

CREATE TABLE racun ( id SERIAL PRIMARY KEY, datum_racuna DATE, zaposle- nik_id int NOT NULL, poslovni_partner_id int, proizvod_id int NOT NULL, kolicina int NOT NULL);

## Kreiranje vanjskih ključeva
Nakon kreiranja tablica, bilo je potrebno kreirati vanjske ključeve, a to je odrađeno na idući način:
ALTER TABLE proizvodi ADD CONSTRAINT kata_pro_vrs_pro_fk FOREIGN KEY ( vrsta_proizvoda_id ) REFERENCES vrsta_proizvoda ( id );

ALTER TABLE kontakt ADD CONSTRAINT kontakt_vrsta_kontakta_fk FOREIGN KEY ( vrsta_kontakta_id ) REFERENCES vrsta_kontakta ( id );

ALTER TABLE poslovni_partner_kontakt ADD CONSTRAINT pos_par_kon_kon_fk FO- REIGN KEY ( kontakt_id ) REFERENCES kontakt ( id );

ALTER TABLE poslovni_partner_kontakt ADD CONSTRAINT p_p_kon_p_p_fk FORE- IGN KEY ( poslovni_partner_id ) REFERENCES poslovni_partner ( id );

ALTER TABLE poslovni_partner ADD CONSTRAINT p_p_v_p_p_fk FOREIGN KEY ( vrsta_poslovnog_partnera_id ) REFERENCES vrsta_poslovnog_partnera ( id );

ALTER TABLE proizvodi_sastojci ADD CONSTRAINT s_kat_pro_fk FOREIGN KEY ( proizvodi_id ) REFERENCES proizvodi ( id );

ALTER TABLE proizvodi_sastojci ADD CONSTRAINT pro_sastojci_fk FOREIGN KEY ( sastojci_id ) REFERENCES sastojci ( id );

ALTER TABLE skladiste ADD CONSTRAINT s_katalog_proizvoda_fk FOREIGN KEY ( proizvod_id ) REFERENCES proizvodi ( id );

ALTER TABLE skladiste ADD CONSTRAINT s_sastojci_fk FOREIGN KEY ( sastojci_id ) REFERENCES sastojci ( id );

ALTER TABLE zaposlenik_kontakt ADD CONSTRAINT table_3_zaposlenik_fk FORE- IGN KEY ( zaposlenik_id ) REFERENCES zaposlenik ( id );

ALTER TABLE zaposlenik_kontakt ADD CONSTRAINT zaposlenik_kontakt_kontakt_fk FOREIGN KEY ( kontakt_id ) REFERENCES kontakt ( id );

ALTER TABLE zaposlenik ADD CONSTRAINT z_v_z_fk FOREIGN KEY ( vrsta_zaposlenja_id ) REFERENCES vrsta_zaposlenika ( id );

ALTER TABLE racun ADD CONSTRAINT racun_zaposlenik_fk FOREIGN KEY ( za- poslenik_id ) REFERENCES zaposlenik ( id );

ALTER TABLE racun ADD CONSTRAINT racun_pp_fk FOREIGN KEY ( poslovni_partner_id ) REFERENCES poslovni_partner ( id );

ALTER TABLE racun ADD CONSTRAINT racun_proizvod_fk FOREIGN KEY ( pro- izvod_id ) REFERENCES proizvodi ( id );

ALTER TABLE narudzba ADD CONSTRAINT narudzba_zaposlenik_fk FOREIGN KEY ( zaposlenik_id ) REFERENCES zaposlenik ( id );

ALTER TABLE narudzba ADD CONSTRAINT narudzba_pp_fk FOREIGN KEY ( pos- lovni_partner_id ) REFERENCES poslovni_partner ( id );

ALTER TABLE narudzba ADD CONSTRAINT narudzba_proizvod_fk FOREIGN KEY ( sastojak_id ) REFERENCES sastojci ( id );

