|Rbr.|Naziv poglavlja|Upute
|----|---------------|-----
|2.|Općeniti opis|
|2.1.|Perspektiva proizvoda| Softversko rješenje treba biti u potpunosti neovisno o postojećem sustavu. Vanjski sustavi i softveri koje softversko rješenje koristi su npr C#, .NET Framework 4.8, Microsoft SQL... Potrebno je izgraditi softversko rješenje koje će pomoći nastavnicima u praćenju rada studenata (automatizirani izvještaji, prilagodba u slučaju izmjena, automatizacija određenih radnji, unos bodova, broja dolazaka itd.). 
|2.2.|Funkcije proizvoda| Funkcije proizvoda su: Praćenje rada i vrednovanje studenata; Automatizacija procesa praćenja rada; Definiranje modela praćenja; Definiranje bodovne skale; Mogućnost prilagodbe modelu praćenja; Ograničen pristup evidenciji (samo nastavnici smiju vidjeti); Jednostavna i brza obrada podataka; Generiranje detaljnih rezultata i izvještaja.
|2.3.|Karakteristike korisnika| Korisnici koji će koristiti ovo softversko rješenje su nastavnici koji zbog velikog broja studenata imaju problem s korištenjem dosadašnjeg tabličnog kalkulatora iz razloga što se stvara mnogo grešaka. Korisnicima je važno zaštititi podatke i osigurati ih tako da se stvori ograničen pristup evidenciji. Također, potrebna je prilagodba studentima i fleksibilnost zbog mogućih promjena u modelu praćenja te što lakši i brži proces evidencije. Na temelju evidencije se generira krajnji rezultat studenta. 
|2.4.|Ograničenja| Ograničenja za softversko rješenje su ponajviše vezana za zaštitu podataka jer su podaci kojima softver upravlja osjetljivi i privatni, stoga bi se trebalo prilagoditi tim zahtjevima te zahtjevima GDPR-a (Opća uredba o zaštiti podataka). Pristup podacima bi trebao biti ograničen samo na nastavnike koji su ovlašteni za to. Također, softver bi trebao biti usklađen sa postojećim sustavima za praćenje rada studenata koji se koriste na FOI-ju (ISVU, ELF, FOI Nastava). Potrebno je uzeti u obzir i na kojim će se uređajima koristiti softver zbog memorije, baterije i procesora.
|2.5.|Pretpostavke i ovisnost| Zakonska regulativa se ponekada može izmijeniti što će zahtijevati izmjenu definiranih zahtjeva u softverskom rješenju. Nova verzija API-ja kojeg koristi ovo softversko rješenje, model praćenja, način bodovanja te broj studenata mogu izmijeniti postojano rješenje. Otvorena pitanja koja se mogu pojaviti se uglavnom odnose na ograničenja softvera npr. kako bismo mogli ograničiti pristup na samo ovlaštene nastavnike, kako izmijeniti softver, kako identificirati korisnike, kako osigurati zaštitu podataka, kako generirati izvještaje za studente...
|3.|Funkcionalni zahtjevi| Funkcionalni zahtjevi za softversko rješenje (detaljniji opis Funkcija proizvoda iz točke 2.2.): 1. Praćenje rada i vrednovanje studenata - evidencija bodova, ocjenjivanje, evidencija dolazaka, aktivnost na nastavi, predaje zadaća ili projekata; 2. Automatizacija procesa praćenja rada - prelazak sa tabličnog kalkulatora na novi softver, automatizacija radnji koje se ne mogu automatizirati u tabličnom kalkulatoru (izvještaji, procedure postavljanja kalkulatora, prilagodba na promjene...); 3. Definiranje modela praćenja - softversko rješenje omogućuje nastavnicima da se definiraju elementi modela praćenja uz uvjete koje student mora ispuniti kako bi ili stekao pravo na ocjenu putem kontinuiranog praćenja ili ostvario pravo izlaska na ispit (potpis), te mogućnost izmjene modela praćenja; 4. Definiranje bodovne skale - softver omogućuje nastavnicima da lako definiraju bodovnu skalu koja je povezana sa elementima modela praćenja što omogućuje pretvorbu bodova u ocjene; 5. Mogućnost prilagodbe modelu praćenja - prilagodba i fleksibilnost zbog npr. promjena u bodovnoj skali ili modelu praćenja; 6. Ograničen pristup evidenciji - zbog povjerljivosti i zaštiti podataka, potrebno je ograničiti pristup na samo za to ovlaštene nastavnike; 7. Jednostavna i brza obrada podataka - brži unos studenata (npr. mogu se izvesti iz drugog sustava (ISVU)), praćenje rada nastavnika, generiranje prijedloga ocjene na temelju bodovne skale i ostvarenih bodova uz mogućnost da nastavnik unese konačnu odluku; 8. Generiranje detaljnih rezultata i izvještaja - detaljan popis studenata koji su ostvarili ocjenu putem kontinuiranog praćenja, popis studenata koji imaju, odnosno nemaju pravo izlaska na ispit (potpis) na kolegiju. U sljedećim tablicama su prikazani detaljnije opisani zahtjev. 

|Identifikator| 1
|----|---------------
|Zahtjev| Sustav će omogućiti praćenje rada i vrednovanje studenata uz potrebu za jakim sustavom autorizacije.
|Obrazloženje| Zahtjev je potreban jer bi se, za razliku od tabličnih kalkulatora, njime mogla postići lakša evidencija bodova, ocjenjivanje, evidencija dolazaka, aktivnost na nastavi, predaje zadaća ili projekata...
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je testirati nekoliko puta svaki element praćenja (npr. za "Aktivnost na nastavi" unijeti nasumičan broj bodova te provjeriti je li se ispravno sprema u sustav). Ukoliko se javi pogreška, potrebno je poboljšati tu funkcionalnost.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 2
|----|---------------
|Zahtjev| Sustav će omogućiti automatizaciju procesa praćenja rada uz detaljno planiranje i procjenu potreba i resursa prije implementacije.
|Obrazloženje| Zahtjev je potreban jer bi se njime postigla automatizacija radnji koje se ne mogu automatizirati u tabličnom kalkulatoru (izvještaji, procedure postavljanja kalkulatora, prilagodba na promjene...)
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je testirati softver tako što bismo za npr. nekoliko automatski generiranih izvještaja provjerili ručno jesu li podaci točno ispisani. Ukoliko se javi pogreška, potrebno je poboljšati tu funkcionalnost.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 3
|----|---------------
|Zahtjev| Sustav će omogućiti definiranje modela praćenja uz usklađenost s relevantnim pravnim i etičkim standardima
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo nastavnicima da definiraju elemente modela praćenja uz uvjete koje student mora ispuniti kako bi ili stekao pravo na ocjenu putem kontinuiranog praćenja ili ostvario pravo izlaska na ispit (potpis), te mogućnost izmjene modela praćenja.
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je npr. usporediti model s postojećim podacima kako bi se utvrdilo je li model valjan, kakva mu je kvaliteta i točnost...
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 4
|----|---------------
|Zahtjev| Sustav će omogućiti definiranje bodovne skale uz fiksnu granicu određenu sustavom ocjenjivanja (100 bodova).
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo nastavnicima da lako definiraju bodovnu skalu koja je povezana sa elementima modela praćenja što bi omogućilo pretvorbu bodova u ocjene.
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je provjeriti je li se koristi na jednak način za sve ocjene i daje li pouzdane i točne ocjene.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 5
|----|---------------
|Zahtjev| Sustav će omogućiti prilagodbu modelu praćenja uz dostupnost podataka i ograničenost resursa.
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo laku i brzu prilagodbu i fleksibilnost zbog npr. promjena u bodovnoj skali ili modelu praćenja.
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je npr. u model unositi različite ulazne podatke i uvjete kako bi se provjerilo je li model sposoban prilagoditi se promjenama.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 6
|----|---------------
|Zahtjev| Sustav će omogućiti ograničen pristup evidenciji uz potrebu za jakom autorizacijom i zaštitom podataka.
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo ograničenje pristupa na samo za to ovlaštene nastavnike zbog povjerljivosti i zaštite podataka.
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je koristeći odgovarajuće tehnološke i organizacijske mjere provjeriti je li pristup ograničen na samo ovlaštene osobe koje imaju pravo pristupa.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 7
|----|---------------
|Zahtjev| Sustav će omogućiti jednostavnu i brzu obradu podataka uz dostupnost resursa, odgovarajuću tehnologiju i poštivanje zakonskih i etičkih propisa.
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo brži unos studenata (npr. mogu se izvesti iz drugog sustava (ISVU)), praćenje rada nastavnika, generiranje prijedloga ocjene na temelju bodovne skale i ostvarenih bodova uz mogućnost da nastavnik unese konačnu odluku...
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je provjeriti dostupnost odgovarajuće tehnologije za obradu podataka, provjeriti poštivanje zakonskih i etičkih propisa jer se radi o osjetljivim podacima te provjeriti brzinu i učinkovitost obrade podataka.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator| 8
|----|---------------
|Zahtjev| Sustav će omogućiti generiranje detaljnih rezultata i izvještaja uz osiguranu učinkovitost u kraćem vremenskom razdoblju.
|Obrazloženje| Zahtjev je potreban jer bi softversko rješenje omogućilo detaljan popis studenata koji su ostvarili ocjenu putem kontinuiranog praćenja, popis studenata koji imaju, odnosno nemaju pravo izlaska na ispit (potpis) na kolegiju.
|Način provjere| Kako bismo provjerili je li zahtjev ispunjen, potrebno je usporediti generirane podatke s izvornim podacima kako bi se utvrdila njihova točnost ili provjeriti razumljivost izvještaja tako što bi se izvještaji prikazali različitim osobama i zatim provjeriti jesu li te osobe mogle razumjeti i koristiti određeni izvještaj.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/Porijeklo| Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 