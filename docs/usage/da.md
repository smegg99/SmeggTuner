# SmeggTuner: Brugervejledning

SmeggTuner 1.4.9

[Brugervejledning (smeggtuner.com)](https://smeggtuner.com/da/docs/)

1. [Første brug](#første-brug)
2. [Tuningskærmen](#tuningskærmen)
3. [Hver værktøjslinjeknap](#hver-værktøjslinjeknap)
4. [Indstillinger](#indstillinger)
5. [Signalgenerator](#signalgenerator)
6. [WAV optagelser](#wav-optagelser)
7. [Kalibrering af lydkort](#kalibrering-af-lydkort)
8. [Tastatur og små vinduer](#tastatur-og-små-vinduer)
9. [Hvis der ikke vises noget](#hvis-der-ikke-vises-noget)

Hold musen over en knap og vent et øjeblik for at se, hvad den gør. Intet klik nødvendigt. Klik på et billede for at forstørre det. En farvet knap er valgt; en bleg knap er ikke tilgængelig i den aktuelle tilstand.

Denne vejledning og dens billeder er tilgængelige offline via **Hjælp** eller Om → Sådan bruger du SmeggTuner. Om → Privatlivspolitik forklarer, hvordan appen håndterer dine data, også uden internetforbindelse.

Tillad mikrofonadgang på Android, når du bliver bedt om det. Du kan stadig analysere en WAV-fil, hvis du nægter. Lydoptagelse stopper, når du forlader appen. På en telefon viser tuneren ét plot ad gangen: fanerne over den skifter mellem Input, Notes og Spectrum. Outputvolumenet er i **Indstillinger** der, og **Hjælp** og **Om SmeggTuner** er deres egne rum ved siden af ​​**Stem** og **Indstillinger**. Indstillinger, der kun er til skrivebordet, såsom systembakken, gælder ikke på Android.

## Første brug

1. [Download og installer](https://smeggtuner.com/da/#downloads) → åbn **SmeggTuner** fra din applikationsmenu.
2. Tilslut din mikrofon → åbn mikrofonmenuen → vælg den.
3. For et første forsøg skal du vælge et single-reed register på harmonikaen. Lad **Auto**, **Enkelttone** og **Tunger** 1 være valgt.
4. Klik på den grønne **Start måling med mikrofon**-trekant. Hvis du bliver spurgt: **Kalibrer nu** → vent cirka et minut → **Tilbage** → **Start måling med mikrofon** igen.
5. Forbliv stille i de første par sekunder → spil en node støt → læs nummeret under **Tunge 1**. En negativ læsning betyder, at sedlen er flad. En positiv læsning betyder, at sedlen er skarp. Nul betyder, at tonen stemmer.
6. Klik på **Stop**-firkanten, når du er færdig.

Tremolo siv er bevidst forskudt. De behøver ikke alle at læse nul.

## Tuningskærmen

Dette eksempel har alle tre harmonikarør valgt, så hvert resultatkort er synligt.

[![Alle kort på indstillingsskærmen, markeret A til G](../../assets/screenshots/usage-da.png)](../../assets/screenshots/usage-da.png)

| Kort | Hvad det viser eller gør |
|---|---|
| A - Indgang | Lyden når mikrofonen. Dens overskrift viser inputniveauet, mens du kører. **Signalet er for kraftigt** betyder, at lyden overbelaster inputtet; flytte længere væk eller sænke inputniveauet. |
| B - Toner | Noderækken. Klik på en note for at vælge den manuelt. Hvis du holder musen nede, afspilles den tone også, medmindre output er slået fra; træk flytter mellem noter. **Auto** vender tilbage til automatisk registrering. I akkordtilstand afspilles en tone ved at klikke, men den fastgøres ikke. |
| C - Spektrum | Frekvenserne i lyden. Toppe hjælper dig med at se sivene og deres overtoner. Dette er et display, ikke en knap. |
| D - Note og A4 | Nodenavnet, frekvensen i Hz og status. **Stabil måling** vises, når tuneren har en stabil læsning. Klik på **A4**-nummeret, indtast referencepitch, og tryk på **Enter**. Rækkevidden er 430-450 Hz; **Esc** annullerer redigeringen. Lad det stå på 440, medmindre du har brug for en anden reference. |
| E - Afvigelsesskala | Viser, hvor langt lyden er fra den valgte tonehøjde: venstre er lavere, højre er højere, center er nul. |
| F - Tunge 1 / Tunge 2 / Tunge 3 | Hvert kort viser det rørs afvigelse. Et tomt eller **ikke registreret**-resultat er ikke nul. Oktaver og akkorder ændrer, hvilke lyde disse kort repræsenterer. |
| F - Slå 1 til 2 | Slaghastigheden mellem første og andet siv. |
| F - Slå 2 til 3 | Slaghastigheden mellem andet og tredje siv. |
| G - Nederste bjælke | App navn, version, beskeder, **Hjælp** og **Om SmeggTuner**. En fejlmeddelelse her forklarer en handling, der mislykkedes. |

I et lille vindue bliver Input / Notes / Spectrum til faner. Tuning-kontrolknappen åbner de ekstra kontrolelementer på værktøjslinjen. Venstre/højre knapper ved siden af ​​resultatkortene viser de øvrige resultater, når de ikke alle passer.

## Hver værktøjslinjeknap

[![Forstørret værktøjslinje med hver kontrol nummereret 1 til 22](../../assets/screenshots/usage-toolbar-da.png)](../../assets/screenshots/usage-toolbar-da.png)

| Nej. | Knap eller kontrol | Hvad skal man gøre |
|---|---|---|
| 1 | Start måling med mikrofon / Stop | Grøn trekant: lyt til mikrofonen. Firkant: stop med at lytte. For en WAV-fil skal du bruge dens egen Afspil-knap. |
| 2 | Mikrofon / filmenu | Vælg **Systemstandard**, en navngivet mikrofon eller **Analysér optagelse…** for at åbne en WAV-fil. **Opdater enhedslisten** leder efter en nyligt tilsluttet mikrofon. Stop først for at ændre input. |
| 3 | Ur / kalibrering | Åbn lydkortkalibrering. Denne påmindelse vises, når kalibrering mangler, er upålidelig eller kører. Du kan også åbne kalibrering fra Indstillinger. |
| 4 | Auto | Lad appen vælge den note, du spiller. |
| 5 | Venstre pil | Med en note fastgjort, vælg den næste nederste tone. |
| 6 | Bemærk navn | Klik for at fastgøre den aktuelle note. Klik igen, eller brug **Auto**, for at frigive den. |
| 7 | Højre pil | Med en node fastgjort, vælg den næste højere tone. |
| 8 | Enkelttone | Mål en tone med op til tre siv, der lyder sammen. |
| 9 | Oktaver | Mål en tone sammen med dens øverste oktaver. |
| 10 | Akkorder | Mål en akkord med tre toner. Knapperne til pinning af noter og reed-valg er deaktiveret her. |
| 11 | Siv 1 | Medtag det første siv. I Octaves er dette grundtonen og bliver ved. |
| 12 | Siv 2 | Inkluder det andet siv. I oktaver skal du inkludere tonen en oktav højere. |
| 13 | Siv 3 | Inkluder det tredje siv. I oktaver skal du inkludere tone to oktaver højere. Mindst én reed skal forblive valgt i enkelt tone. |
| 14 | Højttaler | Slå lyden fra eller til for appens lyd: referencetoner og WAV-afspilning. Dette slår ikke mikrofonen fra. |
| 15 | Lydstyrkeskyder | Skift, hvor højt appen afspiller lyd. Hold markøren over for at se procentdelen. Slå lyden til først, hvis skyderen er deaktiveret. |
| 16 | Bølge symbol | Åbn eller luk signalgeneratoren beskrevet nedenfor. |
| 17 | Snefnug | Hold hver stabil læsning, indtil noten slutter. Klik igen for at slå dette fra. |
| 18 | Øre | Lær rummets baggrundsstøj igen. Forbliv stille i cirka fire sekunder. Tilgængelig, mens mikrofonen kører og ikke allerede lærer. |
| 19 | Stem | Vend tilbage til indstillingsskærmen. |
| 20 | Indstillinger | Åbn indstillingerne beskrevet nedenfor. |
| 21 | Hjælp | Vis de indbyggede instruktioner og tastaturgenveje. Luk med **X**. |
| 22 | Om SmeggTuner | Vis version, offlinebrugsvejledning, privatlivspolitik og licens. Brug e-mail-linket til at kontakte teknisk support, eller Ko-fi for at give en donation. Luk med **X**. |

## Indstillinger

Ændringer gemmes automatisk. Klik på **Stem** for at vende tilbage.

[![De fire indstillingsgrupper forstørret: mikrofon, detektion, aflæsninger og udseende](../../assets/screenshots/usage-settings-da.png)](../../assets/screenshots/usage-settings-da.png)

| Gruppe | Kontrol | Betydning |
|---|---|---|
| A - Mikrofon | Inputenhed + opdateringspil | Vælg mikrofonen; Opdater listen efter at have tilsluttet en. Stop tuning, før du ændrer den. |
| A | Netbrun: Ingen / 50 Hz / 60 Hz | Forlad **Ingen**, medmindre du hører strømnettet summen. Vælg den passende frekvens for at filtrere den. Stop tuning, før du ændrer dette. |
| A | Lydkortkalibrering: Åbn | Vis kalibreringsskærmen uden at starte en måling. |
| A | Kalibrer / Annuller | Start kalibrering, eller annuller en, der kører. Den nærliggende tekst viser dens status. |
| A | Automatisk indgangsniveau | Lad appen justere mikrofonniveauet under måling, hvis enheden understøtter det. |
| B - Genkendelse | Hurtig / Afbalanceret / Stabil | **Hurtig** følger ændringer hurtigt, men kan vælge den forkerte note. **Afbalanceret** er en mellemindstilling. **Stabil** ændrer noter langsommere. |
| B | Transponering: minus / plus | Indstil, hvor mange halvtoner instrumentet lyder over dets nodenavne, fra 0 til 11. Bruges i tilstanden Enkelt tone. Lad 0 være for et utransponeret instrument. |
| B | Vis løbende måleværdier ved manuelt tonevalg | Vis opdateringer, før den manuelt valgte note er låst. |
| B | Lås kammertonen | Undgå ændringer i A4-feltet på indstillingsskærmen. |
| C - Målinger | Tolerancer: Siv / Beat | Indtast hvor meget afvigelse du accepterer. Mindre tal betyder strengere dømmekraft. Disse indstillinger ændrer ikke lyden. |
| C | Afvigelsesenhed: Enheder / Cents | Vælg, hvordan reed-afvigelse skal vises. En enhed er 0,06 % af sedlens frekvens; en cent er en hundrededel af en halvtone. |
| C | Enhed for svævning | Vælg **Hz** for at aflæse slagfrekvensen i hertz. Den anden knap viser den valgte enhed for reed-afvigelse. |
| C | Tonenavne | Vælg internationale B-, tyske **H**-, Do Re Mi- eller polske C Cis D... H-navne. |
| D - Udseende | Tema: System / Lys / Mørk | Følg skrivebordstemaet, eller vælg en lys eller mørk skærm. |
| D | Accent: Desktop / Brugerdefineret | Følg skrivebordsfarven, eller vælg din egen. Under **Brugerdefineret** skal du klikke på farvefirkanten for at åbne vælgeren. Vælg en farve → **Accepter**. **Annuller** eller **X** forkaster valget. |
| D | Farvevælger | Klik på en forudindstillet firkant, skriv en farvekode i #rrggbb, eller træk **Farvetone** (farve), **Mætning** (farvestyrke) og **Lysstyrke** (lysstyrke). Eksempel-firkanten viser dit valg. **Accepter** anvender det; Annuller / X kasserer den. |
| D | Sprog | Vælg visningssproget fra listen. |
| D | Minimer til statusområdet ved lukning | Lukning af vinduet efterlader appen kørende ved siden af ​​skrivebordsuret. Klik på dets bakkeikon for at skjule/vise det; bakkemenuen har **Vis** og **Afslut**. |

## Signalgenerator

Klik på værktøjslinjeknap 16 for at åbne den. Den afspiller en referencelyd til sammenligning efter øret. Klik på 16 igen for at vende tilbage til aflæsningerne.

[![Signalgenerator med dens seks grupper af kontroller markeret](../../assets/screenshots/usage-signal-da.png)](../../assets/screenshots/usage-signal-da.png)

| Nej. | Kontrol | Hvad den gør |
|---|---|---|
| 1 | Venstre/højre pile og note | Vælg en lavere eller højere tone. Noden og frekvenserne under den viser, hvad der vil spille. Overskriften viser A4-referencen. |
| 2 | Minus / tal / plus | Indstil hver tones offset i cents. Minus sænker det med en cent; plus hæver det. Du kan også indtaste nummeret og trykke på Enter. Område: -100 til +100. **Esc** annullerer indtastning. |
| 3 | X ved siden af en tone | Fjern den tone. Den sidste tone kan ikke fjernes. |
| 4 | Tilføj en tone | Tilføj endnu en lyd, op til fire sammen. Hver får sit eget offset. |
| 5 | Sinus / Tungeklang | **Sinus** spiller en ren tone. **Tungeklang** tilføjer overtoner for at efterligne et rør. |
| 6 | Afspil / Stop | Start eller stop referencelyden. Når der ikke er valgt nogen node, venter Play på den første registrerede node. Mens tonen lyder, stopper mikrofonmålingen. |

Den øverste højttaler og lydstyrkeskyderen styrer også denne lyd. **Indgang**-kortet forbliver over generatoren.

## WAV optagelser

Mikrofonmenu 2 → **Analysér optagelse…** → vælg en WAV-fil → **Åbn**. **Annuller** forlader det aktuelle input uændret. Filkortet erstatter **Indgang**.

[![WAV-afspilningsknapper og bølgeformen med nummererede kontroller](../../assets/screenshots/usage-file-da.png)](../../assets/screenshots/usage-file-da.png)

| Nej. | Kontrol | Hvad den gør |
|---|---|---|
| 1 | Afspil / Pause | Afspil og mål optagelsen; pause ved den aktuelle position. |
| 2 | Stop | Stop og vend tilbage til starten af ​​den valgte del. |
| 3 | Spring over for at starte | Hop til starten af den valgte del. |
| 4 | Spring til ende | Hop til dens ende. |
| 5 | Løkke | Gentag den valgte del, eller hele filen, hvis intet er valgt. |
| 6 | Forstørrelsesglas minus | Zoom ud for at se mere af optagelsen. |
| 7 | Forstørrelsesglas plus | Zoom ind for at se en mindre del i detaljer. |
| 8 | Udvid pile | Vis hele optagelsen. |
| 9 | Ryd markering | Vælg hele optagelsen igen. |
| A | Bølgeform og tidslinje | Klik for at flytte afspilningspositionen. Træk hen over bølgeformen for at vælge en del. Træk afspilningshovedet eller tidslinjen for at bevæge dig gennem lyden. Zoomer på musehjul; Shift + hjul flytter visningen sidelæns. |
| B | Nederste oversigtsliste | Klik eller træk for at flytte det synlige vindue gennem optagelsen. |
| - | Filnavn og tidstæller | Overskriften viser filnavnet, den aktuelle position og den samlede varighed. |

Brug den øverste højttaler og lydstyrkeskyderen til at afspille lyd. I et lille vindue er filens ekstra kontroller under dens tuning-kontrolknap. For at vende tilbage til live tuning: stop afspilning → mikrofonmenu → vælg din mikrofon → **Start måling med mikrofon**.

## Kalibrering af lydkort

Åbn urknappen 3 eller Indstillinger → Lydkortkalibrering → Åbn. Det korrigerer lydkortets timing, separat for hver mikrofon. Der skal ikke spilles en node.

[![Kalibreringstrin, status, målinger og handlingsknapper](../../assets/screenshots/usage-calibration-da.png)](../../assets/screenshots/usage-calibration-da.png)

| Nej. | Område eller kontrol | Hvad det betyder |
|---|---|---|
| 1 | Varm op → Mål → Udført | Den nuværende fase. En fremskridtsindikator vises under måling. |
| 2 | Status og resultat | Siger om kalibrering mangler, kører, er vellykket eller upålidelig. Følg beskeden, hvis den beder dig om at prøve igen. |
| 3 | Urfigurer og graf | Urforskydning: målt tidsfejl. Stabilitet: hvor meget varierer det. Sample rate: lydprøver pr. sekund. Forløbet: tid brugt. Frafald: manglende lydblokke. Disse er aflæsninger, ikke indstillinger. |
| 4 | Tilbage / Annuller | Vend tilbage til den forrige skærm; under måling annullerer denne knap kalibrering. |
| 5 | Kalibrer / Kalibrer igen | Start en måling eller gentag den. Vent, indtil det er færdigt, normalt omkring et minut. |

Ved første start åbner **Kalibrer nu** og starter denne proces. **Fortsæt uden korrektion** begynder at tune uden den korrektion. Efter kalibrering skal du vende tilbage til Tune og trykke på Start.

## Tastatur og små vinduer

| Hvor | Nøgler | Handling |
|---|---|---|
| Hovedskærme | 1 / 2 | Tune / Indstillinger. Disse taster vælger ikke reed counts. |
| Tuner | A | Skift automatisk/manuel nodevalg. |
| Fastgjort note | Venstre / Højre, eller komma / punktum | Forrige/næste note. |
| Tuner | **H**; **Space** med mikrofonindgang | Slå hold. |
| Signalgenerator | **Space**; Venstre / Højre; Ned/Op | Afspil/stop; skift en halvtone; ændre en oktav. |
| WAV fil | **Space**, **Home** / **End**, **L**, **M** | Afspil/pause, valgt start/slut, loop, mute. |
| WAV fil | +/-, **F**, **S** | Zoom ind/ud, tilpas hele filen, tilpas valgt del. |

Genveje tager ikke over, mens du skriver i et felt eller bruger en åben dialog. I et lille vindue skal du bruge fanerne Input / Notes / Spectrum, værktøjslinjens menu med ekstra kontrol og pilene ved siden af ​​resultatkort.

## Hvis der ikke vises noget

Stop → tjek mikrofonen → Start. Forbliv stille, mens appen lærer rumstøjen at kende, og hold derefter en tone stille og roligt. **For svagt** betyder, at den ikke kan høre nok lyd. **Signalet er upålideligt** betyder, at inputtet ikke er pålideligt. En grå kontrol bliver ofte tilgængelig efter at have stoppet, ændret tilstand eller valgt en note; svæv over det af årsagen.

Hvis der åbnes et fejlrapportvindue, beskriver meddelelsen og detaljerne fejlen. Dens tilgængelige knapper er:

| Knap | Handling |
|---|---|
| Kopiér rapport / Gem rapport | Kopier rapporten eller gem den i en fil. |
| E-mail rapport / Vis logfil | Åbn din e-mail-applikation med rapporten, eller åbn logfilen. |
| Vent / luk og rapporter | Giv en app, der ikke reagerer, mere tid, eller luk den og forbered dens rapport. |
| Luk / Genstart | Luk rapportvinduet, eller prøv at starte appen igen. |
