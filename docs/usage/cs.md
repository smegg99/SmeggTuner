# SmeggTuner: Uživatelská příručka

SmeggTuner 1.4.9

[Uživatelská příručka (smeggtuner.com)](https://smeggtuner.com/cs/docs/)

1. [První použití](#první-použití)
2. [Obrazovka ladění](#obrazovka-ladění)
3. [Každé tlačítko na panelu nástrojů](#každé-tlačítko-na-panelu-nástrojů)
4. [Nastavení](#nastavení)
5. [Generátor signálu](#generátor-signálu)
6. [WAV nahrávky](#wav-nahrávky)
7. [Kalibrace zvukové karty](#kalibrace-zvukové-karty)
8. [Klávesnice a malá okna](#klávesnice-a-malá-okna)
9. [Pokud se nic neobjeví](#pokud-se-nic-neobjeví)

Umístěte kurzor na tlačítko a chvíli počkejte, až uvidíte, co dělá. Není potřeba žádné kliknutí. Kliknutím na obrázek jej zvětšíte. Je vybráno barevné tlačítko; světlé tlačítko není v aktuálním režimu k dispozici.

Tato příručka a její obrázky jsou dostupné offline prostřednictvím **Nápověda** nebo O aplikaci → Jak používat SmeggTuner. O aplikaci → Zásady ochrany osobních údajů vysvětlují, jak aplikace nakládá s vašimi daty, a to i bez připojení k internetu.

V systému Android povolte na požádání přístup k mikrofonu. Pokud odmítnete, stále můžete analyzovat soubor WAV. Záznam zvuku se zastaví, když aplikaci opustíte. Na telefonu tuner zobrazuje vždy jeden graf: karty nad ním přepínají mezi vstupem, poznámkami a spektrem. Výstupní hlasitost je tam v **Nastavení** a **Nápověda** a **O aplikaci** jsou samostatné místnosti vedle **Ladění** a **Nastavení**. Nastavení pouze na ploše, jako je systémová lišta, neplatí pro Android.

## První použití

1. [Stáhněte a nainstalujte](https://smeggtuner.com/cs/#downloads) → otevřete **SmeggTuner** z nabídky aplikací.
2. Zapojte mikrofon → otevřete nabídku mikrofonu → vyberte jej.
3. Pro první pokus zvolte na akordeonu jednoplátkový rejstřík. Nechte vybrané **Automaticky**, **Jeden tón** a **Jazýčky** 1.
4. Klikněte na zelený trojúhelník **Spustit**. Na dotaz: **Kalibrovat nyní** → počkejte asi minutu → **Zpět** → znovu **Spustit**.
5. Prvních pár sekund zůstaňte zticha → hrajte plynule jednu notu → přečtěte si číslo pod **Jazýček 1**. Negativní čtení znamená, že nota je plochá. Pozitivní čtení znamená, že nota je ostrá. Nula znamená, že tón je v souladu.
6. Po dokončení klikněte na čtverec **Zastavit**.

Plátky Tremolo jsou záměrně odsazeny. Nemusí všechny číst nulu.

## Obrazovka ladění

V tomto příkladu jsou vybrány všechny tři pláty akordeonu, takže je vidět každá výsledková karta.

[![Všechny karty na obrazovce ladění, označené A až G](../../assets/screenshots/usage-cs.png)](../../assets/screenshots/usage-cs.png)

| Card | Co ukazuje nebo dělá |
|---|---|
| A - Vstup | Zvuk dosahující mikrofonu. Jeho záhlaví zobrazuje vstupní úroveň při běhu. **Příliš silný signál** znamená, že zvuk přetěžuje vstup; přesuňte se dále nebo snižte vstupní úroveň. |
| B - Tóny | Rozsah not. Kliknutím na poznámku ji vyberete ručně. Podržením myši se tato nota také zahraje, pokud není výstup ztlumen; tažením se pohybujete mezi poznámkami. **Automaticky** se vrátí k automatické detekci. V režimu Chords kliknutí zahraje notu, ale nepřipne ji. |
| C - Spektrum | Frekvence ve zvuku. Vrcholy vám pomohou vidět rákosí a jejich podtext. Toto je displej, ne tlačítko. |
| D - Poznámka a A4 | Název noty, frekvence v Hz a stav. **Ustáleno** se objeví, když má tuner stabilní hodnotu. Klikněte na číslo **A4**, zadejte referenční výšku a stiskněte **Enter**. Rozsah je 430-450 Hz; **Esc** zruší úpravy. Nechte to na 440, pokud nepotřebujete další odkaz. |
| E - Stupnice odchylky | Ukazuje, jak daleko je zvuk od zvolené výšky: vlevo je nižší, vpravo je vyšší, střed je nula. |
| F - Jazýček 1 / Jazýček 2 / Jazýček 3 | Každá karta ukazuje odchylku rákosu. Prázdný výsledek nebo výsledek **není slyšet** není nula. Oktávy a akordy mění zvuky, které tyto karty představují. |
| F - Porazte 1 až 2 | Rychlost úderu mezi prvním a druhým plátkem. |
| F - Porazte 2 až 3 | Rychlost úderu mezi druhým a třetím plátkem. |
| G - Spodní lišta | Název aplikace, verze, zprávy, **Nápověda** a **O aplikaci**. Chybová zpráva zde vysvětluje akci, která selhala. |

V malém okně se Input / Notes / Spectrum stanou kartami. Tlačítko ovládání ladění otevírá další ovládací prvky panelu nástrojů. Tlačítka vlevo/vpravo vedle karet výsledků zobrazují ostatní výsledky, pokud se všechny nehodí.

## Každé tlačítko na panelu nástrojů

[![Zvětšený panel nástrojů s každým ovládacím prvkem očíslovaným od 1 do 22](../../assets/screenshots/usage-toolbar-cs.png)](../../assets/screenshots/usage-toolbar-cs.png)

| Ne. | Tlačítko nebo ovládání | co dělat |
|---|---|---|
| 1 | Spustit / Zastavit | Zelený trojúhelník: poslouchejte mikrofon. Čtverec: přestaň poslouchat. Pro soubor WAV použijte vlastní tlačítko Přehrát. |
| 2 | Nabídka mikrofonu / souboru | Chcete-li otevřít soubor WAV, vyberte **Výchozí zařízení systému**, pojmenovaný mikrofon nebo **Analyzovat nahrávku…**. **Obnovit seznam zařízení** hledá nově připojený mikrofon. Chcete-li změnit vstup, nejprve zastavte. |
| 3 | Hodiny / kalibrace | Otevřete kalibraci zvukové karty. Toto připomenutí se zobrazí, když kalibrace chybí, je nespolehlivá nebo probíhá. Kalibraci můžete otevřít také z Nastavení. |
| 4 | Automaticky | Nechte aplikaci vybrat notu, kterou hrajete. |
| 5 | Šipka doleva | S připnutou notou vyberte další nižší notu. |
| 6 | Název poznámky | Kliknutím připnete aktuální poznámku. Klikněte znovu nebo použijte **Automaticky** k uvolnění. |
| 7 | Šipka vpravo | S připnutou notou vyberte další vyšší notu. |
| 8 | Jeden tón | Změřte jednu notu s až třemi plátky znějícími dohromady. |
| 9 | Oktávy | Změřte notu spolu s jejími horními oktávami. |
| 10 | Akordy | Změřte akord se třemi tóny. Tlačítka připínání a výběru jazýčku jsou zde deaktivována. |
| 11 | Rákosí 1 | Zahrňte první rákos. V Octaves je to základní tón a zůstává. |
| 12 | Rákosí 2 | Zahrňte druhý rákos. V oktávách zahrňte tón o oktávu výš. |
| 13 | Rákosí 3 | Zahrňte třetí rákos. V oktávách zahrňte notu o dvě oktávy výš. V Single note musí zůstat vybrán alespoň jeden plátek. |
| 14 | Mluvčí | Ztlumení nebo zapnutí zvuku aplikace: referenční tóny a přehrávání WAV. Tím se mikrofon neztlumí. |
| 15 | Posuvník hlasitosti | Změňte, jak hlasitě aplikace přehrává zvuk. Umístěním kurzoru zobrazíte procento. Pokud je posuvník deaktivován, nejprve ztlumit. |
| 16 | Symbol vlny | Otevřete nebo zavřete generátor signálu popsaný níže. |
| 17 | Sněhová vločka | Podržte každé stabilní čtení, dokud poznámka neskončí. Opětovným kliknutím toto vypnete. |
| 18 | ucho | Naučte se znovu hluk v místnosti. Zůstaňte potichu asi čtyři sekundy. K dispozici, když mikrofon běží a ještě se neučí. |
| 19 | Ladění | Vraťte se na obrazovku ladění. |
| 20 | Nastavení | Otevřete nastavení popsaná níže. |
| 21 | Nápověda | Zobrazit vestavěné pokyny a klávesové zkratky. Zavřete pomocí **X**. |
| 22 | O aplikaci | Zobrazit verzi, průvodce používáním offline, zásady ochrany osobních údajů a licenci. Použijte e-mailový odkaz pro kontaktování technické podpory nebo Ko-fi pro darování. Zavřete pomocí **X**. |

## Nastavení

Změny se automaticky uloží. Klepnutím na **Ladění** se vrátíte.

[![Čtyři skupiny nastavení jsou rozšířeny: mikrofon, detekce, hodnoty a vzhled](../../assets/screenshots/usage-settings-cs.png)](../../assets/screenshots/usage-settings-cs.png)

| Skupina | Ovládání | Význam |
|---|---|---|
| A - Mikrofon | Vstupní zařízení + šipka pro obnovení | Vyberte mikrofon; obnovte seznam po připojení. Před změnou zastavte ladění. |
| A | Síťový brum: Žádný / 50 Hz / 60 Hz | Nechte **Žádné**, pokud neuslyšíte hučení sítě. Vyberte vhodnou frekvenci pro filtrování. Před změnou přestaňte ladit. |
| A | Kalibrace zvukové karty: Otevřít | Zobrazit kalibrační obrazovku bez zahájení měření. |
| A | Kalibrovat / Zrušit | Spusťte kalibraci nebo zrušte probíhající kalibraci. Blízký text ukazuje jeho stav. |
| A | Automatická regulace vstupní úrovně | Nechte aplikaci upravit úroveň mikrofonu během měření, pokud to zařízení podporuje. |
| B - Detekce | Rychlá / Vyvážená / Stabilní | **Rychlá** sleduje změny rychle, ale může zvolit špatnou notu. **Vyvážená** je střední nastavení. **Stabilní** mění poznámky pomaleji. |
| B | Transponovat: mínus / plus | Nastavte, kolik půltónů nástroj zní nad názvy svých not, od 0 do 11. Používá se v režimu Single Note. Ponechte 0 pro netransponovaný nástroj. |
| B | Průběžně měřit ručně vybraný tón | Zobrazit aktualizace před uzamčením ručně vybrané poznámky. |
| B | Uzamknout frekvenci A4 | Zabraňte změnám v poli A4 na obrazovce ladění. |
| C - Měření | Tolerance: Reed / Beat | Napište, jakou odchylku přijímáte. Menší čísla znamenají přísnější úsudek. Tato nastavení nemění zvuk. |
| C | Jednotka odchylky: Jednotky / centy | Zvolte způsob zobrazení odchylky jazýčku. Jednotka je 0,06 % frekvence tónu; cent je jedna setina půltónu. |
| C | Jednotka frekvence záznějů | Zvolte **Hz** pro čtení tepové frekvence v hertzech. Druhé tlačítko ukazuje jednotku vybranou pro odchylku jazýčku. |
| C | Názvy tónů | Vyberte mezinárodní názvy B, německé **H**, Do Re Mi nebo polské C Cis D... H. |
| D - Vzhled | Téma: Systém / Světlý / Tmavý | Postupujte podle motivu plochy nebo zvolte světlou nebo tmavou obrazovku. |
| D | Akcent: Desktop / Custom | Postupujte podle barvy plochy nebo si vyberte svou vlastní. Pod **Vlastní** kliknutím na barevný čtverec otevřete výběr. Vyberte barvu → **Přijmout**. **Zrušit** nebo **X** zahodí volbu. |
| D | Výběr barvy | Klikněte na přednastavený čtverec, zadejte kód barvy do #rrggbb nebo přetáhněte **Odstín** (barva), **Sytost** (síla barvy) a **Jas** (jas). Čtvereček náhledu zobrazuje vaši volbu. **Přijmout** to aplikuje; Zrušit / X jej zahodí. |
| D | Jazyk | Vyberte jazyk zobrazení ze seznamu. |
| D | Při zavření minimalizovat do oznamovací oblasti | Po zavření okna zůstane aplikace spuštěna vedle hodin na ploše. Klepnutím na ikonu na hlavním panelu ji skryjete/zobrazíte; nabídka zásobníku má **Zobrazit** a **Ukončit**. |

## Generátor signálu

Klepnutím na tlačítko 16 panelu nástrojů jej otevřete. Přehraje referenční zvuk pro srovnání sluchem. Opětovným kliknutím na 16 se vrátíte k hodnotám.

[![Generátor signálu s označenými šesti skupinami ovládacích prvků](../../assets/screenshots/usage-signal-cs.png)](../../assets/screenshots/usage-signal-cs.png)

| Ne. | Ovládání | Co to dělá |
|---|---|---|
| 1 | Šipky vlevo / vpravo a poznámka | Vyberte nižší nebo vyšší tón. Nota a frekvence pod ní ukazují, co bude hrát. V záhlaví je uveden odkaz A4. |
| 2 | Mínus / číslo / plus | Nastavte offset každého tónu v centech. Mínus ji sníží o jeden cent; plus to zvedne. Můžete také zadat číslo a stisknout Enter. Rozsah: -100 až +100. **Esc** ruší psaní. |
| 3 | X vedle tónu | Odstraňte ten tón. Poslední tón nelze odstranit. |
| 4 | Přidat hlas | Přidejte další zvuk, až čtyři dohromady. Každý dostane svůj vlastní offset. |
| 5 | Sinusovka / Zvuk jazýčku | **Sinusovka** hraje čistý tón. **Zvuk jazýčku** přidává podtóny pro napodobení plátku. |
| 6 | Přehrát / Zastavit | Spuštění nebo zastavení referenčního zvuku. Pokud není vybrána žádná nota, Play čeká na první detekovanou notu. Zatímco zazní tón, měření mikrofonem se pozastaví. |

Tento zvuk ovládá také horní reproduktor a posuvník hlasitosti. Nad generátorem zůstává karta **Vstup**.

## WAV nahrávky

Nabídka mikrofonu 2 → **Analyzovat nahrávku…** → vyberte soubor WAV → **Otevřít**. **Zrušit** ponechá aktuální vstup beze změny. Karta souborů nahrazuje **Vstup**.

[![Tlačítka přehrávání WAV a průběh s číslovanými ovládacími prvky](../../assets/screenshots/usage-file-cs.png)](../../assets/screenshots/usage-file-cs.png)

| Ne. | Ovládání | Co to dělá |
|---|---|---|
| 1 | Přehrát / Pozastavit | Přehrajte a změřte nahrávku; pozastavit na aktuální pozici. |
| 2 | Zastavit | Zastavte a vraťte se na začátek vybrané části. |
| 3 | Přeskočit na začátek | Skok na začátek vybrané části. |
| 4 | Přejít na konec | Skok na jeho konec. |
| 5 | Smyčka | Opakujte vybranou část nebo celý soubor, pokud není vybráno nic. |
| 6 | Lupa mínus | Oddálením zobrazíte více ze záznamu. |
| 7 | Lupa plus | Přiblížením zobrazíte menší část podrobně. |
| 8 | Rozbalte šipky | Zobrazit celý záznam. |
| 9 | Jasný výběr | Znovu vyberte celý záznam. |
| A | Průběh a časová osa | Kliknutím přesunete pozici přehrávání. Tažením přes křivku vyberte část. Přetažením přehrávací hlavy nebo časové osy procházejte zvuk. Zoom kolečka myši; Shift + kolečko posune pohled do stran. |
| B | Spodní přehledový pruh | Kliknutím nebo přetažením posouváte viditelné okno po záznamu. |
| - | Název souboru a počítadlo času | Záhlaví zobrazuje název souboru, aktuální pozici a celkovou dobu trvání. |

Pro přehrávání zvuku použijte horní reproduktor a posuvník hlasitosti. V malém okně jsou další ovládací prvky souboru pod tlačítkem ladění. Návrat k živému ladění: zastavte přehrávání → nabídka mikrofonu → vyberte svůj mikrofon → **Spustit**.

## Kalibrace zvukové karty

Otevřete tlačítko hodin 3 nebo Nastavení → Kalibrace zvukové karty → Otevřít. Opravuje časování zvukové karty, zvlášť pro každý mikrofon. Není třeba hrát žádnou notu.

[![Kalibrační stupně, stav, měření a akční tlačítka](../../assets/screenshots/usage-calibration-cs.png)](../../assets/screenshots/usage-calibration-cs.png)

| Ne. | Oblast nebo kontrola | Co to znamená |
|---|---|---|
| 1 | Zahřátí → Změřit → Hotovo | Současná fáze. Během měření se zobrazí indikátor průběhu. |
| 2 | Stav a výsledek | Říká, zda kalibrace chybí, běží, je úspěšná nebo nespolehlivá. Pokud vás požádá o opakování, postupujte podle zprávy. |
| 3 | Hodiny postavy a graf | Offset hodin: naměřená chyba časování. Stálost: jak moc se liší. Vzorkovací frekvence: zvukové vzorky za sekundu. Uplynulý: čas strávený. Výpadky: chybějící zvukové bloky. Toto jsou hodnoty, nikoli nastavení. |
| 4 | Zpět / Zrušit | Návrat na předchozí obrazovku; během měření toto tlačítko zruší kalibraci. |
| 5 | Kalibrovat / Kalibrovat znovu | Spusťte měření nebo jej opakujte. Počkejte, až skončí, obvykle asi minutu. |

Při prvním spuštění se otevře **Kalibrovat nyní** a spustí tento proces. **Pokračovat bez korekce** zahájí ladění bez této korekce. Po kalibraci se vraťte na Tune a stiskněte Start.

## Klávesnice a malá okna

| Kde? | Klíče | Akce |
|---|---|---|
| Hlavní obrazovky | 1 / 2 | Tune / Nastavení. Tyto klávesy nevybírají počty jazýčků. |
| Tuner | A | Přepnutí automatického/ručního výběru not. |
| Připnutá poznámka | Doleva / doprava nebo čárka / tečka | Předchozí/následující poznámka. |
| Tuner | **H**; **Space** se vstupem pro mikrofon | Přepnout přidržení. |
| Generátor signálu | **Space**; Vlevo / Vpravo; Dolů / Nahoru | Přehrát/zastavit; změnit jeden půltón; změnit jednu oktávu. |
| WAV soubor | **Space**, **Home** / **End**, **L**, **M** | Přehrát/pozastavit, vybraný začátek/konec, smyčka, ztlumení. |
| WAV soubor | + / -, **F**, **S** | Přiblížit/oddálit, přizpůsobit celý soubor, přizpůsobit vybranou část. |

Zkratky se nepřebírají, když píšete do pole nebo používáte otevřené dialogové okno. V malém okně použijte karty Vstup / Poznámky / Spektrum, nabídku zvláštních ovládacích prvků na panelu nástrojů a šipky vedle karet výsledků.

## Pokud se nic neobjeví

Zastavit → zkontrolovat mikrofon → Spustit. Zůstaňte zticha, zatímco se aplikace učí hluk místnosti, a poté držte jednu notu pevně. **Příliš slabý zvuk** znamená, že neslyší dostatek zvuku. **Nespolehlivý signál** znamená, že vstup není spolehlivý. Šedý ovládací prvek je často dostupný po zastavení, změně režimu nebo výběru noty; umístěte na něj kurzor.

Pokud se otevře okno se zprávou o chybě, zpráva a podrobnosti popisují chybu. Jeho dostupná tlačítka jsou:

| Tlačítko | Akce |
|---|---|
| Kopírovat hlášení / Uložit hlášení | Zkopírujte sestavu nebo ji uložte do souboru. |
| Email report / Zobrazit log soubor | Otevřete e-mailovou aplikaci s přehledem nebo otevřete soubor protokolu. |
| Počkejte / Zavřete a nahlaste | Dejte nereagující aplikaci více času nebo ji zavřete a připravte její zprávu. |
| Zavřít / Spustit znovu | Zavřete okno s přehledem nebo zkuste aplikaci spustit znovu. |
