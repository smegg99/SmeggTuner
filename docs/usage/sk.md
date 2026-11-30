# SmeggTuner: Používateľská príručka

SmeggTuner 1.4.9

[Používateľská príručka (smeggtuner.com)](https://smeggtuner.com/sk/docs/)

1. [Prvé použitie](#prvé-použitie)
2. [Ladiaca obrazovka](#ladiaca-obrazovka)
3. [Každé tlačidlo na paneli s nástrojmi](#každé-tlačidlo-na-paneli-s-nástrojmi)
4. [Nastavenia](#nastavenia)
5. [Generátor signálu](#generátor-signálu)
6. [WAV nahrávky](#wav-nahrávky)
7. [Kalibrácia zvukovej karty](#kalibrácia-zvukovej-karty)
8. [Klávesnica a malé okná](#klávesnica-a-malé-okná)
9. [Ak sa nič nezobrazí](#ak-sa-nič-nezobrazí)

Umiestnite kurzor myši na tlačidlo a chvíľu počkajte, kým uvidíte, čo robí. Nie je potrebné žiadne kliknutie. Kliknutím na obrázok ho zväčšíte. Vyberie sa farebné tlačidlo; bledé tlačidlo nie je v aktuálnom režime dostupné.

Táto príručka a jej obrázky sú dostupné offline prostredníctvom používateľského rozhrania **Pomocník** alebo O aplikácii → Ako používať SmeggTuner. Informácie → Zásady ochrany osobných údajov vysvetľujú, ako aplikácia narába s vašimi údajmi, a to aj bez internetového pripojenia.

V systéme Android povoľte po zobrazení výzvy prístup k mikrofónu. Ak odmietnete, stále môžete analyzovať súbor WAV. Záznam zvuku sa zastaví, keď aplikáciu opustíte. Na telefóne tuner zobrazuje vždy jeden graf: karty nad ním prepínajú medzi Input, Notes a Spectrum. Výstupná hlasitosť je tam v **Nastavenia** a **Pomocník** a **O aplikácii** sú samostatné miestnosti vedľa **Ladenie** a **Nastavenia**. Nastavenia iba na pracovnej ploche, ako napríklad systémová lišta, sa nevzťahujú na Android.

## Prvé použitie

1. [Stiahnite si a nainštalujte](https://smeggtuner.com/sk/#downloads) → otvorte **SmeggTuner** z ponuky aplikácií.
2. Zapojte mikrofón → otvorte ponuku mikrofónu → vyberte ho.
3. Na prvý pokus zvoľte jednojazýčkový register na akordeóne. Nechajte vybraté **Automaticky**, **Jeden tón** a **Jazýčky** 1.
4. Kliknite na zelený trojuholník **Spustiť**. Ak sa opýtate: **Kalibrovať teraz** → počkajte asi minútu → **Späť** → znova **Spustiť**.
5. Počas prvých sekúnd zostaňte ticho → hrajte nepretržite jednu notu → prečítajte si číslo pod **Jazýček 1**. Negatívne čítanie znamená, že poznámka je plochá. Pozitívne čítanie znamená, že nota je ostrá. Nula znamená, že nota je zladená.
6. Po dokončení kliknite na štvorec **Zastaviť**.

Plátky Tremolo sú zámerne odsadené. Nemusia všetky čítať nulu.

## Ladiaca obrazovka

V tomto príklade sú vybraté všetky tri harmonikové jazýčky, takže je viditeľná každá výsledková karta.

[![Všetky karty na obrazovke ladenia označené A až G](../../assets/screenshots/usage-sk.png)](../../assets/screenshots/usage-sk.png)

| kard | Čo ukazuje alebo robí |
|---|---|
| A - Vstup | Zvuk dosahujúci mikrofón. Jeho hlavička zobrazuje vstupnú úroveň počas behu. **Príliš silný signál** znamená, že zvuk preťažuje vstup; presuňte sa ďalej alebo znížte vstupnú úroveň. |
| B - Tóny | Rozsah nôt. Kliknutím na poznámku ju vyberiete ručne. Podržaním myši sa táto nota tiež prehrá, pokiaľ nie je stlmený výstup; ťahaním sa presúvate medzi poznámkami. **Automaticky** sa vráti k automatickej detekcii. V režime Akordy kliknutie prehrá notu, ale nepripne ju. |
| C - Spektrum | Frekvencie vo zvuku. Vrcholy vám pomôžu vidieť trstiny a ich podtóny. Toto je displej, nie tlačidlo. |
| D - Poznámka a A4 | Názov noty, frekvencia v Hz a stav. **Ustálené** sa zobrazí, keď má tuner stabilnú hodnotu. Kliknite na číslo **A4**, zadajte referenčnú výšku a stlačte **Enter**. Rozsah je 430-450 Hz; **Esc** zruší úpravu. Nechajte ho na 440, pokiaľ nepotrebujete ďalšiu referenciu. |
| E - Stupnica odchýlky | Ukazuje, ako ďaleko je zvuk od zvolenej výšky tónu: ľavá je nižšia, pravá je vyššia, stred je nula. |
| F - Jazýček 1 / Jazýček 2 / Jazýček 3 | Každá karta ukazuje odchýlku tohto jazýčka. Prázdny výsledok alebo výsledok **nepočuť** nie je nula. Oktávy a akordy menia zvuky, ktoré tieto karty predstavujú. |
| F - Porazte 1 až 2 | Rýchlosť úderu medzi prvým a druhým jazýčkom. |
| F - Porazte 2 až 3 | Rýchlosť úderu medzi druhým a tretím jazýčkom. |
| G - Spodná lišta | Názov aplikácie, verzia, správy, **Pomocník** a **O aplikácii**. Chybové hlásenie vysvetľuje akciu, ktorá zlyhala. |

V malom okne sa Input / Notes / Spectrum stanú kartami. Tlačidlo ovládania ladenia otvára ďalšie ovládacie prvky panela nástrojov. Ľavé/pravé tlačidlá vedľa výsledkových kariet zobrazujú ostatné výsledky, ak sa nezmestia všetky.

## Každé tlačidlo na paneli s nástrojmi

[![Zväčšený panel nástrojov s každým ovládacím prvkom očíslovaným od 1 do 22](../../assets/screenshots/usage-toolbar-sk.png)](../../assets/screenshots/usage-toolbar-sk.png)

| Nie | Tlačidlo alebo ovládanie | Čo robiť |
|---|---|---|
| 1 | Spustiť / Zastaviť | Zelený trojuholník: počúvajte mikrofón. Štvorec: prestaňte počúvať. Pre súbor WAV použite jeho vlastné tlačidlo Prehrať. |
| 2 | Mikrofón / ponuka súborov | Ak chcete otvoriť súbor WAV, vyberte **Predvolené zariadenie systému**, pomenovaný mikrofón alebo **Analyzovať nahrávku…**. **Obnoviť zoznam zariadení** hľadá novo pripojený mikrofón. Ak chcete zmeniť vstup, najprv zastavte. |
| 3 | Hodiny / kalibrácia | Otvorte kalibráciu zvukovej karty. Toto pripomenutie sa zobrazí, keď kalibrácia chýba, je nespoľahlivá alebo prebieha. Kalibráciu môžete otvoriť aj z Nastavenia. |
| 4 | Automaticky | Nechajte aplikáciu vybrať notu, ktorú hráte. |
| 5 | Šípka doľava | S pripnutou poznámkou vyberte ďalšiu nižšiu poznámku. |
| 6 | Názov poznámky | Kliknutím pripnete aktuálnu poznámku. Kliknite znova alebo použite **Automaticky**, aby ste ho uvoľnili. |
| 7 | Šípka doprava | S pripnutou notou vyberte ďalšiu vyššiu notu. |
| 8 | Jeden tón | Odmerajte jednu notu s až troma jazýčkami súčasne znejúcimi. |
| 9 | Oktávy | Odmerajte notu spolu s jej hornými oktávami. |
| 10 | Akordy | Odmerajte akord s tromi tónmi. Tlačidlá pripínania poznámok a výberu jazýčkov sú tu deaktivované. |
| 11 | Trstina 1 | Zahrňte prvú trstinu. V Octaves je to základná nota a zostáva zapnutá. |
| 12 | Trstina 2 | Zahrňte druhú trstinu. V oktávach zaraďte tón o oktávu vyššie. |
| 13 | Trstina 3 | Zahrňte tretiu trstinu. V oktávach zaraďte notu o dve oktávy vyššie. Aspoň jeden plátok musí zostať vybraný v Single note. |
| 14 | Hovorca | Vypnutie alebo zapnutie zvuku aplikácie: referenčné tóny a prehrávanie WAV. Toto nevypne mikrofón. |
| 15 | Posuvník hlasitosti | Zmeňte, ako hlasno aplikácia prehráva zvuk. Percento zobrazíte umiestnením kurzora myši. Ak je posuvník deaktivovaný, najskôr zapnite zvuk. |
| 16 | Symbol vlny | Otvorte alebo zatvorte generátor signálu popísaný nižšie. |
| 17 | Snehová vločka | Podržte každé stabilné čítanie, kým sa poznámka neskončí. Opätovným kliknutím túto funkciu vypnete. |
| 18 | Ucho | Naučte sa znova hluk v pozadí miestnosti. Zostaňte ticho asi štyri sekundy. Dostupné, keď je mikrofón spustený a ešte sa neučí. |
| 19 | Ladenie | Vráťte sa na obrazovku ladenia. |
| 20 | Nastavenia | Otvorte nastavenia popísané nižšie. |
| 21 | Pomocník | Zobrazte vstavané pokyny a klávesové skratky. Zatvorte pomocou **X**. |
| 22 | O aplikácii | Zobrazte verziu, príručku na používanie offline, zásady ochrany osobných údajov a licenciu. Použite e-mailový odkaz na kontaktovanie technickej podpory alebo Ko-fi na darovanie. Zatvorte pomocou **X**. |

## Nastavenia

Zmeny sa ukladajú automaticky. Kliknutím na **Ladenie** sa vrátite.

[![Štyri skupiny nastavení sú rozšírené: mikrofón, detekcia, hodnoty a vzhľad](../../assets/screenshots/usage-settings-sk.png)](../../assets/screenshots/usage-settings-sk.png)

| Skupina | Kontrola | Význam |
|---|---|---|
| A - Mikrofón | Vstupné zariadenie + šípka obnovenia | Vyberte mikrofón; po pripojení obnovte zoznam. Pred zmenou zastavte ladenie. |
| A | Hučanie v sieti: Žiadne / 50 Hz / 60 Hz | Nechajte **Žiadne**, pokiaľ nebudete počuť bzučanie zo siete. Vyberte vhodnú frekvenciu na filtrovanie. Pred zmenou prestaňte ladiť. |
| A | Kalibrácia zvukovej karty: Otvorená | Zobrazte kalibračnú obrazovku bez spustenia merania. |
| A | Kalibrovať / Zrušiť | Spustite kalibráciu alebo zrušte spustenú kalibráciu. Blízky text zobrazuje jeho stav. |
| A | Automatická regulácia vstupnej úrovne | Nechajte aplikáciu upraviť úroveň mikrofónu počas merania, ak to zariadenie podporuje. |
| B - Detekcia | Rýchla / Vyvážená / Stabilná | **Rýchla** rýchlo sleduje zmeny, ale môže zvoliť nesprávnu poznámku. **Vyvážená** je stredné nastavenie. **Stabilná** mení poznámky pomalšie. |
| B | Transponovať: mínus / plus | Nastavte, koľko poltónov nástroj znie nad názvami nôt, od 0 do 11. Používa sa v režime Single Note. Ponechajte 0 pre netransponovaný nástroj. |
| B | Priebežne merať ručne vybraný tón | Zobraziť aktualizácie pred uzamknutím ručne vybratej poznámky. |
| B | Uzamknúť frekvenciu A4 | Zabráňte zmenám v poli A4 na obrazovke ladenia. |
| C - Merania | Tolerancie: Reed / Beat | Napíšte, akú veľkú odchýlku akceptujete. Menšie čísla znamenajú prísnejšie posudzovanie. Tieto nastavenia nemenia zvuk. |
| C | Jednotka odchýlky: Jednotky / centy | Vyberte spôsob zobrazenia odchýlky jazýčka. Jednotka je 0,06 % frekvencie noty; cent je jedna stotina poltónu. |
| C | Jednotka frekvencie rázov | Zvoľte **Hz** na čítanie tepovej frekvencie v hertzoch. Druhé tlačidlo zobrazuje jednotku zvolenú pre odchýlku jazýčka. |
| C | Názvy tónov | Zvoľte si medzinárodné B, nemecké **H**, Do Re Mi, alebo poľské C Cis D... H mená. |
| D - Vzhľad | Téma: Systém / Svetlý / Tmavý | Postupujte podľa motívu pracovnej plochy alebo vyberte svetlú alebo tmavú obrazovku. |
| D | Prízvuk: Desktop / Vlastné | Postupujte podľa farby pracovnej plochy alebo si vyberte svoju vlastnú. V časti **Vlastná** kliknutím na farebný štvorec otvorte výber. Vyberte farbu → **Prijať**. **Zrušiť** alebo **X** zahodí výber. |
| D | Výber farieb | Kliknite na prednastavený štvorec, zadajte kód farby do #rrggbb alebo potiahnite **Odtieň** (farba), **Sýtosť** (sila farby) a **Jas** (jas). Štvorec ukážky zobrazuje vašu voľbu. **Prijať** to aplikuje; Zrušiť / X ho zahodí. |
| D | Jazyk | Vyberte jazyk zobrazenia zo zoznamu. |
| D | Pri zatvorení minimalizovať do oblasti oznámení | Zatvorením okna zostane aplikácia spustená vedľa hodín na pracovnej ploche. Kliknite na ikonu na paneli, aby ste ju skryli/zobrazili; ponuka zásobníka má **Zobraziť** a **Ukončiť**. |

## Generátor signálu

Kliknutím na tlačidlo 16 panela s nástrojmi ho otvoríte. Prehráva referenčný zvuk na porovnanie podľa ucha. Opätovným kliknutím na 16 sa vrátite k hodnotám.

[![Generátor signálu s označenými šiestimi skupinami ovládacích prvkov](../../assets/screenshots/usage-signal-sk.png)](../../assets/screenshots/usage-signal-sk.png)

| Nie | Kontrola | Čo to robí |
|---|---|---|
| 1 | Šípky doľava / doprava a poznámka | Vyberte si nižšiu alebo vyššiu notu. Nota a frekvencie pod ňou ukazujú, čo bude hrať. Hlavička zobrazuje referenciu A4. |
| 2 | Mínus / číslo / plus | Nastavte posun každého tónu v centoch. Mínus ju zníži o jeden cent; plus to zvyšuje. Môžete tiež zadať číslo a stlačiť Enter. Rozsah: -100 až +100. **Esc** zruší písanie. |
| 3 | X vedľa tónu | Odstráňte tento tón. Posledný tón nie je možné odstrániť. |
| 4 | Pridať hlas | Pridajte ďalší zvuk, spolu až štyri. Každý dostane svoj vlastný offset. |
| 5 | Sínusovka / Zvuk jazýčka | **Sínusovka** hrá čistý tón. **Zvuk jazýčka** pridáva podtóny na imitáciu trstiny. |
| 6 | Prehrať / Zastaviť | Spustenie alebo zastavenie referenčného zvuku. Ak nie je vybratá žiadna nota, Play čaká na prvú zistenú notu. Kým zaznie tón, meranie mikrofónom sa pozastaví. |

Tento zvuk ovláda aj horný reproduktor a posúvač hlasitosti. Karta **Vstup** zostáva nad generátorom.

## WAV nahrávky

Ponuka mikrofónu 2 → **Analyzovať nahrávku…** → vyberte súbor WAV → **Otvoriť**. **Zrušiť** ponechá aktuálny vstup nezmenený. Kartotéka nahrádza **Vstup**.

[![Tlačidlá prehrávania WAV a priebeh s očíslovanými ovládacími prvkami](../../assets/screenshots/usage-file-sk.png)](../../assets/screenshots/usage-file-sk.png)

| Nie | Kontrola | Čo to robí |
|---|---|---|
| 1 | Prehrať / Pozastaviť | Prehrajte a zmerajte nahrávku; pozastaviť na aktuálnej pozícii. |
| 2 | Zastaviť | Zastavte a vráťte sa na začiatok vybranej časti. |
| 3 | Preskočiť na začiatok | Skok na začiatok vybranej časti. |
| 4 | Preskočiť na koniec | Skok na jeho koniec. |
| 5 | Slučka | Zopakujte vybranú časť alebo celý súbor, ak nie je vybraté nič. |
| 6 | Lupa mínus | Oddialením zobrazíte viac zo záznamu. |
| 7 | Lupa plus | Priblížením zobrazíte menšiu časť detailne. |
| 8 | Rozbaľte šípky | Ukážte celú nahrávku. |
| 9 | Vymazať výber | Znova vyberte celú nahrávku. |
| A | Priebeh a časová os | Kliknutím presuniete pozíciu prehrávania. Ťahaním po krivke vyberte časť. Potiahnutím prehrávacej hlavy alebo časovej osy sa môžete pohybovať po zvuku. Zoom kolieska myši; Shift + koliesko posúva pohľad do strán. |
| B | Spodný prehľadový pás | Kliknutím alebo potiahnutím presúvate viditeľné okno cez záznam. |
| - | Názov súboru a počítadlo času | Hlavička zobrazuje názov súboru, aktuálnu pozíciu a celkové trvanie. |

Na prehrávanie zvuku použite horný reproduktor a posúvač hlasitosti. V malom okne sú ďalšie ovládacie prvky súboru pod tlačidlom ovládania ladenia. Ak sa chcete vrátiť k živému ladeniu: zastavte prehrávanie → ponuka mikrofónu → vyberte svoj mikrofón → **Spustiť**.

## Kalibrácia zvukovej karty

Otvorte tlačidlo hodín 3 alebo Nastavenia → Kalibrácia zvukovej karty → Otvoriť. Opravuje časovanie zvukovej karty, zvlášť pre každý mikrofón. Nie je potrebné hrať žiadnu notu.

[![Kalibračné stupne, stav, merania a akčné tlačidlá](../../assets/screenshots/usage-calibration-sk.png)](../../assets/screenshots/usage-calibration-sk.png)

| Nie | Oblasť alebo kontrola | Čo to znamená |
|---|---|---|
| 1 | Zahrievanie → Meranie → Hotovo | Súčasná fáza. Počas merania sa zobrazí indikátor priebehu. |
| 2 | Stav a výsledok | Hovorí, či kalibrácia chýba, prebieha, je úspešná alebo nespoľahlivá. Postupujte podľa správy, ak vás požiada o zopakovanie. |
| 3 | Hodiny čísla a graf | Offset hodín: nameraná chyba časovania. Stabilita: ako veľmi sa líši. Vzorkovacia frekvencia: zvukové vzorky za sekundu. Uplynulý: čas strávený. Výpadky: chýbajúce zvukové bloky. Toto sú údaje, nie nastavenia. |
| 4 | Späť / Zrušiť | Návrat na predchádzajúcu obrazovku; počas merania toto tlačidlo zruší kalibráciu. |
| 5 | Kalibrovať / Kalibrovať znova | Spustite meranie alebo ho zopakujte. Počkajte, kým to skončí, zvyčajne asi minútu. |

Pri prvom spustení sa otvorí **Kalibrovať teraz** a spustí tento proces. **Pokračovať bez korekcie** spustí ladenie bez tejto korekcie. Po kalibrácii sa vráťte do Tune a stlačte Start.

## Klávesnica a malé okná

| Kde | Keys | Akcia |
|---|---|---|
| Hlavné obrazovky | 1 / 2 | Ladenie / Nastavenia. Tieto klávesy nevyberajú počty jazýčkov. |
| Tuner | A | Prepnutie automatického/manuálneho výberu noty. |
| Pripnutá poznámka | Doľava / doprava alebo čiarka / bodka | Predchádzajúca/nasledujúca poznámka. |
| Tuner | **H**; **Space** s mikrofónovým vstupom | Prepnúť podržanie. |
| Generátor signálu | **Space**; Vľavo / Vpravo; Dolu / hore | Prehrať/zastaviť; zmeniť jeden poltón; zmeniť jednu oktávu. |
| WAV súbor | **Space**, **Home** / **End**, **L**, **M** | Prehrať/pozastaviť, vybratý začiatok/koniec, slučka, stlmenie zvuku. |
| WAV súbor | + / -, **F**, **S** | Priblížiť/oddialiť, prispôsobiť celý súbor, prispôsobiť vybranú časť. |

Skratky sa nepreberajú, keď píšete do poľa alebo používate otvorené dialógové okno. V malom okne použite karty Vstup / Poznámky / Spektrum, ponuku doplnkových ovládacích prvkov na paneli s nástrojmi a šípky vedľa kariet výsledkov.

## Ak sa nič nezobrazí

Stop → skontrolujte mikrofón → Štart. Zostaňte ticho, kým sa aplikácia naučí hluk miestnosti, a potom pevne podržte jednu notu. **Príliš slabý zvuk** znamená, že nepočuje dostatok zvuku. **Nespoľahlivý signál** znamená, že vstup nie je spoľahlivý. Sivý ovládací prvok je často dostupný po zastavení, zmene režimu alebo výbere noty; umiestnite kurzor myši naň z dôvodu.

Ak sa otvorí okno s chybovým hlásením, hlásenie a podrobnosti popisujú chybu. Jeho dostupné tlačidlá sú:

| Tlačidlo | Akcia |
|---|---|
| Kopírovať hlásenie / Uložiť hlásenie | Skopírujte prehľad alebo ho uložte do súboru. |
| E-mailový prehľad / Zobraziť súbor denníka | Otvorte svoju e-mailovú aplikáciu s prehľadom alebo otvorte súbor denníka. |
| Počkajte / zatvorte a nahláste sa | Dajte nereagujúcej aplikácii viac času alebo ju zatvorte a pripravte jej správu. |
| Zavrieť / Spustiť znova | Zatvorte okno s prehľadom alebo skúste aplikáciu spustiť znova. |
