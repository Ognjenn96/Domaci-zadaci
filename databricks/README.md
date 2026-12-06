# Medallion arhitektura - BrzaKorpa

## Bronze sloj

Podaci se preuzimaju iz dnevnih CSV fajlova sa dostavama koji se nalaze u Volume-u u Databricks-u. Ucitavaju se i sifarnici zona dostave i kurirskih sluzbi. Podaci se cuvaju u izvornom obliku, bez ciscenja i uklanjanja duplikata.

Prilikom ucitavanja dostava dodaju se dve kolone:

- `izvorni_fajl` - naziv fajla iz kojeg je podatak ucitan;
- `ucitano_u` - datum i vreme ucitavanja podataka.

Na ovaj nacin uvek mozemo da proverimo odakle je podatak stigao i da ponovimo obradu ako dodje do greske.

## Silver sloj

U ovom sloju se podaci iz Bronze sloja ciste i pripremaju za dalju obradu. Planirana pravila su:

- Uklanjanje duplikata tako da svaka dostava ima jedinstven `delivery_id`.
- Uklanjanje dostava sa negativnom cenom dostave.
- Zamena praznog broja paketa vrednoscu 1 i uklanjanje redova sa brojem paketa manjim ili jednakim 0.
- Uklanjanje dostava kod kojih je udaljenost manja ili jednaka 0 ili veca od 100 km.
- Uklanjanje dostava kod kojih je vreme predaje pre ili jednako vremenu preuzimanja.
- Pretvaranje kolona u odgovarajuce tipove podataka (brojevi, datumi i vreme).
- Dodavanje kolone `trajanje_min`, koja predstavlja trajanje dostave u minutima.

Ocisceni podaci mogu se povezati sa sifarnicima zona i kurirskih sluzbi pomocu odgovarajucih ID kolona.

## Gold sloj

U Gold sloju se podaci iz Silver sloja grupisu i pripremaju za izvestaje.

### 1. dostave_po_danu

Tabela bi sadrzala sledece kolone:

- `dan`
- `broj_dostava`
- `ukupna_vrednost`

**Poslovno pitanje:** Kojim danima BrzaKorpa ima najvise dostava i kolika je ukupna vrednost porudzbina po danu?

**Granularnost:** Jedan red predstavlja jedan dan. Ovu granularnost sam izabrao jer omogucava poredjenje dnevnih rezultata i pracenje promena tokom meseca. Sabiranjem broja dostava i vrednosti porudzbina mogu se dobiti rezultati po nedeljama i mesecima. Tabela se moze povezati sa tabelom kalendara preko datuma. Iz nje se ne mogu dobiti podaci o pojedinacnim dostavama ili gradovima.

### 2. dostave_po_regionu

Tabela bi sadrzala sledece kolone:

- `region`
- `courier_id`
- `sluzba`
- `broj_dostava`
- `prosecno_trajanje_min`
- `broj_kasnih`
- `procenat_kasnih`

**Poslovno pitanje:** Koja kurirska sluzba najvise kasni u kom regionu i koliko u proseku traju njene dostave?

**Granularnost:** Jedan red predstavlja jednu kurirsku sluzbu u jednom regionu za posmatrani period. Ovu granularnost sam izabrao da bih mogao da uporedim kurirske sluzbe unutar istog regiona, kao i rad iste sluzbe u razlicitim regionima. Broj dostava i broj zakasnelih dostava mogu se sabirati po regionu ili sluzbi. Ukupan procenat kasnjenja racuna se iz ukupnog broja zakasnelih i ukupnog broja dostava, a ne sabiranjem procenata. Ukupno prosecno trajanje racuna se uzimajuci u obzir broj dostava svake grupe.

Tabela se moze povezati sa sifarnikom kurirskih sluzbi preko `courier_id` i sa tabelom koja ima jedan red po regionu preko naziva regiona. Ne treba je povezivati direktno sa svim zonama po nazivu regiona jer jedan region ima vise zona i tako bi se redovi umnozili.