# SmeggTuner: Felhasználói útmutató

SmeggTuner 1.4.9

[Felhasználói útmutató (smeggtuner.com)](https://smeggtuner.com/hu/docs/)

1. [Első használat](#első-használat)
2. [A hangoló képernyő](#a-hangoló-képernyő)
3. [Minden eszköztár gomb](#minden-eszköztár-gomb)
4. [Beállítások](#beállítások)
5. [Jelgenerátor](#jelgenerátor)
6. [WAV felvételek](#wav-felvételek)
7. [Hangkártya kalibrálása](#hangkártya-kalibrálása)
8. [Billentyűzet és kis ablakok](#billentyűzet-és-kis-ablakok)
9. [Ha nem jelenik meg semmi](#ha-nem-jelenik-meg-semmi)

Vigye az egérmutatót egy gomb fölé, és várjon egy pillanatot, hogy lássa, mit csinál. Nincs szükség kattintásra. Kattintson egy képre a nagyításhoz. Egy színes gomb van kiválasztva; egy halvány gomb nem érhető el az aktuális módban.

Ez az útmutató és képei elérhetők offline módban az **Súgó** vagy Névjegy → A SmeggTuner használata segítségével. Névjegy → Adatvédelmi szabályzat elmagyarázza, hogy az alkalmazás hogyan kezeli az Ön adatait internetkapcsolat nélkül is.

Androidon engedélyezze a mikrofonhoz való hozzáférést, amikor azt kérik. Ha visszautasítja, továbbra is elemezhet egy WAV-fájlt. A hangrögzítés leáll, amikor elhagyja az alkalmazást. Telefonon a tuner egyszerre egy diagramot mutat: a felette lévő fülek váltanak az Input, Notes és Spectrum között. A kimeneti kötet az **Beállítások**-ben van, az **Súgó** és az **Névjegy** pedig külön helyiségek az **Hangolás** és az **Beállítások** mellett. A csak az asztali számítógépre vonatkozó beállítások, például a rendszertálca, nem vonatkoznak Androidra.

## Első használat

1. [Töltse le és telepítse](https://smeggtuner.com/hu/#downloads) → nyissa meg az **SmeggTuner**-et az alkalmazások menüjéből.
2. Csatlakoztassa a mikrofont → nyissa meg a mikrofon menüt → válassza ki.
3. Első próbálkozáshoz válasszon egy nádból álló regisztert a harmonikán. Hagyja kijelölve az **Automatikus**, **Egy hang** és **Sípok** 1 felületeket.
4. Kattintson a zöld **Indítás** háromszögre. Ha megkérdezik: **Kalibrálás most** → várjon körülbelül egy percet → **Vissza** → **Indítás** újra.
5. Maradjon csendben az első néhány másodpercben → játsszon le egy hangot folyamatosan → olvassa el a számot az **1. síp** alatt. A negatív érték azt jelenti, hogy a hangjegy lapos. A pozitív leolvasás azt jelenti, hogy a hang éles. A nulla azt jelenti, hogy a hang összhangban van.
6. Ha végzett, kattintson az **Leállítás** négyzetre.

A tremolo nádat szándékosan ellensúlyozzák. Nem kell mindegyiknek nullát olvasnia.

## A hangoló képernyő

Ebben a példában mindhárom harmonika nád ki van jelölve, így minden eredménykártya látható.

[![A hangoló képernyőn lévő összes kártya A-tól G-ig jelölve](../../assets/screenshots/usage-hu.png)](../../assets/screenshots/usage-hu.png)

| kártya | Mit mutat vagy csinál |
|---|---|
| A - Bemenet | A hang eléri a mikrofont. A fejléc a beviteli szintet mutatja futás közben. Az **Túl erős jel** azt jelenti, hogy a hang túlterheli a bemenetet; menjen távolabb, vagy csökkentse a bemeneti szintet. |
| B - Hangok | A hangok tartománya. Kattintson egy jegyzetre a manuális kiválasztásához. Ha lenyomva tartja az egeret, akkor ez a hang is lejátszható, hacsak a kimenet nincs elnémítva; mozgások húzása a hangok között. Az **Automatikus** visszatér az automatikus észleléshez. Akkordok módban a kattintás lejátssza a hangot, de nem rögzíti. |
| C - Spektrum | A hang frekvenciái. A csúcsok segítenek látni a nádat és annak felhangját. Ez egy kijelző, nem egy gomb. |
| D - Megjegyzés és A4 | A hangjegy neve, frekvenciája Hz-ben és állapota. Az **Stabil** akkor jelenik meg, ha a tuner állandó értéket mutat. Kattintson az **A4** számra, írja be a referencia hangközt, és nyomja meg az **Enter** gombot. A tartomány 430-450 Hz; Az **Esc** megszakítja a szerkesztést. Hagyja a 440-et, hacsak nincs szüksége más hivatkozásra. |
| E - Eltérés skála | Megmutatja, milyen messze van a hang a kiválasztott hangmagasságtól: bal alsó, jobb magasabb, közép nulla. |
| F - 1. síp / 2. síp / 3. síp | Minden kártya mutatja az adott nád eltérését. Az üres vagy **nem hallható**-as eredmény nem nulla. Az oktávok és akkordok megváltoztatják, hogy ezek a kártyák melyik hangot képviselik. |
| F – Ütés 1-től 2-ig | Az ütési sebesség az első és a második nád között. |
| F – ütés 2-től 3-ig | Az ütési sebesség a második és a harmadik nád között. |
| G - Alsó sáv | Alkalmazás neve, verziója, üzenetek, **Súgó** és **Névjegy**. Itt egy hibaüzenet magyarázza a sikertelen műveletet. |

Egy kis ablakban az Input / Notes / Spectrum fülekké válnak. A hangolásvezérlő gomb megnyitja az eszköztár extra vezérlőit. Az eredménykártyák melletti bal/jobb gombok a többi eredményt mutatják, ha nem fér el mindegyik.

## Minden eszköztár gomb

[![Kinagyított eszköztár minden vezérlővel 1-től 22-ig](../../assets/screenshots/usage-toolbar-hu.png)](../../assets/screenshots/usage-toolbar-hu.png)

| Nem. | Gomb vagy vezérlő | Mit tegyek |
|---|---|---|
| 1 | Indítás / Leállítás | Zöld háromszög: hallgasd a mikrofont. Négyzet: ne hallgasson. WAV-fájl esetén használja a saját Lejátszás gombját. |
| 2 | Mikrofon / fájl menü | A WAV-fájl megnyitásához válassza az **A rendszer alapértelmezett eszköze**-et, egy elnevezett mikrofont vagy az **Felvétel elemzése…**-at. Az **Eszközlista frissítése** újonnan csatlakoztatott mikrofont keres. Először álljon meg a bemenet megváltoztatásához. |
| 3 | Óra / kalibrálás | Nyissa meg a hangkártya kalibrálását. Ez az emlékeztető akkor jelenik meg, ha a kalibráció hiányzik, nem megbízható vagy fut. A kalibrálást a Beállítások menüből is megnyithatja. |
| 4 | Automatikus | Hagyja, hogy az alkalmazás válassza ki a lejátszott hangot. |
| 5 | Balra nyíl | Ha rögzített hangjegyet, válassza ki a következő alsó hangot. |
| 6 | Megjegyzés név | Kattintson az aktuális jegyzet rögzítéséhez. Kattintson újra, vagy használja az **Automatikus**-öt a feloldáshoz. |
| 7 | Jobbra nyíl | Ha rögzített hangjegyet, válassza ki a következő magasabb hangot. |
| 8 | Egy hang | Mérjen meg egy hangot úgy, hogy akár három nádszál együtt szólaljon meg. |
| 9 | Oktávok | Mérjünk meg egy hangot a felső oktávjával együtt. |
| 10 | Akkordok | Mérj meg egy három hangból álló akkordot. A jegyzetrögzítés és a reed-választó gombok itt le vannak tiltva. |
| 11 | Nád 1 | Tartalmazza az első nádat. Az oktávokban ez az alaphang, és rajta is marad. |
| 12 | Nád 2 | Szerelje be a második nádat. Az oktávok közé az egy oktávval magasabb hangot kell beletenni. |
| 13 | Nád 3 | Szerelje be a harmadik nádat. Az oktávok közé a két oktávval magasabb hangot kell beletenni. Legalább egy nádnak kijelölve kell maradnia az Egyetlen hangban. |
| 14 | Hangszóró | Az alkalmazás hangjának némítása vagy némításának feloldása: referenciahangok és WAV-lejátszás. Ez nem némítja el a mikrofont. |
| 15 | Hangerő csúszka | Módosíthatja, hogy az alkalmazás milyen hangerővel játssza le a hangot. Mutasson rá az egérrel a százalékos érték megtekintéséhez. Először kapcsolja be a némítást, ha a csúszka le van tiltva. |
| 16 | Hullám szimbólum | Nyissa ki vagy zárja be az alább leírt jelgenerátort. |
| 17 | Hópehely | Tartsa lenyomva az összes stabil leolvasást, amíg a jegyzet véget nem ér. Kattintson újra a kikapcsolásához. |
| 18 | Fül | Tanulja meg újra a szoba háttérzaját. Maradjon csendben körülbelül négy másodpercig. Akkor érhető el, amikor a mikrofon működik, és még nem tanul. |
| 19 | Hangolás | Térjen vissza a hangolási képernyőre. |
| 20 | Beállítások | Nyissa meg az alább leírt beállításokat. |
| 21 | Súgó | A beépített utasítások és billentyűparancsok megjelenítése. Zárja be az **X**-vel. |
| 22 | Névjegy | Mutassa meg a verziót, az offline használati útmutatót, az adatvédelmi szabályzatot és a licencet. Használja az e-mail linket a technikai támogatás eléréséhez, vagy a Ko-fi-t az adományozáshoz. Zárja be az **X**-vel. |

## Beállítások

A változtatások automatikusan mentésre kerülnek. Kattintson az **Hangolás** elemre a visszatéréshez.

[![A négy beállítási csoport kibővült: mikrofon, érzékelés, leolvasás és megjelenés](../../assets/screenshots/usage-settings-hu.png)](../../assets/screenshots/usage-settings-hu.png)

| Csoport | Irányítás | Jelentése |
|---|---|---|
| A - Mikrofon | Beviteli eszköz + frissítési nyíl | Válassza ki a mikrofont; az egyik csatlakoztatása után frissítse a listát. A módosítás előtt állítsa le a hangolást. |
| A | Hálózati zümmögés: Nincs / 50 Hz / 60 Hz | Hagyja el az **Nincs**-at, hacsak nem hallja a hálózati zümmögést. Válassza ki a megfelelő frekvenciát a szűréshez. A módosítás előtt állítsa le a hangolást. |
| A | Hangkártya kalibrálása: Nyissa meg | Jelenítse meg a kalibrációs képernyőt a mérés megkezdése nélkül. |
| A | Kalibrálás / Mégse | Indítsa el a kalibrálást, vagy törölje a futót. A közeli szöveg mutatja az állapotát. |
| A | Automatikus bemeneti hangerő | Hagyja, hogy az alkalmazás beállítsa a mikrofon szintjét mérés közben, ha az eszköz támogatja. |
| B - Hangfelismerés | Gyors / Kiegyensúlyozott / Stabil | Az **Gyors** gyorsan követi a változásokat, de előfordulhat, hogy rossz megjegyzést választ. Az **Kiegyensúlyozott** egy középső beállítás. Az **Stabil** lassabban változtatja a hangjegyeket. |
| B | Transzponálás: mínusz / plusz | Állítsa be, hogy a hangszer hány félhangot szólaljon meg a hangok neve felett, 0-tól 11-ig. Egyhangú üzemmódban használatos. Hagyjon 0-t egy nem transzponált hangszernél. |
| B | Kézzel kiválasztott hang folyamatos kijelzése | Frissítések megjelenítése a manuálisan kiválasztott jegyzet zárolása előtt. |
| B | Az A4 frekvenciájának zárolása | Megakadályozza az A4-es mező módosítását a hangolási képernyőn. |
| C - Mérési értékek | Tűrések: Reed / Beat | Írja be, mekkora eltérést fogad el. A kisebb számok szigorúbb megítélést jelentenek. Ezek a beállítások nem változtatják meg a hangot. |
| C | Eltérés mértékegysége: Egység / Cent | Válassza ki, hogyan jelenjen meg a reed eltérés. Egy egység a hang frekvenciájának 0,06%-a; egy cent a félhang századrésze. |
| C | Lebegési frekvencia egysége | Válassza az **Hz**-et az ütemfrekvencia hertzben történő olvasásához. A másik gomb a reed eltéréshez kiválasztott mértékegységet mutatja. |
| C | Hangnevek | Válasszon nemzetközi B, német **H**, Do Re Mi vagy lengyel C Cis D... H neveket. |
| D - Megjelenés | Téma: Rendszer / Világos / Sötét | Kövesse az asztali témát, vagy válasszon világos vagy sötét képernyőt. |
| D | Ékezet: asztali / egyéni | Kövesse az asztal színét, vagy válassza ki a sajátját. Az **Egyéni** alatt kattintson a színnégyzetre a kiválasztó megnyitásához. Válasszon egy színt → **Elfogadás**. Az **Mégse** vagy **X** elveti a választást. |
| D | Színválasztó | Kattintson egy előre beállított négyzetre, írjon be egy színkódot a #rrggbb mezőbe, vagy húzza az **Színárnyalat** (szín), **Telítettség** (színerősség) és **Fényerő** (fényerő) elemet. Az előnézeti négyzet mutatja a választást. **Elfogadás** alkalmazza; Mégse / X elveti. |
| D | Nyelv | Válassza ki a megjelenítési nyelvet a listából. |
| D | Bezáráskor a tálca értesítési területére | Az ablak bezárásával az alkalmazás az asztali óra mellett fut. Kattintson a tálca ikonjára az elrejtéshez/megjelenítéshez; a tálca menüben van **Megjelenítés** és **Kilépés**. |

## Jelgenerátor

Kattintson az eszköztár 16. gombjára a megnyitásához. Referenciahangot játszik le a fül általi összehasonlításhoz. Kattintson ismét a 16-ra, hogy visszatérjen az értékekhez.

[![Jelgenerátor hat vezérlőcsoporttal](../../assets/screenshots/usage-signal-hu.png)](../../assets/screenshots/usage-signal-hu.png)

| Nem. | Irányítás | Mit csinál |
|---|---|---|
| 1 | Bal/jobb nyilak és megjegyzés | Válasszon alacsonyabb vagy magasabb hangot. A hangjegy és az alatta lévő frekvenciák azt mutatják, hogy mi fog játszani. A fejléc az A4-es hivatkozást mutatja. |
| 2 | Mínusz / szám / plusz | Állítsa be az egyes hangszínek eltolását centben. A mínusz egy centtel csökkenti; plusz emeli. Beírhatja a számot is, és megnyomhatja az Enter billentyűt. Tartomány: -100 és +100 között. Az **Esc** megszakítja a gépelést. |
| 3 | X egy hang mellett | Távolítsa el ezt a hangot. Az utolsó hang nem távolítható el. |
| 4 | Szólam hozzáadása | Adjon hozzá még egy hangot, akár négyet együtt. Mindegyiknek megvan a maga ellentételezése. |
| 5 | Szinusz / Síphang | Az **Szinusz** tiszta hangot játszik. Az **Síphang** felhangokat ad a nád utánzásához. |
| 6 | Lejátszás / Leállítás | Indítsa el vagy állítsa le a referenciahangot. Ha nincs hangjegy kiválasztva, a Play az első észlelt hangra vár. Amíg a hang megszólal, a mikrofonmérés szünetel. |

A felső hangszóró és a hangerő csúszka is szabályozza ezt a hangot. Az **Bemenet** kártya a generátor felett marad.

## WAV felvételek

Mikrofon menü 2 → **Felvétel elemzése…** → válasszon egy WAV-fájlt → **Megnyitás**. Az **Mégse** változatlanul hagyja az aktuális bemenetet. A fájlkártya helyettesíti az **Bemenet**-et.

[![WAV lejátszás gombok és a hullámforma számozott vezérlőkkel](../../assets/screenshots/usage-file-hu.png)](../../assets/screenshots/usage-file-hu.png)

| Nem. | Irányítás | Mit csinál |
|---|---|---|
| 1 | Lejátszás / Szünet | A felvétel lejátszása és mérése; szünet az aktuális pozíciónál. |
| 2 | Leállítás | Állj le, és térj vissza a kiválasztott rész elejére. |
| 3 | Ugrás a kezdéshez | Ugrás a kiválasztott rész elejére. |
| 4 | Ugrás a végére | Ugorj a végére. |
| 5 | Hurok | Ismételje meg a kiválasztott részt, vagy az egész fájlt, ha nincs kiválasztva. |
| 6 | Nagyító mínusz | Kicsinyítéssel több felvételt szeretne látni. |
| 7 | Nagyító plusz | Nagyítson egy kisebb részt részletesen. |
| 8 | Nyilak kibontása | Mutasd a teljes felvételt. |
| 9 | Kiválasztás törlése | Válassza ki újra a teljes felvételt. |
| A | Hullámforma és idővonal | Kattintson a lejátszási pozíció mozgatásához. Húzza végig a hullámformát egy alkatrész kiválasztásához. Húzza a lejátszófejet vagy az idővonalat a hangon való mozgáshoz. Egérgörgő zoom; A Shift + kerék oldalra mozgatja a nézetet. |
| B | Alsó áttekintő csík | Kattintson vagy húzza a látható ablakot a felvételen keresztül. |
| - | Fájlnév és időszámláló | A fejléc a fájlnevet, az aktuális pozíciót és a teljes időtartamot mutatja. |

Használja a felső hangszórót és a hangerő-csúszkát a hang lejátszásához. Egy kis ablakban a fájl extra vezérlői a hangolás-vezérlő gomb alatt találhatók. Az élő hangoláshoz való visszatéréshez: állítsa le a lejátszást → mikrofon menü → válassza ki a mikrofont → **Indítás**.

## Hangkártya kalibrálása

Nyissa meg az óra gombot 3 vagy a Beállítások → Hangkártya kalibrálása → Megnyitás lehetőséget. Korrigálja a hangkártya időzítését, minden mikrofonhoz külön. Nem kell hangot lejátszani.

[![Kalibrálási szakaszok, állapot, mérések és műveleti gombok](../../assets/screenshots/usage-calibration-hu.png)](../../assets/screenshots/usage-calibration-hu.png)

| Nem. | Terület vagy ellenőrzés | Mit jelent |
|---|---|---|
| 1 | Bemelegítés → Mérés → Kész | A jelenlegi szakasz. A mérés közben egy folyamatjelző jelenik meg. |
| 2 | Állapot és eredmény | Megmondja, hogy a kalibrálás hiányzik, fut, sikeres vagy megbízhatatlan. Kövesse az üzenetet, ha az újrapróbálkozást kér. |
| 3 | Órafigurák és grafikon | Óraeltolás: mért időzítési hiba. Állandóság: mennyire változik. Mintavételi sebesség: hangminták másodpercenként. Eltelt: eltöltött idő. Lemorzsolódás: hiányzó hangblokkok. Ezek leolvasások, nem beállítások. |
| 4 | Vissza / Mégse | Visszatérés az előző képernyőre; mérés közben ez a gomb megszakítja a kalibrálást. |
| 5 | Kalibrálás / Újrakalibrálás | Indítsa el a mérést, vagy ismételje meg. Várja meg, amíg befejeződik, általában körülbelül egy percet. |

Az első indításkor az **Kalibrálás most** megnyílik, és elindítja ezt a folyamatot. Az **Folytatás korrekció nélkül** e korrekció nélkül elkezdi a hangolást. A kalibrálás után térjen vissza a Tune (Tune) menühöz, és nyomja meg a Start gombot.

## Billentyűzet és kis ablakok

| Hol | Kulcsok | Akció |
|---|---|---|
| Fő képernyők | 1 / 2 | Hangolás / Beállítások. Ezek a gombok nem jelölik ki a nádszámot. |
| Tuner | A | Automatikus/kézi hangjegyválasztás váltása. |
| Rögzített jegyzet | Bal / Jobb, vagy vessző / pont | Előző/következő megjegyzés. |
| Tuner | **H**; **Space** mikrofon bemenettel | Tartás váltása. |
| Jelgenerátor | **Space**; Bal / Jobb; Le / Fel | Lejátszás/leállítás; változtasson egy félhangot; változtasson egy oktávot. |
| WAV fájl | **Space**, **Home** / **End**, **L**, **M** | Lejátszás/szünet, kiválasztott kezdés/vége, ciklus, némítás. |
| WAV fájl | + / -, **F**, **S** | Nagyítás/kicsinyítés, teljes fájl illesztése, kiválasztott rész illesztése. |

A parancsikonok nem veszik át a hatalmat, miközben egy mezőbe gépel vagy megnyitott párbeszédpanelt használ. Egy kis ablakban használja az Input / Notes / Spectrum fület, az eszköztár extra vezérlőelemeit és az eredménykártyák melletti nyilakat.

## Ha nem jelenik meg semmi

Leállítás → ellenőrizze a mikrofont → Indítás. Maradjon csendben, amíg az alkalmazás megtanulja a szoba zaját, majd tartsa lenyomva az egyik hangot. Az **Túl halk** azt jelenti, hogy nem hall elég hangot. Az **Megbízhatatlan jel** azt jelenti, hogy a bemenet nem megbízható. A szürke vezérlő gyakran elérhető leállás, módváltás vagy hangjegy kiválasztása után; az ok miatt vigye az egérmutatót fölé.

Ha megnyílik egy hibajelentés ablak, az üzenet és a részletek leírják a hibát. Elérhető gombjai a következők:

| Gomb | Akció |
|---|---|
| Jelentés másolása / Jelentés mentése | Másolja ki a jelentést vagy mentse el egy fájlba. |
| Jelentés e-mailben / Naplófájl megjelenítése | Nyissa meg az e-mail alkalmazást a jelentéssel, vagy nyissa meg a naplófájlt. |
| Várjon / Zárja be és jelentse | Adjon több időt egy nem reagáló alkalmazásnak, vagy zárja be, és készítse el a jelentését. |
| Bezárás / Újraindítás | Zárja be a jelentési ablakot, vagy indítsa újra az alkalmazást. |
