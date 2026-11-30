# SmeggTuner: Lietotāja rokasgrāmata

SmeggTuner 1.4.9

[Lietotāja rokasgrāmata (smeggtuner.com)](https://smeggtuner.com/lv/docs/)

1. [Pirmā lietošana](#pirmā-lietošana)
2. [Noregulēšanas ekrāns](#noregulēšanas-ekrāns)
3. [Katra rīkjoslas poga](#katra-rīkjoslas-poga)
4. [Iestatījumi](#iestatījumi)
5. [Signālu ģenerators](#signālu-ģenerators)
6. [WAV ieraksti](#wav-ieraksti)
7. [Skaņas kartes kalibrēšana](#skaņas-kartes-kalibrēšana)
8. [Tastatūra un mazi logi](#tastatūra-un-mazi-logi)
9. [Ja nekas neparādās](#ja-nekas-neparādās)

Virziet kursoru virs pogas un uzgaidiet brīdi, lai redzētu, ko tā dara. Nav nepieciešams klikšķis. Noklikšķiniet uz attēla, lai to palielinātu. Ir atlasīta krāsaina poga; pašreizējā režīmā bāla poga nav pieejama.

Šī rokasgrāmata un tās attēli ir pieejami bezsaistē, izmantojot **Palīdzība** vai Par → Kā lietot SmeggTuner. Par → Privātuma politikā ir paskaidrots, kā lietotne apstrādā jūsu datus, arī bez interneta savienojuma.

Operētājsistēmā Android atļaujiet piekļuvi mikrofonam, kad tas tiek prasīts. Ja atsakāties, joprojām varat analizēt WAV failu. Audio ierakstīšana tiek pārtraukta, kad pametat lietotni. Tālrunī uztvērējs vienlaikus rāda vienu diagrammu: virs tā esošās cilnes pārslēdzas starp ievadi, piezīmēm un spektru. Izvades apjoms ir **Iestatījumi**, un **Palīdzība** un **Par programmu** ir atsevišķas telpas blakus **Skaņošana** un **Iestatījumi**. Tikai darbvirsmas iestatījumi, piemēram, sistēmas tekne, netiek lietoti operētājsistēmā Android.

## Pirmā lietošana

1. [Lejupielādējiet un instalējiet](https://smeggtuner.com/lv/#downloads) → lietojumprogrammu izvēlnē atveriet **SmeggTuner**.
2. Pievienojiet mikrofonu → atveriet mikrofona izvēlni → izvēlieties to.
3. Pirmajam mēģinājumam uz akordeona izvēlieties vienas niedres reģistru. Atstājiet atlasītus **Automātiski**, **Viena nots** un **Mēlītes** 1.
4. Noklikšķiniet uz zaļā **Sākt mērīšanu** trīsstūra. Ja tiek jautāts: **Kalibrēt tagad** → pagaidiet apmēram minūti → **Atgriezties** → **Sākt mērīšanu** vēlreiz.
5. Pirmās sekundes palieciet klusā → vienmērīgi atskaņojiet vienu noti → izlasiet numuru **Mēlīte 1**. Negatīvs rādītājs nozīmē, ka piezīme ir plakana. Pozitīvs lasījums nozīmē, ka nots ir asa. Nulle nozīmē, ka nots ir saskaņots.
6. Kad esat pabeidzis, noklikšķiniet uz **Apturēt** kvadrāta.

Tremolo niedres ir apzināti kompensētas. Viņiem nav jālasa nulle.

## Noregulēšanas ekrāns

Šajā piemērā ir atlasītas visas trīs akordeona niedres, tāpēc ir redzama katra rezultātu kartīte.

[![Visas regulēšanas ekrāna kartītes, kas apzīmētas no A līdz G](../../assets/screenshots/usage-lv.png)](../../assets/screenshots/usage-lv.png)

| Kart | Ko tas parāda vai dara |
|---|---|
| A - Ievade | Skaņa, kas sasniedz mikrofonu. Tās galvene parāda ievades līmeni darbības laikā. **Signāls pārāk spēcīgs** nozīmē, ka skaņa pārslogo ievadi; pārvietojieties tālāk vai pazeminiet ievades līmeni. |
| B - Notis | Piezīmju diapazons. Noklikšķiniet uz piezīmes, lai to manuāli izvēlētos. Turot nospiestu peli, tiek atskaņota arī šī nots, ja vien izvade nav izslēgta; kustību vilkšana starp notīm. **Automātiski** atgriežas pie automātiskās noteikšanas. Režīmā Akordi, noklikšķinot, notis tiek atskaņota, bet tā netiek piesprausta. |
| C - Spektrs | Frekvences skaņā. Virsotnes palīdz saskatīt niedres un to nokrāsas. Šis ir displejs, nevis poga. |
| D — piezīme un A4 | Piezīmes nosaukums, frekvence Hz un statuss. **Stabils rādījums** parādās, kad uztvērējam ir vienmērīgs rādījums. Noklikšķiniet uz **A4** numura, ierakstiet atsauces piķi un nospiediet **Enter**. Diapazons ir 430-450 Hz; **Esc** atceļ rediģēšanu. Atstājiet to uz 440, ja vien jums nav nepieciešama cita atsauce. |
| E - Noviržu skala | Parāda, cik tālu skaņa atrodas no izvēlētā augstuma: pa kreisi ir zemāk, pa labi ir augstāk, centrā ir nulle. |
| F - Mēlīte 1 / Mēlīte 2 / Mēlīte 3 | Katra kārts parāda šīs niedres novirzi. Tukšs vai **nav noteikta** rezultāts nav nulle. Oktāvas un akordi maina, kuras skaņas šīs kārtis attēlo. |
| F — pārspēj 1 pret 2 | Sitiena ātrums starp pirmo un otro niedru. |
| F — pārspēj 2 pret 3 | Sitiena ātrums starp otro un trešo niedru. |
| G — apakšējā josla | Lietotnes nosaukums, versija, ziņojumi, **Palīdzība** un **Par programmu**. Kļūdas ziņojums šeit izskaidro darbību, kas neizdevās. |

Nelielā logā ievade / piezīmes / spektrs kļūst par cilnēm. Noregulēšanas vadības poga atver papildu rīkjoslas vadīklas. Kreisās/labās pogas blakus rezultātu kartēm parāda citus rezultātus, ja tie visi neatbilst.

## Katra rīkjoslas poga

[![Palielināta rīkjosla ar katru vadīklu, kas numurēta no 1 līdz 22](../../assets/screenshots/usage-toolbar-lv.png)](../../assets/screenshots/usage-toolbar-lv.png)

| Nē. | Poga vai vadība | Ko darīt |
|---|---|---|
| 1 | Sākt mērīšanu / Apturēt | Zaļš trīsstūris: klausieties mikrofonu. Kvadrāts: pārtrauciet klausīties. WAV failam izmantojiet tā atskaņošanas pogu. |
| 2 | Mikrofona / failu izvēlne | Izvēlieties **Sistēmas noklusējuma mikrofons**, nosauktu mikrofonu vai **Analizēt ierakstu…**, lai atvērtu WAV failu. **Atsvaidzināt ierīču sarakstu** meklē tikko pievienotu mikrofonu. Vispirms apstājieties, lai mainītu ievadi. |
| 3 | Pulkstenis / kalibrēšana | Atveriet skaņas kartes kalibrēšanu. Šis atgādinājums tiek parādīts, ja trūkst kalibrēšanas, tā nav uzticama vai darbojas. Kalibrēšanu var atvērt arī sadaļā Iestatījumi. |
| 4 | Automātiski | Ļaujiet lietotnei izvēlēties atskaņojamo noti. |
| 5 | Kreisā bultiņa | Kad noti ir piesprausta, izvēlieties nākamo apakšējo noti. |
| 6 | Piezīme nosaukumu | Noklikšķiniet, lai piespraustu pašreizējo piezīmi. Noklikšķiniet vēlreiz vai izmantojiet **Automātiski**, lai to atbrīvotu. |
| 7 | Labā bultiņa | Kad noti ir piesprausta, izvēlieties nākamo augstāko noti. |
| 8 | Viena nots | Izmēriet vienu noti ar līdz trim niedrēm, kas skan kopā. |
| 9 | Oktāvas | Izmēriet noti kopā ar tās augšējām oktāvām. |
| 10 | Akordi | Izmēriet trīs nošu akordu. Šeit ir atspējotas piezīmju piespraušanas un niedres izvēles pogas. |
| 11 | Niedres 1 | Iekļaujiet pirmo niedru. Oktāvās šī ir pamata nots un paliek ieslēgta. |
| 12 | Niedres 2 | Iekļaujiet otro niedru. Oktāvās iekļaujiet vienu oktāvu augstāku noti. |
| 13 | Niedres 3 | Iekļaujiet trešo niedru. Oktāvās iekļaujiet divas oktāvas augstāku noti. Vismaz vienai niedrei ir jāpaliek atlasītai vienā piezīmē. |
| 14 | Skaļrunis | Izslēdziet vai ieslēdziet lietotnes skaņu: atsauces signāli un WAV atskaņošana. Tas neizslēdz mikrofonu. |
| 15 | Skaļuma slīdnis | Mainiet, cik skaļi lietotne atskaņo skaņu. Virziet kursoru, lai redzētu procentus. Vispirms ieslēdziet skaņu, ja slīdnis ir atspējots. |
| 16 | Viļņa simbols | Atveriet vai aizveriet tālāk aprakstīto signālu ģeneratoru. |
| 17 | Sniegpārsla | Turiet katru stabilu rādījumu, līdz nots beidzas. Noklikšķiniet vēlreiz, lai to izslēgtu. |
| 18 | Auss | Vēlreiz uzziniet telpas fona troksni. Palieciet klusu apmēram četras sekundes. Pieejams, kamēr mikrofons darbojas un vēl nemācās. |
| 19 | Skaņošana | Atgriezieties regulēšanas ekrānā. |
| 20 | Iestatījumi | Atveriet tālāk aprakstītos iestatījumus. |
| 21 | Palīdzība | Rādīt iebūvētās instrukcijas un īsinājumtaustiņus. Aizveriet, izmantojot **X**. |
| 22 | Par programmu | Parādiet versiju, bezsaistes lietošanas rokasgrāmatu, konfidencialitātes politiku un licenci. Izmantojiet e-pasta saiti, lai sazinātos ar tehnisko atbalstu, vai Ko-fi, lai veiktu ziedojumu. Aizveriet, izmantojot **X**. |

## Iestatījumi

Izmaiņas tiek saglabātas automātiski. Noklikšķiniet uz **Skaņošana**, lai atgrieztos.

[![Paplašinātas četras iestatījumu grupas: mikrofons, noteikšana, rādījumi un izskats](../../assets/screenshots/usage-settings-lv.png)](../../assets/screenshots/usage-settings-lv.png)

| Grupa | Kontrole | Nozīme |
|---|---|---|
| A - Mikrofons | Ievades ierīce + atsvaidzināšanas bultiņa | Izvēlieties mikrofonu; atsvaidziniet sarakstu pēc tā pievienošanas. Pārtrauciet regulēšanu pirms tā maiņas. |
| A | Tīkla dūkoņa: nav / 50 Hz / 60 Hz | Atstājiet **Nav**, ja vien nedzirdat tīkla dūkoņu. Izvēlieties atbilstošo frekvenci, lai to filtrētu. Pārtrauciet regulēšanu pirms šīs izmaiņas. |
| A | Skaņas kartes kalibrēšana: Atvērt | Parādiet kalibrēšanas ekrānu, nesākot mērījumu. |
| A | Kalibrēt / Atcelt | Sāciet kalibrēšanu vai atceliet to, kas darbojas. Blakus esošais teksts parāda tā statusu. |
| A | Automātisks ievades skaļums | Ļaujiet lietotnei mērīšanas laikā pielāgot mikrofona līmeni, ja ierīce to atbalsta. |
| B - Noteikšana | Ātra / Līdzsvarota / Stabila | **Ātra** ātri seko izmaiņām, taču var izvēlēties nepareizu piezīmi. **Līdzsvarota** ir vidējais iestatījums. **Stabila** lēnāk maina piezīmes. |
| B | Transponēt: mīnus / plus | Iestatiet, cik pustoņu instruments skan virs nošu nosaukumiem, no 0 līdz 11. Izmanto vienas nots režīmā. Netransponētam instrumentam atstājiet 0. |
| B | Nepārtraukti atjaunināt manuāli izvēlētās nots rādījumu | Rādīt atjauninājumus, pirms manuāli izvēlētā piezīme ir bloķēta. |
| B | Bloķēt atsauces frekvenci | Novērst izmaiņas A4 laukā regulēšanas ekrānā. |
| C - Rādījumi | Pielaides: Reed / Beat | Ierakstiet, cik lielu novirzi piekrītat. Mazāki skaitļi nozīmē stingrāku spriedumu. Šie iestatījumi nemaina skaņu. |
| C | Novirzes mērvienība: Vienības / Centi | Izvēlieties, kā tiek parādīta niedru novirze. Vienība ir 0,06% no nots frekvences; cents ir viena simtdaļa pustoņa. |
| C | Pulsācijas mērvienība | Izvēlieties **Hz**, lai nolasītu sitienu frekvenci hercos. Otra poga parāda niedru novirzei atlasīto vienību. |
| C | Nošu apzīmējumi | Izvēlieties starptautiskos B, vācu **H**, Do Re Mi vai poļu C Cis D... H nosaukumus. |
| D - Izskats | Tēma: Sistēma / Gaišs / Tumšs | Izpildiet darbvirsmas motīvu vai izvēlieties gaišu vai tumšu ekrānu. |
| D | Uzsvars: darbvirsma/pielāgots | Sekojiet darbvirsmas krāsai vai izvēlieties savu. Sadaļā **Pielāgota** noklikšķiniet uz krāsu kvadrāta, lai atvērtu atlasītāju. Izvēlieties krāsu → **Pieņemt**. **Atcelt** vai **X** atmet izvēli. |
| D | Krāsu atlasītājs | Noklikšķiniet uz iepriekš iestatīta kvadrāta, ierakstiet krāsas kodu laukā #rrggbb vai velciet **Krāsas tonis** (krāsa), **Piesātinājums** (krāsu stiprums) un **Spilgtums** (spilgtums). Priekšskatījuma kvadrāts parāda jūsu izvēli. **Pieņemt** to piemēro; Atcelt / X to atmet. |
| D | Valoda | Sarakstā izvēlieties displeja valodu. |
| D | Aizverot minimizēt paziņojumu apgabalā | Aizverot logu, lietotne darbosies blakus darbvirsmas pulkstenim. Noklikšķiniet uz tās ikonas, lai to paslēptu/rādītu; teknes izvēlnē ir **Rādīt** un **Iziet**. |

## Signālu ģenerators

Noklikšķiniet uz rīkjoslas pogas 16, lai to atvērtu. Tas atskaņo atsauces skaņu salīdzināšanai pēc auss. Vēlreiz noklikšķiniet uz 16, lai atgrieztos pie rādījumiem.

[![Signālu ģenerators ar iezīmētām sešām vadības ierīču grupām](../../assets/screenshots/usage-signal-lv.png)](../../assets/screenshots/usage-signal-lv.png)

| Nē. | Kontrole | Ko tas dara |
|---|---|---|
| 1 | Kreisās/labās bultiņas un piezīme | Izvēlieties zemāku vai augstāku noti. Piezīme un frekvences zem tās parāda, kas tiks atskaņots. Galvenē ir redzama A4 formāta atsauce. |
| 2 | Mīnuss / skaitlis / plus | Iestatiet katra toņa nobīdi centos. Mīnuss to pazemina par vienu centu; plus to paaugstina. Varat arī ierakstīt numuru un nospiest Enter. Diapazons: -100 līdz +100. **Esc** atceļ rakstīšanu. |
| 3 | X blakus signālam | Noņemiet šo toni. Pēdējo signālu nevar noņemt. |
| 4 | Pievienot toni | Pievienojiet vēl vienu skaņu, līdz pat četrām kopā. Katrs saņem savu kompensāciju. |
| 5 | Sinusoīda / Mēlītes tembrs | **Sinusoīda** atskaņo tīru toni. **Mēlītes tembrs** pievieno virstoņus, lai atdarinātu niedru. |
| 6 | Atskaņot / Apturēt | Sāciet vai apturiet atsauces skaņu. Ja nav izvēlēta neviena nots, Play gaida pirmo atklāto noti. Kamēr skan signāls, mikrofona mērīšana tiek apturēta. |

Augšējais skaļrunis un skaļuma slīdnis kontrolē arī šo skaņu. **Ievade** karte paliek virs ģeneratora.

## WAV ieraksti

Mikrofona izvēlne 2 → **Analizēt ierakstu…** → atlasiet WAV failu → **Atvērt**. **Atcelt** atstāj pašreizējo ievadi nemainīgu. Failu karte aizstāj **Ievade**.

[![WAV atskaņošanas pogas un viļņu forma ar numurētām vadīklām](../../assets/screenshots/usage-file-lv.png)](../../assets/screenshots/usage-file-lv.png)

| Nē. | Kontrole | Ko tas dara |
|---|---|---|
| 1 | Atskaņot / Pauze | Atskaņot un izmērīt ierakstu; pauze pašreizējā pozīcijā. |
| 2 | Apturēt | Apstāties un atgriezties izvēlētās daļas sākumā. |
| 3 | Izlaist, lai sāktu | Pāriet uz atlasītās daļas sākumu. |
| 4 | Pāriet līdz beigām | Pārlēkt līdz beigām. |
| 5 | Cilpa | Atkārtojiet atlasīto daļu vai visu failu, ja nekas nav atlasīts. |
| 6 | Lupas mīnuss | Tāliniet, lai redzētu vairāk ieraksta. |
| 7 | Lupas plus | Tuviniet, lai detalizēti redzētu mazāku daļu. |
| 8 | Izvērsiet bultiņas | Parādiet visu ierakstu. |
| 9 | Notīrīt atlasi | Vēlreiz atlasiet visu ierakstu. |
| A | Viļņu forma un laika līnija | Noklikšķiniet, lai pārvietotu atskaņošanas pozīciju. Velciet pāri viļņu formai, lai atlasītu daļu. Velciet atskaņošanas galviņu vai laika līniju, lai pārvietotos pa skaņu. peles ritenīša tālummaiņa; Shift + ritenis pārvieto skatu uz sāniem. |
| B | Apakšējā pārskata josla | Noklikšķiniet vai velciet, lai pārvietotu redzamo logu pa ierakstu. |
| - | Faila nosaukums un laika skaitītājs | Galvene parāda faila nosaukumu, pašreizējo atrašanās vietu un kopējo ilgumu. |

Izmantojiet augšējo skaļruni un skaļuma slīdni, lai atskaņotu skaņu. Nelielā logā faila papildu vadīklas atrodas zem regulēšanas vadības pogas. Lai atgrieztos tiešraidē: pārtrauciet atskaņošanu → mikrofona izvēlne → izvēlieties savu mikrofonu → **Sākt mērīšanu**.

## Skaņas kartes kalibrēšana

Atveriet pulksteņa pogu 3 vai Iestatījumi → Skaņas kartes kalibrēšana → Atvērt. Tas koriģē skaņas kartes laiku katram mikrofonam atsevišķi. Nav jāatskaņo notis.

[![Kalibrēšanas posmi, statuss, mērījumi un darbības pogas](../../assets/screenshots/usage-calibration-lv.png)](../../assets/screenshots/usage-calibration-lv.png)

| Nē. | Apgabals vai kontrole | Ko tas nozīmē |
|---|---|---|
| 1 | Iesildīšanās → Mērīšana → Gatavs | Pašreizējais posms. Mērīšanas laikā parādās progresa indikators. |
| 2 | Statuss un rezultāts | Norāda, vai kalibrēšana nav veikta, darbojas, ir veiksmīga vai neuzticama. Izpildiet ziņojumu, ja tajā tiek prasīts mēģināt vēlreiz. |
| 3 | Pulksteņa figūras un grafiks | Pulksteņa nobīde: izmērīta laika kļūda. Stabilitāte: cik daudz tas mainās. Iztveršanas ātrums: audio paraugi sekundē. Pagājušais: pavadītais laiks. Atkritumi: trūkst audio bloku. Tie ir rādījumi, nevis iestatījumi. |
| 4 | Atgriezties / Atcelt | Atgriezties uz iepriekšējo ekrānu; mērīšanas laikā šī poga atceļ kalibrēšanu. |
| 5 | Kalibrēt / Kalibrēt vēlreiz | Sāciet mērījumu vai atkārtojiet to. Pagaidiet, līdz tas beidzas, parasti apmēram minūti. |

Sākumā tiek atvērts **Kalibrēt tagad** un sākas šis process. **Turpināt bez korekcijas** sāk regulēšanu bez šīs korekcijas. Pēc kalibrēšanas atgriezieties pie Tune un nospiediet Start.

## Tastatūra un mazi logi

| Kur | Atslēgas | Darbība |
|---|---|---|
| Galvenie ekrāni | 1 / 2 | Noskaņot / Iestatījumi. Šie taustiņi neizvēlas niedru skaitu. |
| Uztvērējs | A | Pārslēgt automātisko/manuālo piezīmju izvēli. |
| Piesprausta piezīme | Pa kreisi / pa labi vai komats / punkts | Iepriekšējā/nākamā piezīme. |
| Uztvērējs | **H**; **Space** ar mikrofona ieeju | Pārslēgt aizturēšanu. |
| Signālu ģenerators | **Space**; pa kreisi / pa labi; Uz leju / Uz augšu | Atskaņot/apstāties; mainīt vienu pustoni; mainīt vienu oktāvu. |
| WAV fails | **Space**, **Home**/**End**, **L**, **M** | Atskaņot/pauze, atlasītais sākums/beigas, cilpa, izslēgšana. |
| WAV fails | + / -, **F**, **S** | Tuvināt/tālināt, ietilpināt visu failu, pielāgot atlasīto daļu. |

Īsceļi nepārņem, kamēr rakstāt laukā vai izmantojat atvērtu dialoglodziņu. Nelielā logā izmantojiet cilnes Ievade / Piezīmes / Spektrs, rīkjoslas papildu vadīklu izvēlni un bultiņas blakus rezultātu kartēm.

## Ja nekas neparādās

Apturēt → pārbaudiet mikrofonu → Sākt. Esiet kluss, kamēr lietotne apgūst telpas troksni, pēc tam vienmērīgi turiet vienu noti. **Pārāk kluss** nozīmē, ka tas nevar dzirdēt pietiekami daudz skaņas. **Signāls neuzticams** nozīmē, ka ievade nav uzticama. Pelēka vadīkla bieži kļūst pieejama pēc apstāšanās, režīma maiņas vai piezīmes atlasīšanas; iemesla dēļ virziet kursoru virs tā.

Ja tiek atvērts kļūdas ziņojuma logs, ziņojums un informācija apraksta kļūdu. Tās pieejamās pogas ir:

| Poga | Darbība |
|---|---|
| Kopēt ziņojumu / Saglabāt ziņojumu | Kopējiet pārskatu vai saglabājiet to failā. |
| E-pasta ziņojumu / Rādīt žurnāla failu | Atveriet savu e-pasta lietojumprogrammu ar pārskatu vai atveriet žurnāla failu. |
| Pagaidiet / aizveriet un ziņojiet | Dodiet nereaģējošai lietotnei vairāk laika vai aizveriet to un sagatavojiet tās pārskatu. |
| Aizvērt / Palaist vēlreiz | Aizveriet pārskata logu vai mēģiniet vēlreiz palaist lietotni. |
