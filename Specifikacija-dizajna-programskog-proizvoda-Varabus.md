<h1 align="center"> Specifikacija dizajna programskog proizvoda Varabus </h1>
<h2 align="center"> Softver za rezervaciju autobusa i pregled autobusnih linija </h2>

<div align="right">
<p> Kolegij: Programsko inženjerstvo </p>

Akademska godina: 2023/2024

Autor: Dino Habijanac

Datum: 21/4/2024
</div>

## 2.1. Opis slučajeva korištenja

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
