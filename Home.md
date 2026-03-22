# SPECIFIKACIJA SOFTVERSKIH ZAHTJEVA ZA UPRAVLJANE RADNIM NALOZIMA

#### Kolegij: Programsko inženjerstvo
#### Akademska godina: 2025./2026.
#### Autor: Karlo Kotaršćak
#### Datum: 23.3.2026.



## 1. Uvod
### 1.1. Svrha

Svrha SRS dokumenta je ukazati na potrebu za izradu softvera koji će olakšati poduzeću unos potrebnih podataka i automatsku izradu radnog naloga za određenog servisera. Dokument želi prikazati problem kako bi pomogao poduzeću ubrzati proces izrade radnih naloga i povećati njihovu jednostavnost. Ciljana skupina specifikacije zahtjeva, tj. ciljana skupina čitatelja ovog dokumenta su projektni menadžeri, programeri koji će pokušati naći softversko rješenje i voditelji u poduzeću koji se bave radnim nalozima. 

### 1.2. Opseg

Softversko rješenje se razvija kao potpuno novi interni sustav za tvrtku koja se bavi servisiranjem veš mašina. Novi bi sustav zamijenio stari način ručne izrade papirnatih radnih naloga sa sustavom za digitalne radne naloge. Naziv softverskog rješenja je RNSVM 1.0 (Radni nalog za servis veš mašina). Razlog izrade softvera je trenutni način izrade radnih naloga koji je spor i skloniji greškama nego digitalni način. Stoga novi sustav bi trebao popraviti brzinu obrade podataka, smanjiti broj grešaka, popraviti praćenje statusa kao na primjer obavještavanje voditelja o tome kada pokrenuti fakturiranje. Sustav bi koristili voditelji i radnici, odnosno serviseri veš mašina. 
Sustav bi radio unos i generiranje radnih naloga, upravljanje korisnicima, upravljanje kataloškim podacima u softveru, upravljanje serviserima, dijelovima (voditelj), praćenje statusa radnog naloga (Izdano -> U tijeku -> Dovršeno -> Fakturirano), filtriranje naloga po statusu, obavještavanje za dovršene naloge. Sustav ne bi uključivao online plaćanje i samostalnu izradu svog korisničkog računa, zbog neovlaštenog prijavljivanja u sustav. Dobrobiti koje bi sustav donio su brzina i jednostavnost procesa izrade radnih naloga, bolja preglednost i manji broj mogućih greška.

### 1.3. Definicije, akronimi i skraćenice

* RNSVM 1.0 - naziv softverskog rješenja, kratica za "Radni Nalog za Servis Veš Mašina"
* SRS dokument - dokument koji opisuje zahtjeve
* Radni nalog - službeni dokument tvrtke koji opisuje detalje vezane uz zadatak održavanja, jasne upute za tehničare
* Voditelj - osoba koja upravlja radnim procesom 
* Serviser - stručna osoba obavlja popravke i održavanje stroja
* Status naloga - trenutačna faza u ciklusu
* * Izdano - nalog je dodijeljen i napravljen
* * U tijeku - u procesu servisa
* * Dovršeno - servis je završen
* * Fakturirano - račun je izdan
* Kataloški podaci - skup informacija o pojedinim proizvodima

### 1.4. Reference

* Primjer postojećeg radnog naloga
* Dokument opisa problemske domene

### 1.5. Struktura dokumenta

U **drugom** poglavlju stavljamo u kontekst RNSVM 1.0, razumijevanje njegovih osnovnih funkcionalnosti. Također uključujemo korisnike, ograničenja i pretpostavke. Cilj poglavlja je čitatelju približiti razumijevanje sustava bez ulasaska u njegove tehničke detalje.

U **trećem** poglavlju detaljno definiramo funkcionalne zahtjeve RNSVM 1.0 sustava. Svaki zahtjev opisuje jednu konkretnu funkcionalnost tog sustava koja sadrži obrazloženje, način provjere, prioritet zahtjeva i izvore, odnosno porijeklo zahtjeva. Svaki zahtjev sadrži i svoj identifikator kako bi se moglo lakše pratiti kroz razvoj i testiranje.

U **četvrtom** poglavlju definiramo nefunkcionalne zahtjeve RNSVM 1.0 sustava. Ti zahtjevi opisuju nam kvalitetu sustava, izgled, upotrebljivost, performanse, okruženje i sigurnost samog sustava, a njegove funkcionalnosti se u ovom poglavlju ne opisuju. 

U **petom** poglavlju prikazujemo skice korisničkog sučelja RNSVM 1.0 sustava. Skice služe za vizualizaciju funkcionalnosti i interakcije korisnika sa samim sustavom. 




## 2. Općeniti opis
### 2.1. Perspektiva proizvoda

Sustav RNSVM 1.0 predstavlja samostalno softversko rješenje koje je zamjena za postojeći papirnati način izrade, izdavanje i obrade radnih naloga u poduzeću za servisiranje veš mašina. Trenutno se u poduzeću ručno ispunjavaju radni nalozi. Softversko rješenje bi bilo napravljeno na način da bi moglo koristiti vanjske sustave i softver. Na primjer, sustav bi koristio standardne softverske tehnologije koje uključuju DBMS, sustav za upravljanje bazom podataka za pohranu podataka o radnim nalozima i korisnicima, operacijski sustav Windows i implementirala bi se kao web aplikacija tako da bi se moglo pristupiti putem web preglednika. Sustav bi se koristio na računalima pa nije potreban poseban hardver ili komunikacijske tehnologije već bi se oslanjao na mrežu za razmjenu podataka.

### 2.2. Funkcije proizvoda

Budući korisnici poduzeća servisiranja veš mašina od softverskog rješenja RNSVM 1.0 očekuju sljedeće mogućnosti: 
* Autentifikacija korisnika
* Upravljanje korisnicima sustava
* Kreiranje i upravljane radnim nalogom
* Pregled radnog naloga i filtriranje po statusu radnog naloga
* Praćenje i promjena statusa radnog naloga, uključujući napomene
* Generiranje izvještaja o fakturiranim radnim nalozima 
* Upravljanje kataloškim podacima
* Pregled vizualnog kalendara radnih naloga
* Opcija predviđanja trajanja servisa na temelju statistike prethodnih servisa

### 2.3. Karakteristike korisnika

Korisnici koji će koristiti softversko rješenje RNSVM 1.0 su voditelji u poduzeću za servis veš mašina. S obzirom da je voditelj korisnik s administrativnim ovlastima u sustavu, njegove odgovornosti su upravljanje korisnicima, kreiranje i dodjela radnih naloga, upravljanje kataloškim podacima i fakturiranje radnih naloga. Također i serviseri će biti korisnici softverskog rješenja, ali ne u administrativnoj ulozi. Njihova uloga biti će pregledati radne naloge, ažurirati status tih radnih naloga i unositi podatke. Razlika između ta 2 korisnika je u tome što voditelji će koristiti to softversko rješenje za upravljanje sustavom i imat će širi spektar funkcionalnosti sustava, dok će serviseri koristiti sustav za izvršavanje servisa. 

### 2.4. Ograničenja

Sustav RNSVM 1.0 podrazumijeva rad s podacima o korisnicima, klijentima i izvršenim servisima, zbog čega je potrebno osigurati zaštitu osobnih podataka u skladu s važećim propisima, uključujući GDPR. Pristup podacima mora biti omogućen samo ovlaštenim korisnicima putem odgovarajuće autentifikacije i autorizacije. Sustav se koristi računalima pa se ne očekuju hardverska ograničenja, ali potrebno je osigurati stabilan internet za ispravan rad sustava. Također, potrebno je osigurati pouzdan rad sustava odnosno spriječiti gubitak podataka.

### 2.5. Pretpostavke i ovisnosti 

Poslovni proces servisiranja veš mašina unaprijed je definiran i ne očekuju se promjene tokom razvoja sustava RNSVM 1.0, pa se zato ne predviđaju izvanredne promjene funkcionalnih zahtjeva. Pretpostavlja se da tehnološka rješenja kao što su baze podataka i platforma ostati stabilne tijekom razdoblja izrade te se ne očekuju promjene koje bi utjecale na zahtjeve.

### 2.6. Ostalo

Nema potrebe za elaboracijom dodatnih aspekata. 

## 3. Funkcionalni zahtjevi
Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-1| Sustav će omogućiti pristup samo zaposlenicima| Sustav osigurava sigurnost podataka i pristup.| Upisom ispravnih korisničkih podataka treba se omogućiti rad u sustavu. U slučaju da korisnik nema korisničke podatke i pristup, on ne može nastaviti rad u sustavu.| 1| Baza zaposlenika

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-2| Sustav će omogućiti voditelju kreiranje i uređivanje korisničkih računa | Osoba ne može samostalno kreirati račun nego mora postojati račun voditelja koji može dodavati ostale voditelje| Sustav provjerava identitet voditelja tako što se on prijavi sa svojim korisničkim imenom i lozinkom| 1 | Baza zaposlenika

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-3| Sustav će omogućiti kreiranje, uređivanje i upravljanje radnim nalogom| Proces izrade radnog naloga se digitalizira i smanjuje se broj pogrešaka u papirnatome obliku| Voditelj kreira radni nalog i provjerava je li radni nalog dostupan serviseru | 1| Poslovni zahtjevi

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-4| Sustav će omogućiti pregled radnog naloga i filtriranje radnog naloga po statusu| Serviseru mora biti dostupan pregled statusa radnog naloga i lakša raspoređenost putem filtriranja | Serviser pregledava radni nalog i dostupna mu je opcija filtriranja statusa radnog naloga (Izdano, U tijeku, Dovršeno, Fakturirano) | 1 | Poslovni zahtjevi

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-5| Sustav će omogućiti praćenje radnog naloga i njegovo ažuriranje, uključujući napomene | Serviseru je dostupno mijenjati sadržaj radnog naloga i njegov status te omogućuje praćenje stvarnog stanja servisa. Također može dopisivati napomene | Serviser nakon obavljenog posla može ažurirati u sustavu status radnog naloga i može pratiti ostale radne naloge. Također može ostaviti napomene poput "OK", "ZAMJENA" i "NOVO + ZAMJENA" koje se odnose na rezervne dijelove| 1| Poslovni zahtjevi

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-6| Sustav će omogućiti generiranje izvještaja o fakturiranim radnim nalozima | Na temelju fakturiranih radnih naloga voditelj može napisati izvještaj za lakši pregled radnih naloga| Provjerava se usklađenost podataka u izvještajima i radnim nalozima | 2 | Poslovni zahtjevi

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-7| Sustav će omogućiti upravljanje kataloškim podacima | Voditelj ažurira podatke u softveru za dijelove i službena vozila | Voditelj dodaje, briše i uređuje stanje dijelova i službenih vozila koji su onda dostupni na sustavu| 2 | Poslovni zahtjevi

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-8| Sustav će omogućiti pregled vizualnog kalendara radnih naloga| Olakšava se prikaz aktivnosti i lakše planiranje za servisera | Sustav automatski generira kalendar s bojama prema statusu radnog naloga. Crvena boja označava da je radni nalog izdan, narančasta označava da je radni nalog u tijeku, žuta označava da je dovršeno, a zelena da je fakturirano | 3 | Zahtjevi servisera

Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor
-|-|-|-|-|-
FZ-9| Sustav će omogućiti predviđanje trajanja servisa na temelju prethodnih sličnih servisa | Bolji raspored servisa i organizacija servisera | Serviser nakon što obavi servis zapisuje trajanje servisa te se prema tome izračunava prosječno vrijeme potrebno za određeni servis| 3 | Zahtjevi servisera

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera bit će realizirani zahtjevi s najvećim prioritetom. To su:
* **FZ-1** - Sustav će omogućiti pristup samo zaposlenicima
* **FZ-2** - Sustav će omogućiti voditelju kreiranje i uređivanje korisničkih računa 
* **FZ-3** - Sustav će omogućiti kreiranje, uređivanje i upravljanje radnim nalogom
* **FZ-4** - Sustav će omogućiti pregled radnog naloga i filtriranje radnog naloga po statusu
* **FZ-5** - Sustav će omogućiti praćenje radnog naloga i njegovo ažuriranje, uključujući napomene 
* **FZ-6** - Sustav će omogućiti generiranje izvještaja o fakturiranim radnim nalozima
* **FZ-7** - Sustav će omogućiti upravljanje kataloškim podacima | Voditelj ažurira podatke u softveru za dijelove i službena vozila 

U idućim verzijama softvera planirano je: 
* **FZ-8** - Sustav će omogućiti pregled vizualnog kalendara radnih naloga| Olakšava se prikaz aktivnosti i lakše planiranje za servisera
* **FZ-9** - Sustav će omogućiti predviđanje trajanja servisa na temelju prethodnih sličnih servisa 

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera

* **NFZ-1** - Sustav će interakciju s korisnikom provoditi putem grafičkog sučelja
* **NFZ-2** - Sustav će vizualno razlikovati statuse radnih naloga korištenjem različitih boja

### 4.2. Upotrebljivost softvera

* **NFZ-3** - Sustav će ponuditi mehanizme za smanjenje pogrešaka pri unosu podataka
* **NFZ-4** - Sustav će omogućiti jednostavno korištenje za olakšavanje prilikom rada 

### 4.3. Performanse softvera

* **NFZ-5** - Sustav će omogućiti vrijeme odaziva za korisničke aktivnosti unutar 3 sekunde u dobrim uvjetima rada
* **NFZ-6** - Sustav će biti dostupan 24 sata dnevno kroz cijelu godinu
* **NFZ-7** - Sustav će omogućiti rad minimalno 10 korisnika bez pada performansi

### 4.4. Izvođenje softvera i okruženje

* **NFZ-8** - Sustav će raditi na računalima s instaliranim Windows operacijskim sustavom te putem web preglednika

### 4.5. Sigurnost i privatnost

* **NFZ-9** - Sustav će osigurati zaštitu podataka u skladu s GDPR-om
* **NFZ-10** - Sustav će osigurati pristup podacima samo ovlaštenim korisnicima u skladu s njihovim ovlastima

### 4.6. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva. 

## 5. Skice zaslona

### 5.1. Skica zaslona za prijavu u sustav
![prijava u sustav](https://github.com/user-attachments/assets/3dee53c2-8a52-4e02-8440-47b65e68ada8)

### 5.2. Skica zaslona pregleda radnih naloga (početni ekran voditelja)
![pregled radnih naloga voditelja](https://github.com/user-attachments/assets/73d4a42a-0c08-4147-bb13-804f15b7e7a2)

### 5.3. Skica zaslona kreiranja radnog naloga
![kreiranje radnog naloga](https://github.com/user-attachments/assets/94555dfd-2970-4448-9c79-63160f2b4427)

### 5.4. Skica zaslona pregleda radnih naloga (početni ekran servisera)
![pregled aktivnih radnih naloga servisera](https://github.com/user-attachments/assets/f706617d-e179-4306-aebc-1205f3299045)


