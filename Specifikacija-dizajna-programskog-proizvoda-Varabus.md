<h1 align="center"> Specifikacija dizajna programskog proizvoda Varabus </h1>
<h2 align="center"> Softver za rezervaciju autobusa i pregled autobusnih linija </h2>

<div align="right">
<p> Kolegij: Programsko inženjerstvo </p>

Akademska godina: 2023/2024

Autor: Dino Habijanac

Datum: 21/4/2024
</div>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/usecaseVarabus.png)

1.Dijagram slučajeva korištenja

Dijagram slučaja korištenja sastoji se od prioritetnih korisničkih zahtjeva. Veza `<<include>>` nalazi se između "Unosa podataka o linijama i stanicama" i "Prijava u sustav" jer da bi se mogli unositi podaci korisnik mora biti prijavljen u sustav. Ista stvar vrijedi za "Uređivanje podataka o linijama i stanicama".

### 2.2. Specifikacija slučaja korištenja - Unos i izmjena podataka o autobusnim linijama
#### 2.2.1. Detaljna specifikacija - Unos i izmjena podataka o autobusnim linijama
Naziv | Unos i izmjena podataka o autobusnim linijama                                                     
------|------
Kratki opis | Ovlaštene osobe moraju moći unositi i mijenjati podatke o voznom redu autobusnih linija i popisu stanica linija.                                                                                      
Sudionici | Vlasnik, zaposlenici                                                                                 
Okidači | Ovlaštena osoba pristupa unosu i izmjeni podataka u aplikaciji.                                      
Preduvjet | Ovlaštena osoba je prijavljena u aplikaciju.                                                         
Stanje nakon uspješnog izvršavanja | Podaci su uspješno pohranjeni i vidljivi u aplikaciji.
Iznimke | Unos podataka o postojećoj stanici.                                                                  
Stanje nakon iznimke | Podaci nisu pohranjeni i javlja se poruka pogreške sustava.                                          
Standardni proces  | (1) Ovlaštena osoba odabire unos i izmjenu podataka.<br/>(2) Sustav prikazuje početnu formu za unos podataka.<br/>(3) Ovlaštena osoba pretražuje formu koja joj je potrebna.<br/>(4) Sustav prikazuje forme kako ih ovlaštena osoba pretražuje.<br/>(5) Ovlaštena osoba unosi podatke u odabranu formu.<br/>(6) Sustav dohvaća unesene podatke.<br/>(7) Ovlaštena osoba traži pohranu podataka.<br/>(8) Sustav provjerava ispravnost podataka.<br/>(9) Sustav pohranjuje podatke.<br/>(10) Sustav vraća poruku da je pohrana uspješna.<br/>(11) Sustav vraća početnu formu za unos podataka.                                                 
Alternativni procesi | (1-7) Kao i standardni proces.<br/>(9') Sustav ne pohranjuje podatke.<br/>(10') Sustav vraća poruku pogreške sustava.<br/>(11) Kao i standardni proces.

#### 2.2.2. Skice ekrana uključenih - Unos i izmjena podataka o autobusnim linijama
![Skica1](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio%20(7).png)
![Skica2](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio%20(8).png)
![Skica3](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio.drawio11.png)
![Skica4](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio.drawio12.png)
![Skica5](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio.drawio13.png)

#### 2.2.3. Dijagram slijeda - Unos i izmjena podataka o autobusnim linijama
![Dijagram slijeda](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/UnosSD.png)

3. Dijagram slijeda

U dijagramu slijeda LoginForm predstavlja sustav jer direktno komunicira s vlasnikom. Repozitorij možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja. Baza predstavlja bazu podataka u koju unosimo i mijenjamo željene podatke.
Interakcija započinje tako što Vlasnik odabere formu za unos i izmjenu podataka kako bi unosio nove ili mjenjao postojeće podatke. LoginForm prenosi podatke do Repozitorija koji provjerava ispravnost podataka te uspostavlja vezu s Bazom u koju se oni unose u slučaju ispravnosti podataka. Tada se šalje poruka o uspješnom unosu podataka, a u suprotnom se podaci neće unijeti i stići će poruka za neuspješan unos.

#### 2.2.4. Dijagram aktivnosti - Unos i izmjena podataka o autobusnim linijama
![Dijagram aktivnosti](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/UnosAD.png)

4. Dijagram aktivnosti

U dijagramu aktivnosti uključena su dva sudionika: vlasnik/zaposlenik i sam sustav Varabusa. Okidač slučaja korištenja je vlasnik koji otvara formu za unos podataka i unosi odgovarajuće podatke o autobusnim linijama i stanicama. Sustav preuzima unesene podatke i provjerava njihovu ispravnost. Aktivnost provjere ispravnosti odvija se tako da se dohvaća i ispituje svaki unešeni podatak, a u slučaju da je samo jedan podatak neispravan, sustav će označiti da je unos neispravan i aktivnost će završiti. Inače ako su svi podaci ispravni unos je također ispravan i tu aktivnost završava. Ako je pri završetku aktivnosti ustanovljeno da je unos neispravan sustav će prikazati poruku o neuspješnoj pohrani podataka, a u suprotnom će ih pohraniti i poslati poruku da je pohrana bila uspješna.

#### 2.2.5. Dijagram klasa - Unos i izmjena podataka o autobusnim linijama
![Dijagram klasa](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/UnosCD.png)

5. Dijagram klasa

Dijagram klasa sastoji se od 6 klasa. Klasa Osoba je generalizacija klase Vlasnik. Između klase Vlasnik i FormaUnos i klasa Repozitorij i FormaUnos imamo vezu agregacije jer se između njih samo dohvaćaju podaci, a između klasa Stanica i Repozitorij te VozniRed i Repozitorij imamo vezu kompozicije jer se u klasi Repozitorij stvaraju instance objekta klasa VozniRed i Stanica.

### 3.1. Specifikacija slučaja korištenja - Rezervacija i plaćanje karte
#### 3.3.1. Detaljna specifikacija - Rezervacija i plaćanje karte
Naziv | Rezervacija i plaćanje karte.                                                                      
------|------
Kratki opis | Korisnici aplikacije moraju moći samostalno rezervirati i platiti kartu sa željenog polazišta do željenog odredišta u aplikaciji.                                                                                       
Sudionici | Korisnici                                                                                  
Okidači | Korisnik pristupa rezervaciji karte u aplikaciji.                                       
Preduvjet | Postoje podaci o rezervaciji karte.                                                           
Stanje nakon uspješnog izvršavanja | Sustav vraća poruku da je rezervacija karte uspješna i šalje podatke o karti na e-mail korisnika koji ju je rezervirao.
Iznimke | Unos netočnih podataka za plaćanje karticom ili unos neispravnog e-maila.                    
Stanje nakon iznimke | Karta nije rezervirana i sustav vraća poruku pogreške.                                          
Standardni proces  | (1) Korisnik odabire rezervaciju karte.<br/>(2) Sustav prikazuje formu za odabir podataka.<br/>(3) Korisnik pretražuje podatke i bira željeno polazište i odredište.<br/>(4) Sustav prikazuje odabrane podatke i cijenu putovanja.<br/>(5) Korisnik odabire plaćanje karte.<br/>(6) Sustav prikazuje formu za unos e-maila i podataka s kartice.<br/>(7) Korisnik upisuje svoj e-mail i podatke s kartice te potvrđuje njihovu ispravnost.<br/>(8) Sustav vraća poruku da je transakcija uspješna, šalje korisniku kartu na e-mail i vraća korisnika na početnu formu za rezervaciju karte.                                                 
Alternativni procesi | (1-7) Kao i standardni proces.<br/>(8') Sustav vraća poruku pogreške o neuspjeloj transakciji i vraća korisnika na početnu formu za rezervaciju karte. 

#### 2.3.2. Skice ekrana uključenih - Rezervacija i plaćanje karte
![Skica6](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio%20(5).png)
![Skica7](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/VARABUSdrawio.drawio10.png)

#### 2.3.3. Dijagram slijeda - Rezervacija i plaćanje karte
![Dijagram slijeda](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/RezervacijaSD.png)

7. Dijagram slijeda

U dijagramu slijeda LoginForm predstavlja sustav jer direktno komunicira s korisnikom. Repozitorij možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja. Baza predstavlja bazu podataka u koju unosimo i mijenjamo željene podatke.
Interakcija započinje tako što korisnik odabere rezervaciju karata u aplikaciji povodom čega će sustav korisniku prikazati formu za odabir polazišta i odredišta. Nakon što su podaci izabrani, LoginForm prenosi podatke do Repozitorija koji će izračunati cijenu karte. Zatim korisnik odabire gumb za plaćanje karte te unosi podatke: svoj e-mail i podatke s kartice. LoginForm prenosi podatke do Repozitorija koji uspostavlja vezu s Bazom i provodi transakciju. U slučaju uspješne transakcije vraćena je poruka o uspješnoj transakciji i karta je poslana na mail korisnika, a u suprotnom se javlja poruka greške sustava.

#### 2.3.4. Dijagram aktivnosti - Rezervacija i plaćanje karte
![Dijagram aktivnosti](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/RezervacijaAD.png)

8. Dijagram aktivnosti

U dijagramu aktivnosti uključena su dva sudionika: korisnik i sam sustav Varabusa. Okidač slučaja korištenja je korisnik koji otvara rezervaciju karte i odabire polazište i odredište. Sustav izračunava cijenu karte, korisnik nastavlja do plaćanja te unosi odgovarajuće podatke s kartice nakon što mu je sustav prikazao formu. Slijedi obrada transakcije poslije koje sustav zavisno do ishoda transakcije šalje poruku o uspješnosti ili neuspješnosti transakcije. Ukoliko je uspješna karta je poslana na mail korisnika.

#### 2.3.5. Dijagram klasa - Rezervacija i plaćanje karte
![Dijagram klasa](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/RezervacijaCD.png)

9. Dijagram klasa

Dijagram klasa sastoji se od 6 klasa. Klasa Osoba je generalizacija klase Korisnik. Između klase Korisnik i FormaRezervacija i klasa Transakcija i FormaRezervacija imamo vezu agregacije jer se između njih samo dohvaćaju podaci, a između klasa Stanica i Transakcija te VozniRed i Transakcija imamo vezu kompozicije jer se u klasi Transakcija stvaraju instance objekta klasa VozniRed i Stanica.

### 2.4. Kompletan dijagram klasa
![Kompletan dijagram klasa](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/KompletCD.png)

10. Kompletan dijagram klasa

### 2.5. Kompletan model podataka (ERA dijagram)
![Kompletan model podataka](https://github.com/foivz/pi2024-zadace-DinoHabijanac/blob/master/Documentation/ERD.png)

11. Kompletan model podataka

U kompletnom modelu podataka imamo pet jakih entiteta. Jedan Vlasnik može imati jednu ili više Formu Unosa, kao što i jedan Korisnik može imati jednu ili više Formi Rezervacije.