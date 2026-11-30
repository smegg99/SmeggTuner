# SmeggTuner: Användarguide

SmeggTuner 1.4.9

[Användarguide (smeggtuner.com)](https://smeggtuner.com/sv/docs/)

1. [Första användning](#första-användning)
2. [Inställningsskärmen](#inställningsskärmen)
3. [Varje knapp i verktygsfältet](#varje-knapp-i-verktygsfältet)
4. [Inställningar](#inställningar)
5. [Signalgenerator](#signalgenerator)
6. [WAV-inspelningar](#wav-inspelningar)
7. [Kalibrering av ljudkort](#kalibrering-av-ljudkort)
8. [Tangentbord och små fönster](#tangentbord-och-små-fönster)
9. [Om inget dyker upp](#om-inget-dyker-upp)

Håll muspekaren över en knapp och vänta ett ögonblick för att se vad den gör. Inget klick behövs. Klicka på en bild för att förstora den. En färgad knapp är vald; en blek knapp är inte tillgänglig i det aktuella läget.

Den här guiden och dess bilder är tillgängliga offline via **Hjälp** eller Om → Hur man använder SmeggTuner. Om → Sekretesspolicy förklarar hur appen hanterar din data, även utan internetuppkoppling.

Tillåt mikrofonåtkomst på Android när du blir ombedd. Du kan fortfarande analysera en WAV-fil om du vägrar. Ljudinspelning stoppas när du lämnar appen. På en telefon visar tunern en plot åt ​​gången: flikarna ovanför den växlar mellan Input, Notes och Spectrum. Utgångsvolymen finns i **Inställningar** där, och **Hjälp** och **Om SmeggTuner** är egna rum bredvid **Stäm** och **Inställningar**. Inställningar för enbart skrivbord, såsom systemfältet, gäller inte på Android.

## Första användning

1. [Ladda ner och installera](https://smeggtuner.com/sv/#downloads) → öppna **SmeggTuner** från din programmeny.
2. Anslut din mikrofon → öppna mikrofonmenyn → välj den.
3. För ett första försök, välj ett single-reed register på dragspelet. Lämna **Auto**, **En ton** och **Stämtungor** 1 valda.
4. Klicka på den gröna **Starta mikrofonmätning**-triangeln. Om du tillfrågas: **Kalibrera nu** → vänta ungefär en minut → **Tillbaka** → **Starta mikrofonmätning** igen.
5. Var tyst de första sekunderna → spela en ton stadigt → läs numret under **Stämtunga 1**. En negativ läsning betyder att sedeln är platt. En positiv läsning betyder att sedeln är skarp. Noll betyder att tonen stämmer.
6. Klicka på **Stopp**-rutan när du är klar.

Tremolo vass är avsiktligt förskjutna. Alla behöver inte läsa noll.

## Inställningsskärmen

Detta exempel har alla tre dragspelsrören valda, så varje resultatkort är synligt.

[![Alla kort på inställningsskärmen, markerade A till G](../../assets/screenshots/usage-sv.png)](../../assets/screenshots/usage-sv.png)

| Kort | Vad den visar eller gör |
|---|---|
| A - Ingång | Ljudet som når mikrofonen. Dess rubrik visar ingångsnivån under körning. **Signalen är för stark** betyder att ljudet överbelastas ingången; flytta längre bort eller sänk ingångsnivån. |
| B - Toner | Notintervallet. Klicka på en anteckning för att välja den manuellt. Om du håller ner musen spelas även den noten såvida inte utmatningen är avstängd; dra flyttar mellan noterna. **Auto** återgår till automatisk detektering. I ackordsläget spelas en ton genom att klicka men fäster den inte. |
| C - Spektrum | Frekvenserna i ljudet. Toppar hjälper dig att se vassen och deras övertoner. Det här är en display, inte en knapp. |
| D - Notera och A4 | Notens namn, frekvens i Hz och status. **Stabil mätning** visas när tunern har en stadig avläsning. Klicka på **A4**-numret, skriv in referenshöjden och tryck på **Enter**. Området är 430-450 Hz; **Esc** avbryter redigeringen. Lämna det på 440 om du inte behöver en annan referens. |
| E - Avvikelseskala | Visar hur långt ljudet är från den valda tonhöjden: vänster är lägre, höger är högre, mitten är noll. |
| F - Stämtunga 1 / Stämtunga 2 / Stämtunga 3 | Varje kort visar det rörets avvikelse. Ett tomt eller **ej uppmätt**-resultat är inte noll. Oktaver och ackord ändrar vilka ljud dessa kort representerar. |
| F - Slå 1 till 2 | Slaghastigheten mellan första och andra vassen. |
| F - Slå 2 till 3 | Slaghastigheten mellan andra och tredje vassen. |
| G - Nedre fältet | Appnamn, version, meddelanden, **Hjälp** och **Om SmeggTuner**. Ett felmeddelande här förklarar en åtgärd som misslyckades. |

I ett litet fönster blir Input / Notes / Spectrum flikar. Tuning-kontrollknappen öppnar de extra verktygsfältskontrollerna. Vänster/höger knappar bredvid resultatkorten visar de andra resultaten när de inte passar alla.

## Varje knapp i verktygsfältet

[![Förstorat verktygsfält med varje kontroll numrerad 1 till 22](../../assets/screenshots/usage-toolbar-sv.png)](../../assets/screenshots/usage-toolbar-sv.png)

| Nej. | Knapp eller kontroll | Vad ska man göra |
|---|---|---|
| 1 | Starta mikrofonmätning / Stopp | Grön triangel: lyssna på mikrofonen. Square: sluta lyssna. För en WAV-fil, använd dess egen uppspelningsknapp. |
| 2 | Mikrofon/filmeny | Välj **Systemstandard**, en namngiven mikrofon eller **Analysera inspelning…** för att öppna en WAV-fil. **Uppdatera enhetslistan** letar efter en nyansluten mikrofon. Stanna först för att ändra ingången. |
| 3 | Klocka / kalibrering | Öppna ljudkortskalibrering. Den här påminnelsen visas när kalibrering saknas, är opålitlig eller körs. Du kan också öppna kalibrering från Inställningar. |
| 4 | Auto | Låt appen välja den not du spelar. |
| 5 | Vänster pil | Med en not fäst, välj nästa lägre not. |
| 6 | Notera namnet | Klicka för att fästa den aktuella anteckningen. Klicka igen, eller använd **Auto**, för att släppa den. |
| 7 | Högerpil | Med en not fäst, välj nästa högre ton. |
| 8 | En ton | Mät en ton med upp till tre toner som låter tillsammans. |
| 9 | Oktaver | Mät en ton tillsammans med dess övre oktaver. |
| 10 | Ackord | Mät ett tretoners ackord. Anteckningsfästning och reed-valsknappar är inaktiverade här. |
| 11 | Vass 1 | Inkludera det första röret. I Octaves är detta bastonen och stannar kvar. |
| 12 | Vass 2 | Inkludera den andra vassen. I oktaver, inkludera tonen en oktav högre. |
| 13 | Vass 3 | Inkludera det tredje röret. I oktaver, inkludera tonen två oktaver högre. Minst ett rör måste förbli markerat i singelnot. |
| 14 | Högtalare | Stänga av eller slå på ljudet för appens ljud: referenstoner och WAV-uppspelning. Detta stänger inte av mikrofonen. |
| 15 | Volymreglage | Ändra hur högt appen spelar upp ljud. Håll muspekaren för att se procentandelen. Slå på ljudet först om skjutreglaget är inaktiverat. |
| 16 | Vågsymbol | Öppna eller stäng signalgeneratorn som beskrivs nedan. |
| 17 | Snöflinga | Håll varje stabil läsning tills anteckningen slutar. Klicka igen för att stänga av detta. |
| 18 | Öra | Lär dig rummets bakgrundsljud igen. Var tyst i cirka fyra sekunder. Tillgänglig när mikrofonen är igång och inte redan lär sig. |
| 19 | Stäm | Återgå till inställningsskärmen. |
| 20 | Inställningar | Öppna inställningarna som beskrivs nedan. |
| 21 | Hjälp | Visa de inbyggda instruktionerna och kortkommandon. Stäng med **X**. |
| 22 | Om SmeggTuner | Visa version, offlineanvändningsguide, integritetspolicy och licens. Använd e-postlänken för att kontakta teknisk support, eller Ko-fi för att göra en donation. Stäng med **X**. |

## Inställningar

Ändringar sparas automatiskt. Klicka på **Stäm** för att gå tillbaka.

[![De fyra inställningsgrupperna förstorade: mikrofon, detektion, avläsningar och utseende](../../assets/screenshots/usage-settings-sv.png)](../../assets/screenshots/usage-settings-sv.png)

| Grupp | Kontroll | Mening |
|---|---|---|
| A - Mikrofon | Inmatningsenhet + uppdateringspil | Välj mikrofon; uppdatera listan efter att ha anslutit en. Sluta ställa in innan du ändrar den. |
| A | Nätbrum: Ingen / 50 Hz / 60 Hz | Lämna **Inga** såvida du inte hör ett brum från nätet. Välj lämplig frekvens för att filtrera den. Sluta ställa in innan du ändrar detta. |
| A | Ljudkortskalibrering: Öppna | Visa kalibreringsskärmen utan att starta en mätning. |
| A | Kalibrera / Avbryt | Starta kalibrering, eller avbryt en som är igång. Den närliggande texten visar dess status. |
| A | Automatisk ingångsnivå | Låt appen justera mikrofonnivån medan du mäter, om enheten stöder det. |
| B - Identifiering | Snabb / Balanserad / Stabil | **Snabb** följer ändringar snabbt men kan välja fel ton. **Balanserad** är en mellaninställning. **Stabil** ändrar anteckningar långsammare. |
| B | Transponera: minus / plus | Ställ in hur många halvtoner instrumentet låter ovanför dess notnamn, från 0 till 11. Används i Single note-läge. Lämna 0 för ett otransponerat instrument. |
| B | Visa löpande mätvärden vid manuellt tonval | Visa uppdateringar innan den manuellt valda anteckningen har låsts. |
| B | Lås referenstonen | Förhindra ändringar i A4-fältet på inställningsskärmen. |
| C - Mätvärden | Toleranser: Vass / Beat | Skriv hur mycket avvikelse du accepterar. Mindre antal betyder hårdare bedömning. Dessa inställningar ändrar inte ljudet. |
| C | Avvikelseenhet: Enheter / Cent | Välj hur reedavvikelse ska visas. En enhet är 0,06 % av sedelns frekvens; en cent är en hundradel av en halvton. |
| C | Enhet för svävning | Välj **Hz** för att läsa slagfrekvensen i hertz. Den andra knappen visar den enhet som valts för reedavvikelse. |
| C | Tonnamn | Välj internationella B-, tyska **H**-, Do Re Mi- eller polska C Cis D... H-namn. |
| D - Utseende | Tema: System / Ljus / Mörk | Följ skrivbordstemat eller välj en ljus eller mörk skärm. |
| D | Accent: Desktop / Custom | Följ skrivbordsfärgen eller välj din egen. Under **Anpassad** klickar du på färgrutan för att öppna väljaren. Välj en färg → **Acceptera**. **Avbryt** eller **X** ignorerar valet. |
| D | Färgväljare | Klicka på en förinställd ruta, skriv en färgkod i #rrggbb eller dra **Nyans** (färg), **Mättnad** (färgstyrka) och **Ljusstyrka** (ljusstyrka). Förhandsgranskningsrutan visar ditt val. **Acceptera** tillämpar det; Avbryt / X kasserar det. |
| D | Språk | Välj visningsspråk från listan. |
| D | Minimera till meddelandefältet vid stängning | Om du stänger fönstret körs appen bredvid skrivbordsklockan. Klicka på dess fackikon för att dölja/visa den; fackmenyn har **Visa** och **Avsluta**. |

## Signalgenerator

Klicka på knappen 16 i verktygsfältet för att öppna den. Den spelar ett referensljud för jämförelse med gehör. Klicka på 16 igen för att återgå till avläsningarna.

[![Signalgenerator med sina sex grupper av kontroller markerade](../../assets/screenshots/usage-signal-sv.png)](../../assets/screenshots/usage-signal-sv.png)

| Nej. | Kontroll | Vad den gör |
|---|---|---|
| 1 | Vänster / höger pilar och not | Välj en lägre eller högre ton. Noten och frekvenserna under den visar vad som kommer att spelas. Rubriken visar A4-referensen. |
| 2 | Minus / nummer / plus | Ställ in varje tons offset i cent. Minus sänker den med en cent; plus höjer den. Du kan också skriva in numret och trycka på Enter. Område: -100 till +100. **Esc** avbryter skrivning. |
| 3 | X bredvid en ton | Ta bort den tonen. Den sista tonen kan inte tas bort. |
| 4 | Lägg till en ton | Lägg till ytterligare ett ljud, upp till fyra tillsammans. Var och en får sin egen offset. |
| 5 | Sinus / Tungklang | **Sinus** spelar en ren ton. **Tungklang** lägger till övertoner för att imitera ett rör. |
| 6 | Spela upp / Stopp | Starta eller stoppa referensljudet. Utan någon ton vald väntar Spela på den första noten. Medan tonen hörs pausas mikrofonmätningen. |

Den övre högtalaren och volymreglaget styr även detta ljud. **Ingång**-kortet förblir ovanför generatorn.

## WAV-inspelningar

Mikrofonmeny 2 → **Analysera inspelning…** → välj en WAV-fil → **Öppna**. **Avbryt** lämnar den aktuella ingången oförändrad. Filkortet ersätter **Ingång**.

[![WAV-uppspelningsknappar och vågformen med numrerade kontroller](../../assets/screenshots/usage-file-sv.png)](../../assets/screenshots/usage-file-sv.png)

| Nej. | Kontroll | Vad den gör |
|---|---|---|
| 1 | Spela upp / Paus | Spela och mäta inspelningen; pausa vid den aktuella positionen. |
| 2 | Stopp | Stoppa och återgå till början av den valda delen. |
| 3 | Hoppa för att börja | Hoppa till början av den valda delen. |
| 4 | Hoppa till slutet | Hoppa till slutet. |
| 5 | Slinga | Upprepa den valda delen, eller hela filen om inget är valt. |
| 6 | Förstoringsglas minus | Zooma ut för att se mer av inspelningen. |
| 7 | Förstoringsglas plus | Zooma in för att se en mindre del i detalj. |
| 8 | Expandera pilar | Visa hela inspelningen. |
| 9 | Rensa val | Välj hela inspelningen igen. |
| A | Vågform och tidslinje | Klicka för att flytta spelpositionen. Dra över vågformen för att välja en del. Dra spelhuvudet eller tidslinjen för att flytta genom ljudet. Zoomar på mushjulet; Skift + hjul flyttar vyn åt sidan. |
| B | Nedre översiktsremsa | Klicka eller dra för att flytta det synliga fönstret genom inspelningen. |
| - | Filnamn och tidsräknare | Rubriken visar filnamn, aktuell position och total varaktighet. |

Använd den övre högtalaren och volymreglaget för att spela upp ljud. I ett litet fönster finns filens extra kontroller under dess tuning-kontrollknapp. För att återgå till liveinställning: stoppa uppspelning → mikrofonmeny → välj din mikrofon → **Starta mikrofonmätning**.

## Kalibrering av ljudkort

Öppna klockknappen 3, eller Inställningar → Ljudkortskalibrering → Öppna. Den korrigerar ljudkortets timing, separat för varje mikrofon. Ingen ton behöver spelas.

[![Kalibreringssteg, status, mätningar och åtgärdsknappar](../../assets/screenshots/usage-calibration-sv.png)](../../assets/screenshots/usage-calibration-sv.png)

| Nej. | Område eller kontroll | Vad det betyder |
|---|---|---|
| 1 | Värm upp → Mät → Klar | Det aktuella stadiet. En förloppsindikator visas under mätning. |
| 2 | Status och resultat | Anger om kalibrering saknas, körs, lyckas eller inte är tillförlitlig. Följ meddelandet om det ber dig att försöka igen. |
| 3 | Klockfigurer och graf | Klockförskjutning: uppmätt tidsfel. Stabilitet: hur mycket det varierar. Samplingshastighet: ljudsamplingar per sekund. Förfluten: tid. Avhopp: ljudblock saknas. Detta är avläsningar, inte inställningar. |
| 4 | Tillbaka / Avbryt | Gå tillbaka till föregående skärm; under mätning avbryter denna knapp kalibreringen. |
| 5 | Kalibrera / Kalibrera igen | Starta en mätning eller upprepa den. Vänta tills det är klart, vanligtvis ungefär en minut. |

Vid första start öppnas **Kalibrera nu** och startar denna process. **Fortsätt utan korrigering** börjar ställa in utan den korrigeringen. Efter kalibreringen, återgå till Tune och tryck på Start.

## Tangentbord och små fönster

| Var | Nycklar | Åtgärd |
|---|---|---|
| Huvudskärmar | 1 / 2 | Tune / Inställningar. Dessa nycklar väljer inte reed counts. |
| Tuner | A | Växla automatiskt/manuellt val av not. |
| Fäst anteckning | Vänster / Höger, eller komma / punkt | Föregående/nästa notering. |
| Tuner | **H**; **Space** med mikrofoningång | Växla håll. |
| Signalgenerator | **Space**; Vänster / Höger; Ner / Upp | Spela/stoppa; ändra en halvton; ändra en oktav. |
| WAV-fil | **Space**, **Home** / **End**, **L**, **M** | Spela/pausa, vald start/slut, loop, tyst. |
| WAV-fil | + / -, **F**, **S** | Zooma in/ut, passa hela filen, passa vald del. |

Genvägar tar inte över medan du skriver i ett fält eller använder en öppen dialogruta. I ett litet fönster använder du flikarna Inmatning/Anteckningar/Spektrum, verktygsfältets extrakontrollmeny och pilarna bredvid resultatkort.

## Om inget dyker upp

Stopp → kontrollera mikrofonen → Starta. Var tyst medan appen lär sig rumsljudet och håll sedan en anteckning stadigt. **För svagt** betyder att den inte kan höra tillräckligt med ljud. **Signalen är otillförlitlig** betyder att ingången inte är pålitlig. En grå kontroll blir ofta tillgänglig efter att ha stoppat, ändrat läge eller valt en anteckning; håll muspekaren över den av anledningen.

Om ett felrapportfönster öppnas beskriver meddelandet och detaljerna felet. Dess tillgängliga knappar är:

| Knapp | Åtgärd |
|---|---|
| Kopiera rapport / Spara rapport | Kopiera rapporten eller spara den i en fil. |
| E-postrapport / Visa loggfil | Öppna din e-postapplikation med rapporten eller öppna loggfilen. |
| Vänta / Stäng och rapportera | Ge en app som inte svarar mer tid eller stäng den och förbered rapporten. |
| Stäng / Starta om | Stäng rapportfönstret eller försök starta appen igen. |
