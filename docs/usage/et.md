# SmeggTuner: Kasutusjuhend

SmeggTuner 1.4.9

[Kasutusjuhend (smeggtuner.com)](https://smeggtuner.com/et/docs/)

1. [Esimene kasutus](#esimene-kasutus)
2. [Häälestusekraan](#häälestusekraan)
3. [Iga tööriistariba nupp](#iga-tööriistariba-nupp)
4. [Seaded](#seaded)
5. [Signaaligeneraator](#signaaligeneraator)
6. [WAV salvestused](#wav-salvestused)
7. [Helikaardi kalibreerimine](#helikaardi-kalibreerimine)
8. [Klaviatuur ja väikesed aknad](#klaviatuur-ja-väikesed-aknad)
9. [Kui midagi ei paista](#kui-midagi-ei-paista)

Hõljutage kursorit nupu kohal ja oodake hetk, et näha, mida see teeb. Kliki pole vaja. Pildi suurendamiseks klõpsake seda. Valitakse värviline nupp; kahvatu nupp pole praeguses režiimis saadaval.

See juhend ja selle pildid on võrguühenduseta saadaval **Abi** kaudu või Teave → Kuidas SmeggTunerit kasutada. Teave → Privaatsuspoliitika selgitab, kuidas rakendus teie andmeid käsitleb ka ilma Interneti-ühenduseta.

Androidis lubage mikrofonile juurdepääs, kui seda küsitakse. Kui keeldute, saate WAV-faili siiski analüüsida. Heli jäädvustamine peatub, kui rakendusest lahkute. Telefonis näitab tuuner korraga ühte graafikut: selle kohal olevad vahekaardid lülituvad sisendi, märkmete ja spektri vahel. Väljundmaht on seal **Seaded**-s ning **Abi** ja **Teave** on **Häälestamine** ja **Seaded** kõrval omaette ruumid. Ainult töölaua seaded, näiteks süsteemses salves, ei kehti Androidis.

## Esimene kasutus

1. [Laadige alla ja installige](https://smeggtuner.com/et/#downloads) → avage rakenduste menüüst **SmeggTuner**.
2. Ühendage mikrofon vooluvõrku → avage mikrofoni menüü → valige see.
3. Esimeseks proovimiseks valige akordionil ühe pilliroo register. Jätke **Automaatne**, **Üks noot** ja **Keeled** 1 valitud.
4. Klõpsake rohelist **Alusta mõõtmist** kolmnurka. Kui küsitakse: **Kalibreeri kohe** → oodake umbes minut → **Tagasi** → uuesti **Alusta mõõtmist**.
5. Olge esimesed sekundid vait → mängige üht nooti pidevalt → lugege numbrit **Keel 1** alt. Negatiivne näit tähendab, et noot on tasane. Positiivne näit tähendab, et noot on terav. Null tähendab, et noot on hääles.
6. Kui olete lõpetanud, klõpsake ruudul **Peata**.

Tremolo pilliroog on teadlikult kompenseeritud. Nad ei pea kõik lugema nulli.

## Häälestusekraan

Selles näites on valitud kõik kolm akordionirooga, nii et iga tulemuse kaart on nähtav.

[![Kõik häälestusekraanil olevad kaardid, tähistatud A kuni G](../../assets/screenshots/usage-et.png)](../../assets/screenshots/usage-et.png)

| Kaart | Mida see näitab või teeb |
|---|---|
| A - Sisend | Mikrofoni jõudev heli. Selle päis näitab töötamise ajal sisendtaset. **Signaal on liiga tugev** tähendab, et heli koormab sisendit üle; liikuge kaugemale või alandage sisendtaset. |
| B - Noodid | Nootide vahemik. Klõpsake märkmel, et see käsitsi valida. Hiire all hoidmine mängib ka seda nooti, ​​välja arvatud juhul, kui väljund on vaigistatud; liigutuste lohistamine nootide vahel. **Automaatne** naaseb automaatsele tuvastamisele. Akordirežiimis mängib klõps nooti, ​​kuid ei kinnita seda. |
| C - Spekter | Heli sagedused. Tipud aitavad teil näha pilliroogu ja selle varjundeid. See on ekraan, mitte nupp. |
| D – Märkus ja A4 | Märkme nimi, sagedus hertsides ja olek. **Stabiilne näit** kuvatakse, kui tuuneril on püsiv näit. Klõpsake **A4** numbril, tippige viitekõrgus ja vajutage **Enter**. Vahemik on 430-450 Hz; **Esc** tühistab redigeerimise. Jätke see 440-le, kui te ei vaja teist viidet. |
| E – kõrvalekalde skaala | Näitab, kui kaugel on heli valitud kõrgusest: vasak on madalam, parem on kõrgem, keskpunkt on null. |
| F - Keel 1 / Keel 2 / Keel 3 | Iga kaart näitab selle pilliroo kõrvalekallet. Tühi või **ei tuvastatud** tulemus ei ole null. Oktavid ja akordid muudavad, milliseid helisid need kaardid esindavad. |
| F – löö 1 kuni 2 | Löökkiirus esimese ja teise pilliroo vahel. |
| F – löö 2 kuni 3 | Löögikiirus teise ja kolmanda pilliroo vahel. |
| G – alumine riba | Rakenduse nimi, versioon, sõnumid, **Abi** ja **Teave**. Siin kuvatav veateade selgitab ebaõnnestunud toimingut. |

Väikeses aknas muutuvad sisestus / märkmed / spekter vahekaartideks. Häälestamise juhtnuppude nupp avab tööriistariba täiendavad juhtnupud. Tulemuskaartide kõrval olevad vasak/parem nupud näitavad teisi tulemusi, kui need kõik ei sobi.

## Iga tööriistariba nupp

[![Suurendatud tööriistariba, kus iga juhtnupp on nummerdatud 1 kuni 22](../../assets/screenshots/usage-toolbar-et.png)](../../assets/screenshots/usage-toolbar-et.png)

| Ei. | Nupp või juhtnupp | Mida teha |
|---|---|---|
| 1 | Alusta mõõtmist / Peata | Roheline kolmnurk: kuulake mikrofoni. Ruut: lõpetage kuulamine. WAV-faili puhul kasutage selle eraldi nuppu Esita. |
| 2 | Mikrofoni / faili menüü | Valige WAV-faili avamiseks **Süsteemi vaikemikrofon**, nimega mikrofon või **Analüüsi salvestist…**. **Värskenda seadmete loendit** otsib äsja ühendatud mikrofoni. Sisestuse muutmiseks peatuge kõigepealt. |
| 3 | Kell / kalibreerimine | Avage helikaardi kalibreerimine. See meeldetuletus ilmub, kui kalibreerimine puudub, see on ebausaldusväärne või töötab. Kalibreerimise saate avada ka seadetest. |
| 4 | Automaatne | Laske rakendusel valida noot, mida esitate. |
| 5 | Vasak nool | Kui noot on kinnitatud, valige järgmine alumine noot. |
| 6 | Märkige nimi | Klõpsake praeguse märkme kinnitamiseks. Klõpsake uuesti või kasutage selle vabastamiseks **Automaatne**. |
| 7 | Parem nool | Kui noot on kinnitatud, valige järgmine kõrgem noot. |
| 8 | Üks noot | Mõõtke ühte nooti kuni kolme pilliroo koos kõlades. |
| 9 | Oktavid | Mõõtke noot koos selle ülemiste oktaavidega. |
| 10 | Akordid | Mõõtke kolmest noodist koosnev akord. Märkmete kinnitamise ja pilliroo valimise nupud on siin keelatud. |
| 11 | Pilliroog 1 | Kaasake esimene pilliroog. Oktaavides on see põhinoot ja jääb peale. |
| 12 | Pilliroog 2 | Kaasake teine pilliroog. Kaasake oktaavides noot ühe oktaavi võrra kõrgemal. |
| 13 | Pilliroog 3 | Kaasake kolmas pilliroog. Oktaavides lisage kaks oktaavi kõrgemat nooti. Vähemalt üks pilliroog peab jääma valitud üksiknoodis. |
| 14 | Kõlar | Rakenduse heli vaigistamine või vaigistuse tühistamine: võrdlushelid ja WAV-i taasesitus. See ei vaigista mikrofoni. |
| 15 | Helitugevuse liugur | Muutke seda, kui valjult rakendus heli esitab. Hõljutage kursorit, et näha protsenti. Lülitage kõigepealt sisse, kui liugur on keelatud. |
| 16 | Laine sümbol | Avage või sulgege allpool kirjeldatud signaaligeneraator. |
| 17 | Lumehelves | Hoidke iga stabiilset näitu, kuni noot lõpeb. Selle väljalülitamiseks klõpsake uuesti. |
| 18 | Kõrv | Õppige uuesti ruumi taustamüra. Olge umbes neli sekundit vait. Saadaval ajal, mil mikrofon töötab ja ei õpi. |
| 19 | Häälestamine | Naaske häälestuskuvale. |
| 20 | Seaded | Avage allpool kirjeldatud seaded. |
| 21 | Abi | Kuvage sisseehitatud juhised ja klaviatuuri otseteed. Sulgege **X**-ga. |
| 22 | Teave | Kuvage versioon, võrguühenduseta kasutusjuhend, privaatsuspoliitika ja litsents. Tehnilise toega ühenduse võtmiseks kasutage meililinki või annetuse tegemiseks Ko-fi. Sulgege **X**-ga. |

## Seaded

Muudatused salvestatakse automaatselt. Naasmiseks klõpsake **Häälestamine**.

[![Neli seadete rühma on suurendatud: mikrofon, tuvastamine, näidud ja välimus](../../assets/screenshots/usage-settings-et.png)](../../assets/screenshots/usage-settings-et.png)

| Grupp | Kontrolli | Tähendus |
|---|---|---|
| A - Mikrofon | Sisendseade + värskendusnool | Valige mikrofon; värskendage loendit pärast selle ühendamist. Lõpetage häälestamine enne selle muutmist. |
| A | Võrgu sumin: puudub / 50 Hz / 60 Hz | Lahkuge **Puudub**-st, kui te ei kuule vooluvõrgu suminat. Valige selle filtreerimiseks sobiv sagedus. Enne selle muutmist peatage häälestamine. |
| A | Helikaardi kalibreerimine: avatud | Kuvage kalibreerimisekraan ilma mõõtmist alustamata. |
| A | Kalibreeri / Tühista | Alustage kalibreerimist või tühistage see, mis töötab. Lähedal olev tekst näitab selle olekut. |
| A | Automaatne sisendtaseme reguleerimine | Laske rakendusel mõõtmise ajal mikrofoni taset reguleerida, kui seade seda toetab. |
| B - Tuvastus | Kiire / Tasakaalustatud / Stabiilne | **Kiire** järgib muudatusi kiiresti, kuid võib valida vale märkuse. **Tasakaalustatud** on keskmine seadistus. **Stabiilne** muudab märkmeid aeglasemalt. |
| B | Transponeerimine: miinus / pluss | Määrab, mitu pooltooni pill kõlab nootide nimede kohal vahemikus 0 kuni 11. Kasutatakse ühe noodi režiimis. Transponeerimata instrumendi puhul jätke 0. |
| B | Uuenda käsitsi valitud noodi näitu pidevalt | Kuva värskendused enne, kui käsitsi valitud märge on lukustatud. |
| B | Lukusta võrdluskõrgus | Vältige häälestuskuval A4 välja muutmist. |
| C - Näidud | Tolerantsid: Reed / Beat | Sisestage, kui suure kõrvalekaldega nõustute. Väiksemad numbrid tähendavad rangemat otsust. Need seaded ei muuda heli. |
| C | Hälbe ühik: Ühikud / senti | Valige, kuidas pilliroo kõrvalekalle kuvatakse. Ühik on 0,06% noodi sagedusest; sent on üks sajandik pooltoonist. |
| C | Tuiklemise ühik | Valige **Hz**, et lugeda löögisagedust hertsides. Teine nupp näitab pilliroo kõrvalekalde jaoks valitud ühikut. |
| C | Noodinimed | Valige rahvusvahelised B, saksa **H**, Do Re Mi või poola C Cis D... H nimed. |
| D - Välimus | Teema: Süsteem / Hele / Tume | Järgige töölaua teemat või valige hele või tume ekraan. |
| D | Aktsent: töölaud / kohandatud | Järgige töölaua värvi või valige oma. Valija avamiseks klõpsake **Kohandatud** all värviruudul. Valige värv → **Nõustu**. **Tühista** või **X** loobub valikust. |
| D | Värvivalija | Klõpsake eelseadistatud ruudul, tippige väljale #rrggbb värvikood või lohistage **Värvitoon** (värv), **Küllastus** (värvitugevus) ja **Heledus** (heledus). Eelvaate ruut näitab teie valikut. **Nõustu** rakendab seda; Tühista / X loobub sellest. |
| D | Keel | Valige loendist kuvamise keel. |
| D | Minimeeri sulgemisel süsteemisalve | Akna sulgemisel jääb rakendus töölauakella kõrvale tööle. Selle peitmiseks/näitamiseks klõpsake selle salveikoonil; salve menüüs on **Näita** ja **Välju**. |

## Signaaligeneraator

Selle avamiseks klõpsake tööriistariba nuppu 16. See esitab võrdlusheli kõrva järgi võrdlemiseks. Näidude juurde naasmiseks klõpsake uuesti 16.

[![Signaaligeneraator, mille kuus juhtnuppude rühma on märgitud](../../assets/screenshots/usage-signal-et.png)](../../assets/screenshots/usage-signal-et.png)

| Ei. | Kontrolli | Mida see teeb |
|---|---|---|
| 1 | Vasak/pare nool ja märge | Valige madalam või kõrgem noot. Noot ja selle all olevad sagedused näitavad, mida esitatakse. Päis näitab A4 viidet. |
| 2 | Miinus / number / pluss | Määrake iga tooni nihe sentides. Miinus alandab seda ühe sendi võrra; pluss tõstab seda. Samuti võite sisestada numbri ja vajutada sisestusklahvi. Vahemik: -100 kuni +100. **Esc** tühistab tippimise. |
| 3 | X tooni kõrval | Eemaldage see toon. Viimast tooni ei saa eemaldada. |
| 4 | Lisa toon | Lisage veel üks heli, kuni neli koos. Igaüks neist saab oma tasaarvestuse. |
| 5 | Siinus / Keelekõla | **Siinus** mängib puhast tooni. **Keelekõla** lisab pilliroo jäljendamiseks ülemtoone. |
| 6 | Esita / Peata | Alustage või peatage võrdlusheli. Kui nooti pole valitud, ootab Play esimest tuvastatud nooti. Kui helisignaal kõlab, peatub mikrofoni mõõtmine. |

Seda heli juhivad ka ülemine kõlar ja helitugevuse liugur. **Sisend** kaart jääb generaatori kohale.

## WAV salvestused

Mikrofoni menüü 2 → **Analüüsi salvestist…** → valige WAV-fail → **Ava**. **Tühista** jätab praeguse sisendi muutmata. Failikaart asendab **Sisend**.

[![WAV-i taasesituse nupud ja nummerdatud juhtnuppudega lainekuju](../../assets/screenshots/usage-file-et.png)](../../assets/screenshots/usage-file-et.png)

| Ei. | Kontrolli | Mida see teeb |
|---|---|---|
| 1 | Esita / Paus | Mängi ja mõõda salvestist; peatada praeguses asukohas. |
| 2 | Peata | Peatage ja naaske valitud osa algusesse. |
| 3 | Jätke alustamiseks | Hüppa valitud osa algusesse. |
| 4 | Jätke lõpuni | Hüppa selle lõpuni. |
| 5 | Loop | Korrake valitud osa või kogu faili, kui midagi pole valitud. |
| 6 | Luubi miinus | Suumi välja, et näha rohkem salvestust. |
| 7 | Suurendusklaas pluss | Suumige sisse, et näha väiksemat osa üksikasjalikult. |
| 8 | Laiendage nooled | Näita kogu salvestist. |
| 9 | Tühjenda valik | Valige uuesti kogu salvestis. |
| A | Lainekuju ja ajajoon | Klõpsake esituspositsiooni liigutamiseks. Osa valimiseks lohistage üle lainekuju. Helis liikumiseks lohistage esituspead või ajajoont. Hiireratta suumid; Shift + ratas liigutab vaadet küljele. |
| B | Alumine ülevaateriba | Nähtava akna liigutamiseks läbi salvestise klõpsake või lohistage. |
| - | Faili nimi ja ajaloendur | Päis näitab failinime, praegust asukohta ja kogukestust. |

Kasutage heli taasesitamiseks ülemist kõlarit ja helitugevuse liugurit. Väikeses aknas on faili täiendavad juhtnupud selle häälestusjuhtimise nupu all. Otsehäälestuse juurde naasmiseks peatage taasesitus → mikrofoni menüü → valige oma mikrofon → **Alusta mõõtmist**.

## Helikaardi kalibreerimine

Avage kella nupp 3 või Seaded → Helikaardi kalibreerimine → Ava. See korrigeerib helikaardi ajastust, iga mikrofoni jaoks eraldi. Nooti pole vaja mängida.

[![Kalibreerimise etapid, olek, mõõtmised ja toimingunupud](../../assets/screenshots/usage-calibration-et.png)](../../assets/screenshots/usage-calibration-et.png)

| Ei. | Piirkond või kontroll | Mida see tähendab |
|---|---|---|
| 1 | Soojenda → Mõõtmine → Valmis | Praegune etapp. Mõõtmise ajal kuvatakse edenemise indikaator. |
| 2 | Seis ja tulemus | Ütleb, kas kalibreerimine puudub, töötab, õnnestus või ebausaldusväärne. Järgige sõnumit, kui see palub teil uuesti proovida. |
| 3 | Kella figuurid ja graafik | Kella nihe: mõõdetud ajastusviga. Stabiilsus: kui palju see varieerub. Proovisagedus: helinäidised sekundis. Kulunud: kulutatud aeg. Väljalangemised: puuduvad heliplokid. Need on näidud, mitte seadistused. |
| 4 | Tagasi / Tühista | Eelmisele ekraanile naasmine; mõõtmise ajal tühistab see nupp kalibreerimise. |
| 5 | Kalibreeri / Kalibreeri uuesti | Alustage mõõtmist või korrake seda. Oodake, kuni see lõpeb, tavaliselt umbes minut. |

Esimesel käivitamisel avaneb **Kalibreeri kohe** ja käivitab selle protsessi. **Jätka paranduseta** alustab häälestamist ilma selle paranduseta. Pärast kalibreerimist naaske häälestusse ja vajutage nuppu Start.

## Klaviatuur ja väikesed aknad

| Kus | Võtmed | Tegevus |
|---|---|---|
| Peamised ekraanid | 1 / 2 | Häälestus / Seaded. Need klahvid ei vali pilliroo arvu. |
| Tuner | A | Lülitage automaatne/käsitsi märkuse valik. |
| Kinnitatud märge | Vasak / Parem või koma / punkt | Eelmine/järgmine märkus. |
| Tuner | **H**; **Space** mikrofoni sisendiga | Lülita kinni. |
| Signaaligeneraator | **Space**; Vasak / Parem; Alla / Üles | Esita/peata; muuda ühte pooltooni; muuta ühe oktaavi. |
| WAV-fail | **Space**, **Home** / **End**, **L**, **M** | Esitus/paus, valitud algus/lõpp, kordus, vaigistamine. |
| WAV-fail | + / -, **F**, **S** | Suumi sisse/vähenda, mahuta terve fail, sobita valitud osa. |

Kui sisestate väljale või kasutate avatud dialoogi, kiirklahvid ei võta võimust. Kasutage väikeses aknas vahekaarte Sisend / Märkused / Spekter, tööriistariba lisajuhtelementide menüüd ja nooli tulemuse kaartide kõrval.

## Kui midagi ei paista

Peata → kontrolli mikrofoni → Start. Olge vait, kuni rakendus ruumi müra ära tunneb, seejärel hoidke üht nooti pidevalt all. **Liiga vaikne** tähendab, et see ei kuule piisavalt heli. **Signaal on ebausaldusväärne** tähendab, et sisend ei ole töökindel. Hall juhtnupp muutub sageli kättesaadavaks pärast peatamist, režiimi muutmist või noodi valimist; hõljutage kursorit selle kohal.

Kui avaneb veateate aken, kirjeldavad teade ja üksikasjad tõrget. Selle saadaolevad nupud on:

| Nupp | Tegevus |
|---|---|
| Kopeeri aruanne / Salvesta aruanne | Kopeerige aruanne või salvestage see faili. |
| Saada aruanne e-postiga / Kuva logifail | Avage oma meilirakendus koos aruandega või avage logifail. |
| Oodake / sulgege ja teatage | Andke mittereageerivale rakendusele rohkem aega või sulgege see ja koostage selle aruanne. |
| Sulge / Käivita uuesti | Lülitage aruandeaken välja või proovige rakendust uuesti käivitada. |
