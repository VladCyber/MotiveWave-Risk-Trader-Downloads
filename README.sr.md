# MotiveWave Risk Trader

**Srpski** | [English](README.md)

Ručna MotiveWave strategija koja računa količinu iz unapred
zadatog stop-loss nivoa i procenta kapitala.

Ovaj repozitorijum sadrži javna izdanja i korisničko uputstvo za Risk Trader.

[![Donate via Wise](https://img.shields.io/badge/Donate%20via%20Wise-9FE870?style=for-the-badge&logo=wise&logoColor=163300)](https://wise.com/pay/me/vladimirm323)

Ako ti Risk Trader koristi, možeš dobrovoljno podržati njegov dalji razvoj.

Prilikom donacije preko Wise-a, molimo te da kao referencu uplate navedeš **Risk Trader**.

## Preuzimanje / Download

**[Preuzmi najnoviji JAR / Download latest JAR](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest/download/motivewave-risk-trader.jar)**

[GitHub Releases](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest)

Testirano / Tested on **MotiveWave 7.1.7 (build 651)**.
Gotov JAR je spreman za upotrebu bez kompilacije i instalacije razvojnog SDK-a.
The compiled JAR is ready to use without building the source or installing the SDK.

![Risk Trader u MotiveWave-u sa simuliranim planom short limit ulaza, zaštitnim stopom, RR targetom i panelom strategije](docs/images/risk-trader-motivewave.png)

*Risk Trader na MotiveWave grafikonu sa simuliranim planom short ulaza, izračunatom količinom, stopom i RR targetom.*

## Instalacija / Installation

### Instalacija iz MotiveWave-a (SR)

1. Preuzmi `motivewave-risk-trader.jar` sa linka iznad.
2. U MotiveWave-u otvori grafikon, izaberi **Study > All Studies**, pa **Import**.
3. Izaberi preuzeti JAR fajl i završi import. Ponovo pokreni MotiveWave.
4. Na grafikonu izaberi **Risk Trading > Risk Trader** u meniju studija/strategija, ili pronađi `Risk Trader` pretragom i dodaj ga. Podesi i prikaži njegov panel.
5. Izaberi račun **Simulated** ili **Replay** za prvu proveru. Podesi tip ulaza, stop cenu, rizik i target pre aktivacije. Podrazumevani **Auto Rotation** zahteva Zone Rotation Detector na istom grafikonu i dnevni cilj. Za samostalnu upotrebu izaberi **Risk/Reward** kao target mode.

### Installation from MotiveWave (EN)

1. Download `motivewave-risk-trader.jar` using the link above.
2. In MotiveWave, open a chart, go to **Study > All Studies**, and choose **Import**.
3. Select the downloaded JAR and complete the import. Restart MotiveWave.
4. Add **Risk Trading > Risk Trader** from the studies/strategies menu, or search for `Risk Trader`. Configure it and show its strategy panel.
5. Select a **Simulated** or **Replay** account for the initial check. Set the entry type, stop price, risk and target before activating. The default **Auto Rotation** mode requires Zone Rotation Detector on the same chart and a daily goal. For standalone use, select **Risk/Reward** as the target mode.

[MotiveWave – Add a Custom Study](https://docs.motivewave.com/knowledge-base/study/add-a-custom-study)

### Ručna instalacija i ažuriranje / Manual installation and updates

1. Preuzmi najnoviji JAR i potpuno zatvori MotiveWave. / Download the latest JAR and fully exit MotiveWave.
2. Otvori folder `MotiveWave Extensions` u korisničkom direktorijumu. / Open the `MotiveWave Extensions` folder in your home directory.

   | Sistem / OS | Podrazumevana putanja / Default path |
   | --- | --- |
   | macOS | `~/MotiveWave Extensions/` |
   | Windows | `C:\Users\<username>\MotiveWave Extensions\` |
   | Linux | `~/MotiveWave Extensions/` |

3. Ako već postoji Risk Trader JAR, sačuvaj rezervnu kopiju van ovog foldera. Postavi novi `motivewave-risk-trader.jar` umesto prethodnog. / If Risk Trader is already installed, back up its previous JAR outside this folder and replace it with the new file.
4. Ponovo pokreni MotiveWave. Postojeći grafikoni učitaće ažuriranu strategiju. / Restart MotiveWave. Existing charts will load the updated strategy.

Ako koristiš prilagođenu putanju za ekstenzije, proveri `SDK Ext Folder` u naprednim podešavanjima MotiveWave-a. / For a custom extensions directory, check `SDK Ext Folder` in the MotiveWave advanced settings.

[MotiveWave SDK Programming Guide – Deployment](https://motivewave.com/sdk/MotiveWave_SDK_Programming_Guide.pdf#page=62)

## Risk Trader uz grafikon

Na plutajućem panelu Risk Trader klikni nativnu ikonu za vraćanje u dok. Dok
prikazuje Market/Limit, stop, rizik i brze procente, limit ugovora i target.
Prikazuju se samo polja za izabrani tip ulaza i targeta. Izbor računa je uz
oznaku instrumenta. Plan i akcije su pri dnu. Kada je Risk Trader
izabran, zauzima celu visinu desne kolone uz grafikon. Dodatne opcije
poput provizije ostaju u podešavanjima studije.

### Prečice

Prečice rade na izabranom grafikonu sa vidljivim Risk Trader panelom.
Posle izbora grafikona ili njegove stranice, dodatni klik na Risk Trader panel
nije potreban. Običan levi klik na površinu grafikona ili panel takođe postavlja
fokus. Koristi tastere bez modifikatora, van polja za unos, padajućih lista i
menija. Akcije naloga zahtevaju aktivnu strategiju. Izbor drugog grafikona ili
prikaza uklanja prethodni kontekst prečica.

| Taster | Funkcija |
| --- | --- |
| **A** | **Activate** aktivira Risk Trader na izabranom računu |
| **L** | Bira režim ulaza **Limit** |
| **M** | Bira režim ulaza **Market** |
| **Enter** | Šalje ulaz ili dodaje ugovore u prikazanom režimu **Limit** ili **Market** |
| **Space** | **Break even** |
| **C** | **Cancel entries** |
| **F** | **Close Now** zatvara poziciju ove instance Risk Tradera i deaktivira je. Kad je pozicija ravna, otkazuje njene radne ulaze. |
| **R** | Povećava Risk/Reward za 1 |
| **E** | Smanjuje Risk/Reward za 1 |

**R** i **E** rade u režimu **Risk/Reward** kada ceo korak staje u opseg
od 0,01 do 100. Običan **R** je rezervisan u prozoru Risk Tradera i dok je
panel privremeno skriven. U polju za unos **R** ostaje taster za pisanje.

Risk Trader rezerviše običan **F** u prozoru u kojem je učitan. Zatvara samo
poziciju izabrane instance. U MotiveWave podešavanjima tastature ukloni običan
**F** sa komande **Flatten All** kako bi **F** ostao rezervisan za Risk Trader
i pri prelasku u drugi prozor.

**Enter** šalje nalog iz konteksta izabranog Risk Trader grafikona i koristi
prikazani režim ulaza. Ako se izabrani grafikon, režim ulaza, kontekst strategije,
smer pozicije ili fokus promene tokom pritiska, nalog se ne šalje. Ponovo pritisni
**Enter** kada su prikaz i fokus ispravni.

## Pregled naloga i Risk/Reward

- Risk Trader panel prikazuje smer, količinu sledećeg ulaza i procenjeni rizik.
  Kada ulaz nije moguć, razlog se prikazuje u panelu. Oznake stopa i limita
  prikazuju količinu uz cenu. Oznaka RR targeta prikazuje odnos i cenu, na
  primer **RR2 TARGET 7394.75**. MotiveWave količinu radnog targeta prikazuje na
  svojoj oznaci naloga. Plan se preračunava i tokom prevlačenja, a nova cena
  se upisuje kad pustiš liniju.
- Dok je pozicija otvorena, ljubičasta i tirkizna tačkasta linija prikazuju
  procenu zajedničkog stopa i targeta posle sledećeg dodatka. Projekcije koriste
  zaključani početni budžet i prikazuju se kada nema drugih radnih ulaza.
  Stvarni stop i target preračunavaju se prema potvrđenim izvršenjima.
  Prikaz se podešava u `Display > Order preview lines`.
- Za **Risk/Reward (RR)**, u grupi `Target` isključi rotacioni target, uključi
  `Enable target` i izaberi `Risk/Reward (RR)`. Vrednost 2 cilja neto profit
  dvostruko veći od rizika do stopa, sa procenjenom provizijom. Posle dodatka
  računa se zajednički rizik. Break even zadržava referentni stop za RR.
  Dok je strategija aktivna, RR target možeš da prevučeš na grafikonu pre i posle
  izvršenja ulaza. Linija prikazuje novi RR tokom prevlačenja, a puštanjem se
  upisuje odnos i ažurira radni target. Uključen dnevni limit ograničava novu cenu.
  Ako prevučeš oznaku samog target naloga u MotiveWave-u, nova cena se preračuna
  u RR u odnosu na prosečan ulaz i referentni stop. **R** i **E** ostaju dostupni.
  Kada je uključen `Respect daily goal`, najviši RR odgovara najudaljenijem
  tiku koji sa provizijom staje u preostali dnevni cilj. Panel, oznaka na
  grafikonu, prečice, unos i prevlačenje koriste tu granicu.
- U režimu **Price** target linija se može prevlačiti pre ulaza. Kada postoji
  pozicija, ručna izmena ide preko stvarnog target naloga u MotiveWave-u.
  `Cancel Entries` u meniju strategije traži otkazivanje samo radnih ulaza
  Risk Trader-a. Zatvaranje preko zaštitnog stopa ili targeta traži i otkazivanje
  preostalih radnih dodataka.

## Usklađivanje sa MotiveWave 7.1.7

Provereno na instaliranom **MotiveWave 7.1.7, build 651 (12. decembar 2026)**.
[Zvanično izdanje](https://support.motivewave.com/download.htm).
Razvojni SDK iz zvanične arhive ažuriran je na izdanje od 10. decembra 2026.

Risk Trader koristi nativni panel strategije i kontrole platforme, koji prate
novi interfejs. Stilove linija podešavaš na kartici `Display > Order preview lines`;
postojeće boje i stilovi ostaju sačuvani. Oznake `STOP`, `LIMIT` i targeta sada
koriste font, boju teksta i pozadinu aktivnog grafikona, uključujući promenu teme
ili veličine fonta bez ponovnog dodavanja strategije. Okvir oznake zadržava boju
odgovarajuće linije. Cena u oznaci prati liniju i tokom povlačenja mišem.

Risk Trader automatski računa smer. Cenovna oznaka stopa prikazuje
`LONG STOP` ili `SHORT STOP` čim su cene dovoljno razdvojene. Adapter za dok proverava vezu panela sa tačnom
instancom strategije i zadržava nativne kontrole za račun i naloge.

Proverene su interne veze sa Rotation Detector-om i izabranim računom za
`Balance` i realizovani `Session P/L`. Čitanje računa odbija statičke/globalne
izvore i dvosmislen izbor.

Provera uključuje postojeće proračune rizika, simulirani životni ciklus naloga
i nativno iscrtavanje oznaka u svetloj i tamnoj temi. Ne povezuje se sa brokerom
i ne šalje stvarne naloge. Posle zamene JAR-a ponovo pokreni MotiveWave da bi
postojeće instance i nativni panel učitali novi kod.

## Trenutni tok

1. Dodaj strategiju `Risk Trading > Risk Trader` na grafikon.
2. Izaberi Market ili Limit. Smer se određuje automatski.
3. Za Limit unesi entry cenu. Za Market se količina procenjuje na Ask za Long
   i Bid za Short, prema izvršivoj kotaciji trgovačkog instrumenta.
4. **Prvo unesi stop cenu.**
5. Podrazumevano je uključen `Use opposite rotation boundary as target`. Strategija automatski pronalazi potvrđene granice `Zone Rotation Detector` na istoj karti. Smer određuje stop u odnosu na ulaznu cenu: stop ispod ulaza znači Long, stop iznad ulaza Short. Unesi postojeći `Max daily profit (account currency)`; rotacioni target uvek koristi taj dnevni limit. Ako isključiš rotacioni target, prethodne opcije `Enable target`, cena i ukupni profit ostaju dostupne.
6. Podesi rizik (podrazumevano 1%) i izvor vrednosti računa.
7. Aktiviraj strategiju i pritisni `Enter Now`.
8. Strategija računa količinu, šalje entry, pa tek posle fill-a šalje zaštitni GTC stop i, ako je uključen, GTC target.
9. Novi ulazi u istom smeru su dozvoljeni. Posle svakog fill-a zajednički stop i target se usklađuju sa ukupnom pozicijom. Kod definicije `Trade profit`, ciljna cena se automatski preračunava tako da ukupan neto profit pozicije ostane na zadatoj vrednosti uz podešenu proviziju.
10. Stop i target se ponašaju kao OCO: kada se jedan potpuno izvrši, strategija otkazuje drugi. Kod parcijalnog izvršenja oba naloga se usklađuju sa preostalom pozicijom.

Na grafikonu se pre potvrde prikazuju interaktivne linije za stop i limit entry cenu.
Limit linija se prikazuje samo kada je izabran `Limit`; nestaje kada se izabere `Market`.
Pomeraj plavu/crvenu ručicu na liniji mišem da promeniš cenu; nakon puštanja miša nova
cena se upisuje u podešavanja i koristi se pri sledećem pritisku na `Enter Now`.
Target linija se prikazuje kada je uključen `Enable target` i uneta validna target cena ili profit.
Kod targeta po profitu, RR ili rotaciji aktivna strategija prikazuje procenu
pre ulaza kad je plan validan. Posle fill-a koristi potvrđenu cenu i količinu.
Početne stop i limit linije su na aktuelnoj ceni, pa ih treba razdvojiti i postaviti u
validan odnos pre slanja naloga. Režim se može promeniti i preko kontekstnog menija
strategije: `Use Market Entry` ili `Use Limit Entry`.

Market/Limit možeš menjati i dok je pozicija otvorena, bez deaktiviranja strategije.
Promena važi za sledeći ulaz: izaberi `Use Market Entry` ili `Use Limit Entry` u
kontekstnom meniju, za Limit postavi plavu liniju/cenu, pa pritisni `Enter Now` ili
`Add to Position (Market/Limit)` u istom meniju. Limit linija se odmah prikazuje
ili uklanja, a izabrani tip ulaza se čuva pri ponovnom učitavanju studija.
Dodavanje zadržava smer otvorene pozicije; limit cena mora ostati iznad stopa za
Long, odnosno ispod stopa za Short. Postojeći neizvršeni entry nalozi ostaju
aktivni u svom originalnom tipu i ceni. Sama promena tipa ne šalje nove naloge.

U istom kontekstnom meniju možeš izabrati `Entry / add risk 0.1%`, `Entry / add risk 0.25%`,
`Entry / add risk 0.5%` ili `Entry / add risk 1%`. Trenutno izabrani procenat je
označen i odgovara podešavanju `Entry / add risk (% of account)`.
Izbor određuje veličinu sledećeg ulaza ili dodavanja na osnovu trenutnog balansa
i zadatog stopa; sama promena procenta ne šalje nalog i ne menja stop ili target.

U `Risk Order > Risk sizing` ili Quick Settings postavi
`Max engaged contracts (0 = no limit)`. Na primer, maksimum 10 uz otvorena
4 ugovora dozvoljava još najviše 6; ako postoje 2 neizvršena entry ugovora,
novi ulaz može dodati najviše 4. Risk Trader prvo računa veličinu iz procenta
rizika, a zatim je smanjuje na raspoloživ kapacitet, uz poštovanje `Quantity step`.
Nikada ne povećava izračunatu veličinu. Kada nema kapaciteta, blokira ulaz i
`Add to Position`. U meniju prikazuje maksimum i trenutno angažovan broj.

Ovo je limit istovremene pozicije i preostalih neizvršenih Risk Trader ulaza
u kontekstu te strategije, za njen instrument i izabrani račun. Nije zbir svih
ugovora kojima si trgovao tokom sesije niti zbir drugih instrumenata/strategija.
Posle zatvaranja dela ili cele pozicije kapacitet se oslobađa. Vrednost 0
isključuje limit, a podešavanje se čuva zasebno na svakoj karti. Ako spustiš
limit ispod pozicije plus neizvršenih ulaza, strategija traži otkazivanje
neizvršenih ulaza. Postojeću poziciju ne zatvara i zadržava stop i target;
dodavanje ostaje blokirano dok se ne oslobodi kapacitet. Nalog koji se izvrši
pre potvrde otkazivanja može još povećati poziciju.

Pri slanju prvog ulaza strategija pamti početni procenat i njegov iznos u valuti
računa. Taj iznos ostaje limit rizika za zajednički stop tokom celog trejda.
Na primer, početni ulaz sa 1% na računu od 50.000 zaključava limit od 500.
Posle izbora 0,5% dodatni ulaz se zasebno računa po 0,5%, ali stop za ukupnu
poziciju i dalje koristi početni limit od 500, uključujući podešenu proviziju.
Veći procenat za dodavanje takođe ne povećava početni limit. Ako bi provizija
ukupne pozicije i neizvršenih ulaza potrošila taj limit, dodavanje se odbija.
Stop se posle fill-a po potrebi približava prosečnoj ulaznoj ceni. Početni
procenat i iznos vidiš u meniju kao `Trade stop risk cap`.

Limit se čuva u podešavanjima te strategije, zasebno od podešavanja koja se
kopiraju na ostale karte. Ostaje isti i posle promene balansa, promene procenta
za dodavanje ili ponovnog učitavanja. Oslobađa se kada nema pozicije niti
neizvršenih entry naloga; novi trejd zaključava svoj početni limit.
Ako je pozicija otvorena starijom verzijom koja nije zabeležila početni limit,
dodavanje je blokirano do završetka tog trejda. Novi režim prvo učitaj dok si flat.

U podešavanjima `Risk Order > Daily profit target — selected account` unesi
`Max daily profit (account currency)` i uključi `Enable max daily profit target`.
Opcija je podrazumevano isključena; iznos mora biti pozitivan. U kontekstnom
meniju postoji i prekidač `Use Max Daily Profit Target`, uz prikaz dnevnog cilja,
očitanog `Account realized Session P/L` i iznosa `Remaining daily profit`.

Dnevni target koristi realizovani `Session P/L` tačno onog računa kome pripada
nalog Risk Tradera, uključujući njegove trejdove na drugim instrumentima ili
izvan strategije. Simulirani i pravi račun imaju odvojene obračune cilja.
Prelazak mišem preko polja `Daily goal` prikazuje ime računa, njegov ostvareni
P/L sesije i preostali iznos do cilja. Valuta i reset sesije prate izabrani račun.
Sledeći opis targeta samo po dnevnom profitu važi kada su rotacioni target
i RR isključeni. Dnevni režim tada ima prednost nad fiksnom cenom ili ciljnim
profitom trejda i automatski šalje target posle fill-a.
Target za ukupnu otvorenu poziciju računa samo preostali profit do dnevnog cilja:
`max daily profit − realized Session P/L`. Ako je cilj 1.000, prvi trejd bez
prethodnog profita cilja 1.000; posle realizovanih 300 sledeći trejd cilja 700,
a posle realizovanih 750 cilja 250. Dnevni gubitak od 200 znači da treba još
1.200 da se dostigne cilj od 1.000.

Cena targeta se prilagođava prosečnoj ceni, ukupnoj količini, podešenoj proviziji
i koraku cene. Ponovo se računa posle dodavanja, parcijalnog zatvaranja i kada
račun prijavi novi realizovani profit. Nepromenjeni target se ne šalje iznova
na svakom ažuriranju. Na karti se prikazuje linija `DAILY TARGET`.
Zaključani početni rizik za stop ostaje nezavisan od dnevnog profita.
Broker mora prvo prijaviti promenjeni `Session P/L`; zaokruživanje na tick,
stvarno izvršenje i provizija mogu dati rezultat malo različit od cilja.

Pri profitu jednakom ili većem od limita Risk Trader blokira nove ulaze i
dodavanja i otkazuje svoje neizvršene entry naloge. Ako tada još postoji pozicija,
preostali profit je nula: njen target se postavlja na cenu koja pokriva preostalu
poziciju i podešenu proviziju, uz zaokruživanje na povoljniji tick. Stop ostaje
aktivan. Provera se radi pri aktivaciji, na ažuriranju
bara, posle fill-a i pre svakog novog ulaza. Već izvršen nalog se ne poništava.
Blokada prati aktuelni `Session P/L`: kada se vrati ispod limita, uključujući
reset računa za novu sesiju, ulazi su ponovo dozvoljeni. Nema trajne blokade
do kraja dana ako drugi trejdovi naknadno smanje realizovani profit.

Ako limit nema validan iznos ili `Session P/L` nije dostupan, novi ulazi se
blokiraju. Za identifikovani račun otkazuju se njegovi neizvršeni ulazi Risk Tradera.
Poslednji validan target se zadržava dok novi izračun nije moguć; stop ostaje aktivan.
Ručni ulazi i druge strategije nisu blokirani ovom opcijom. Podešavanja dnevnog
limita ostaju zasebna za svaku kartu, jer karte mogu koristiti različite račune.
Posle ažuriranja MotiveWave proveri očitani `Session P/L` pre korišćenja limita.

U grupi `Position management` postoji jednokratna kontrola `Move stop to break even
(click)`. Kada postoji otvorena pozicija i aktivan zaštitni stop strategije, klik
menja taj stop na prosečnu cenu ulaza. Ako nema pozicije ili stopa, strategija prijavljuje
upozorenje; BE režim se posle dodatnog fill-a prilagođava novoj prosečnoj ceni.
Stanje Break Even se čuva za konkretan trejd, račun i instrument, uz identitet
zaštitnog naloga Risk Tradera. Ponovna aktivacija strategije obnavlja ga kada
platforma vrati odgovarajuću otvorenu poziciju i zaštitni stop. Ako stop još
nije dostupan, dodavanje je blokirano do potvrde i zadržava se postojeća cena
targeta. RR target nakon potvrde nastavlja da koristi referentni rizik trejda. Kada se trejd zatvori, stanje se
briše i sledeći trejd počinje sa uobičajenim obračunom stopa.
Replay račun može zadržati istoriju izvršenja posle restarta platforme, ali u
proveri na MotiveWave 7.1.7 otvorene Replay pozicije i nalozi nisu obnovljeni.
Oporavak strategije sa sačuvanim nalozima proverava se i u simuliranim testovima.

Stop ispod referentne cene znači Long, a stop iznad nje Short. Za Limit je
referenca zadata Limit cena, a za Market sredina važećeg Bid/Ask raspona.
Bez celog raspona plan koristi poslednju dostupnu cenu za smer. Market ulaz i
tada zahteva važeću izvršivu kotaciju za izabranu stranu. Ako su stop i
referentna cena isti, nema validnog ulaza. Dodavanje prati smer otvorene
pozicije i zahteva da stop ostane na zaštitnoj strani.

Ako je Risk Trader dodat na više aktivnih karata sa istim futures ugovorom, promena
trgovinskih podešavanja na jednoj karti kopira se na ostale karte tog ugovora.
Izvor balansa i ručno uneti balans ostaju zasebni za svaku kartu, jer karte mogu
koristiti različite račune. Dnevni profit target i maksimalan broj angažovanih
ugovora takođe ostaju zasebni za svaku kartu. Kontrola `Move stop to break even (click)` se ne kopira
jer predstavlja jednokratnu akciju.

Opcija `Active account Balance` koristi promenljivu vrednost `Balance` iz MotiveWave
Account kartice za račun izabran na toj karti. Pri aktivaciji strategija beleži
očitani Balance i pripadajući limit rizika u logu; pre svakog novog ulaza ponovo
čita Balance. Ako ga ne može očitati, novi nalog se ne šalje. MotiveWave SDK ne
izlaže to polje direktno, pa se koristi interni objekat računa trenutne verzije
aplikacije; posle ažuriranja MotiveWave treba proveriti log pri aktivaciji.
Ako želiš fiksnu osnovu, izaberi `Manual account value` i unesi željeni iznos.
Iznos rizika je gornja granica: broj celih ugovora se zaokružuje
nadole, pa procenjeni rizik pri zadatom stopu može biti manji od limita.
Posle izvršenja stop se po potrebi pomera bliže ulazu da ukupan rizik ostane
ispod limita; zadati stop se poštuje uz zaokruživanje na korak cene.

Market ulaz/dodavanje zahteva konačnu, pozitivnu izvršivu kotaciju stvarnog
trgovinskog instrumenta: `getBuyPrice()` za Long ili `getSellPrice()` za Short.
Kod cross-trade grafikona to je, na primer, MES, čak i kada ES grafikon već ima
istorijske sveće. Bez takve kotacije ulaz se odbija porukom koja navodi instrument
i stranu kotacije. Odbija se i ulaz kada stop više nije na odgovarajućoj strani
izvršive cene. Izvršiva cena služi za proračun količine i preview targeta.

Ova provera sprečava reprodukovano izvršenje po nultoj ceni na MotiveWave
`simulated` računu sa uključenim `Fill Immediate` i bez važećeg bid/ask-a.
Istorijska sveća nije zamena za izvršivu kotaciju. Limit nalozi i dalje mogu da
se postave na čekanje bez kotacije; postojeći zaštitni nalozi i njihovo
otkazivanje ne zavise od ove provere.

## Testiranje i ažuriranje

Risk Trader se distribuira kao obfuskovani JAR koji je namenjen Javi 21.
Kompatibilnost se proverava sa instaliranom MotiveWave platformom i Javom
koja dolazi uz nju. Manifest gotovog JAR-a beleži verziju platforme, build
i oba SDK checksum-a.

Testovi proveravaju proračune rizika, obradu simuliranih naloga, izolaciju
karata, ponašanje panela strategije i prikaz cenovnih oznaka u svetloj i
tamnoj temi. Testovi se izvršavaju bez povezivanja sa brokerom i bez slanja
stvarnih naloga.

Nove verzije preuzmi sa [GitHub Releases](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest)
i prati [uputstvo za instalaciju](#instalacija--installation). Za ažuriranje
strategije ponovo pokreni MotiveWave. Pri korišćenju opcije `Auto Load Studies`
MotiveWave 7.1.5 može zadržati prethodne veze nativnog panela, pa dugmad
mogu odražavati novo stanje strategije tek posle restarta. Risk Trader
priprema linije i slušaoce pri ponovnom učitavanju, a ponovljeni proračuni
čuvaju prethodno utvrđeni rizik i target trejda.

## Rotacioni target (podrazumevani režim, automatska veza)

`Risk Order > Rotation target` ima podrazumevano uključen `Use opposite rotation boundary as target`. Strategija automatski čita potvrđene pune granice jednog `Zone Rotation Detector` na istoj karti. Nema izbora low/high inputa; prethodno sačuvane vrednosti Open/High/Low se ignorišu. Smer se izvodi iz stop cene u odnosu na entry, kao i ranije. Održavaj Risk Trader i Zone Rotation Detector ažurnim i ponovo pokreni MotiveWave posle ažuriranja bilo koje ekstenzije. Na svakoj karti koristi jedan Rotation Detector; dva detektora daju dvosmislen izvor i blokiraju nov ulaz.

Automatska veza koristi read-only adapter za native PricePlot/DataContext/DataInput objekte instalirane MotiveWave verzije. Izabrani inputi moraju pripadati toj karti, tačno studiji `local.rotation/ZONE_ROTATION_V1` i istoj instanci detektora. Na nepodržanoj verziji ili bez kompletnog para potvrđenih granica ne šalje nov ulaz. Posle ažuriranja platforme proveri log pri aktivaciji: `automatically connected to Rotation Detector on this chart` potvrđuje pronalaženje izvora, dok se aktivnost rotacije proverava tek pri ulazu. Test proverava API potpise instaliranog runtime-a, izolaciju karata i uparivanje izvora.

Za Long cilj je gornja puna granica, za Short donja. Pri prvom slanju entry naloga čuva cenu te granice i smer; posle fill-a automatski šalje target za ukupnu poziciju. Ciljni neto profit je **manji od profita na suprotnoj granici i preostalog dnevnog profita** (`Max daily profit − account realized Session P/L`). Ne povećava cilj do dnevnog maksimuma ako je puna granica bliže. Primer: limit je 1.000, ostvareno 700; ako granica daje 200, target ostaje 200; ako daje 500, target se približava i cilja najviše 300. Dnevni limit u ovom režimu važi i kada je zasebna opcija `Enable max daily profit target` isključena.

Računa ukupnu količinu, prosečnu cenu, valutnu vrednost cenovnog pomeranja i podešenu round-trip proviziju. Zaokružuje ka ulazu, tako da planirani neto profit ne pređe preostali limit. Dodavanje, parcijalni izlazi i promena Session P/L ponovo računaju dnevno ograničenje; granica prvog trejda ostaje ista i nakon kraja ili promene rotacije. Kada nema pozicije ni entry naloga, ta granica se oslobađa za sledeći trejd. Sačuvana granica se obnavlja posle ponovnog učitavanja; ne kopira se među kartama. Za stare otvorene pozicije bez sačuvane granice zadržava postojeći target, a dodavanje ostaje blokirano do flat stanja.

Bez validnog dnevnog limita, očitanog Session P/L ili potvrđene rotacije za novi trejd ne šalje ulaz. Čita samo poslednju završenu sveću i ne vraća se na starije rotacije; podatke starije od 30 minuta odbija. Ako nema profitabilnog tika unutar oba ograničenja, novi ulaz/dodavanje se odbija. Ako je pozicija već otvorena i drugi trejdovi dostignu dnevni limit, preostali target može imati nulti ili mali negativni neto profit zbog tika/provizije; ne zaokružuje se dalje da bi se stvorio dodatni profit. Nestanak podataka o P/L zadržava poslednji validan target i zaštitni stop. Granica postavlja cenu naloga, ne garantuje tačan realizovani dnevni rezultat: brokerova ažuriranja, stvarna izvršenja, drugi trejdovi i stvarne provizije mogu ga promeniti.

Testovi kompatibilnosti koriste instalirani MotiveWave SDK/runtime i simulirane naloge, bez povezivanja sa trgovačkim računom i bez slanja stvarnih naloga.

### Ručno pomeranje postavljenog target naloga

Nakon prvog automatskog targeta možeš mišem pomeriti stvarni `RISK_TRADER_TARGET` limit nalog na grafikonu ili DOM-u. U režimu Risk/Reward nova cena se čuva kao RR. U ostalim režimima strategija pamti pomerenu cenu za taj trejd i prikazuje oznaku `MANUAL TARGET`. U rotacionom režimu nalog možeš pomeriti bliže ili dalje od početne pune granice.

Dnevni profit ostaje ograničenje. Ako ručna cena daje veći neto profit od preostalog dnevnog limita, pri sledećem ažuriranju strategija približava stvarni target ulazu. Željena ručna cena ostaje sačuvana: kada se preostali dnevni profit poveća, target može ponovo do nje, ali ne preko nje. Količina i dnevno ograničenje se usklađuju nakon dodavanja i parcijalnog izlaza. Preostali P/L zavisi od podataka koje je broker već prijavio.

Ručna cena i poslednja cena koju je strategija postavila čuvaju se zasebno po trejdu/karti. Sopstveno pomeranje zbog limita ne postaje nova ručna želja; prethodna cena tokom ne potvrđene brokerske izmene se takođe ne tretira kao ručna promena. Ponovno učitavanje obnavlja ručnu cenu. Kada nema pozicije ni entry naloga, ručno podešavanje se briše i sledeći trejd ponovo dobija početni target iz rotacije. Postojeći target bez zabeležene poslednje automatske cene se preuzima kao ručno izabrana cena. Za ovu funkciju potrebno je da ručno pomeren nalog zadrži identifikator `RISK_TRADER_TARGET`.

## Bezbednosna ograničenja v1

- Koristiti prvo samo Simulated/Replay račun.
- Market sizing koristi izvršivu kotaciju pre fill-a; slippage može povećati stvarni rizik.
- Parcijalni i dodatni fill-ovi odmah menjaju količinu i cenu zajedničkog zaštitnog stopa.
- Suprotan smer je blokiran dok postoji pozicija ili aktivni entry nalog ove strategije.
- Samostalni ručni stop nalozi se ne menjaju; strategija upravlja samo nalozima sa svojim `RISK_TRADER_STOP` identifikatorom.
- Dostupnost Balance podatka i podržani tipovi naloga zavise od brokera.
