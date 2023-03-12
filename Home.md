
# Perspektiva Proizvoda
Aplikacija bi bila povezana sa ISVU sustavom iz koje može dohvatiti sve studente koji su upisali navedeni kolegij. Primarna funkcija ove aplikacije je riješiti niz problema koji se javljaju kod korištenja tabličnog kalkulatora, kao što su zahtjevna procedura postavljanja za svaku akademsku godinu, složena prilagodba u slučaju izmjena kod modela praćenja, nedostatak automatiziranih izvještaja itd. 
# Funkcije proizvoda
  *  Ograničeni pristup evidenciji (samo nastavnici)
  *  Evidencija bodova za svaki element praćenja za svakog studenta, zajedno sa podacima nastavnika koji je unio bodove
  *  Popis studenata koji nisu ostvarili uvjete za potpis prije otvaranja roka za kontinuirano praćenje.
  *  Prikaz detaljnih rezultata kontinuiranog praćenja za sve studente koji su ostvarili pravo na potpis, za potrebe upisa ocjene/provedbe usmenog ispita na roku za kontinuirano praćenje.
  *  Uvoz studenata iz ISVU sustava
  *  Mogućnost promjene modela praćenja i bodovne skale.
  *  Automatski prijedlog ocjene, o kojoj odlučuje nastavnik
  *  Generiranje potrebnih izvještaja
  
  
 

  
# Funkcionalni zahtjevi
**Identifikator**|**Zahtjev**|**Obrazloženje**| **Način provjere**|**Prioritet**|**Izvor**|
-|-|-|-|-|-|
FZ-1|Sustav će omogućiti pristup evidenciji samo nastavnicima kolegija |Kako bi podaci studenata ostali privatni, pristup evidenciji će se omogućiti SAMO nastavnicima kolegija|Prijava nastavnika / vanjskog korisnika kojemu nije dodjeljena mogućnost prijave u sustav|1|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-2|Sustav će omogućiti unos evidencije bodova za kolegij |Radi unosa bodova za svaki element praćenja za svakog studenta, te prikaz nastavnika koji je unio te bodove.|Unos bodova u sustav, provjera unesenih bodova i podaci o nastavniku koji je unio bodove|1|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-3|Sustav će omogućiti prikaz studenata koji nisu ostavrili potpis |Radi upisa zabrane potpisa u ISVU sustav|Odabrati opciju koja filtrira listu i otvara novi prozor gdje su prikazani studenti bez prava na potpis|1|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-4|Sustav će omogućiti detaljan prikaz kontinuiranog praćenja za studente sa ostavrenim uvjetom za potpis|Radi upisa ocjene / provedbe usmenog ispita|Odabrati opciju koja filtrira listu i otvara novi prozor gdje su prikazani studenti sa pravom na potpis|1|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-5|Sustav će omogućiti uvoz studenata iz ISVU sustava koji su upisali kolegij|Radi izbjegavanja ručnog unošenja svakog studenta |Uvesti studente u sustav|1|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-6|Sustav će omogućiti mogućnost promjene modela praćenja za kolegij|Kako bi se nastavnicima omogućilo izmjene u modelu praćenja |Unos promjene (broj mogućih izostanaka, broj bodova, itd.) kod modela praćenja|2|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-7|Sustav će omogućiti automatski prijedlog ocjene |Radi brže povratne informacije o uspješnosti studenata na kolegiju|Ispis ocjene kod svakog studenta |2|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-8|Sustav će omogućiti prikaz izvještaja |Radi informiranja nastavnika o napretku studenata ili drugih potreba|Zatražiti novi generirani izvještaj  |2|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|
FZ-9|Sustav će omogućiti skupni unos studenata |Radi bržeg unosa studenata koji su upisali kolegij|Evidentirati više studenata odjednom  |3|Korisnički zahtjevi za Softver za evidenciju provedbe modela praćenja na kolegiju - Programsko inženjerstvo|


