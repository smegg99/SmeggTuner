# SmeggTuner: Brukerveiledning

SmeggTuner 1.4.9

[Brukerveiledning (smeggtuner.com)](https://smeggtuner.com/nb/docs/)

1. [Første bruk](#første-bruk)
2. [Tuning-skjermen](#tuning-skjermen)
3. [Hver verktøylinjeknapp](#hver-verktøylinjeknapp)
4. [Innstillinger](#innstillinger)
5. [Signalgenerator](#signalgenerator)
6. [WAV-opptak](#wav-opptak)
7. [Kalibrering av lydkort](#kalibrering-av-lydkort)
8. [Tastatur og små vinduer](#tastatur-og-små-vinduer)
9. [Hvis ingenting vises](#hvis-ingenting-vises)

Hold musepekeren over en knapp og vent et øyeblikk for å se hva den gjør. Ingen klikk nødvendig. Klikk på et bilde for å forstørre det. En farget knapp er valgt; en blek knapp er utilgjengelig i gjeldende modus.

Denne veiledningen og bildene er tilgjengelige offline via **Hjelp** eller Om → Slik bruker du SmeggTuner. Om → Personvernerklæring forklarer hvordan appen håndterer dataene dine, også uten internettforbindelse.

Tillat mikrofontilgang på Android når du blir bedt om det. Du kan fortsatt analysere en WAV-fil hvis du nekter. Lydopptak stopper når du forlater appen. På en telefon viser tuneren ett plott om gangen: fanene over den bytter mellom Input, Notes og Spectrum. Utgangsvolumet er i **Innstillinger** der, og **Hjelp** og **Om SmeggTuner** er egne rom ved siden av **Stem** og **Innstillinger**. Innstillinger for bare skrivebord, for eksempel systemstatusfeltet, gjelder ikke på Android.

## Første bruk

1. [Last ned og installer](https://smeggtuner.com/nb/#downloads) → åpne **SmeggTuner** fra applikasjonsmenyen.
2. Koble til mikrofonen → åpne mikrofonmenyen → velg den.
3. For et første forsøk, velg et single-reed register på trekkspillet. La **Auto**, **Enkelttone** og **Stemtunger** 1 være valgt.
4. Klikk på den grønne **Start måling med mikrofon**-trekanten. Hvis du blir spurt: **Kalibrer nå** → vent omtrent ett minutt → **Tilbake** → **Start måling med mikrofon** igjen.
5. Hold deg stille de første sekundene → spill en tone jevnt → les nummeret under **Stemtunge 1**. En negativ lesning betyr at seddelen er flat. En positiv lesning betyr at lappen er skarp. Null betyr at tonen stemmer.
6. Klikk på **Stopp**-firkanten når du er ferdig.

Tremolo siv er bevisst forskjøvet. De trenger ikke alle lese null.

## Tuning-skjermen

Dette eksemplet har alle tre trekkspillrørene valgt, så hvert resultatkort er synlig.

[![Alle kort på innstillingsskjermen, merket A til G](../../assets/screenshots/usage-nb.png)](../../assets/screenshots/usage-nb.png)

| Kort | Hva den viser eller gjør |
|---|---|
| A - Inngang | Lyden når mikrofonen. Overskriften viser inngangsnivået mens du kjører. **Signalet er for sterkt** betyr at lyden overbelaster inngangen; flytte deg lenger unna eller senk inngangsnivået. |
| B - Toner | Notatområdet. Klikk på et notat for å velge det manuelt. Holder du musen nede, spilles også den tonen med mindre utgangen er dempet; dra flytter mellom notater. **Auto** går tilbake til automatisk deteksjon. I akkordmodus spiller et tone et klikk, men fester det ikke. |
| C - Spektrum | Frekvensene i lyden. Topper hjelper deg med å se sivet og deres overtoner. Dette er en skjerm, ikke en knapp. |
| D - Note og A4 | Notens navn, frekvens i Hz og status. **Stabil måling** vises når tuneren har en jevn lesing. Klikk på **A4**-nummeret, skriv inn referansehøyden og trykk på **Enter**. Rekkevidden er 430-450 Hz; **Esc** kansellerer redigeringen. La den stå på 440 med mindre du trenger en annen referanse. |
| E - Avviksskala | Viser hvor langt lyden er fra valgt tonehøyde: venstre er lavere, høyre er høyere, sentrum er null. |
| F - Stemtunge 1 / Stemtunge 2 / Stemtunge 3 | Hvert kort viser det sivets avvik. Et tomt eller **ikke registrert**-resultat er ikke null. Oktaver og akkorder endrer hvilke lyder disse kortene representerer. |
| F - Slå 1 til 2 | Takhastigheten mellom første og andre siv. |
| F - Slå 2 til 3 | Takthastigheten mellom andre og tredje siv. |
| G - Nederste stang | Appnavn, versjon, meldinger, **Hjelp** og **Om SmeggTuner**. En feilmelding her forklarer en handling som mislyktes. |

I et lite vindu blir Input / Notes / Spectrum til faner. Tuning-controls-knappen åpner de ekstra verktøylinjekontrollene. Venstre/høyre knapper ved siden av resultatkortene viser de andre resultatene når de ikke alle passer.

## Hver verktøylinjeknapp

[![Forstørret verktøylinje med hver kontroll nummerert 1 til 22](../../assets/screenshots/usage-toolbar-nb.png)](../../assets/screenshots/usage-toolbar-nb.png)

| Nei. | Knapp eller kontroll | Hva du skal gjøre |
|---|---|---|
| 1 | Start måling med mikrofon / Stopp | Grønn trekant: lytt til mikrofonen. Firkant: slutt å lytte. For en WAV-fil, bruk dens egen Play-knapp. |
| 2 | Mikrofon / filmeny | Velg **Systemstandard**, en navngitt mikrofon, eller **Analyser opptak…** for å åpne en WAV-fil. **Oppdater enhetslisten** ser etter en nylig tilkoblet mikrofon. Stopp først for å endre inngangen. |
| 3 | Klokke / kalibrering | Åpne lydkortkalibrering. Denne påminnelsen vises når kalibrering mangler, er upålitelig eller kjører. Du kan også åpne kalibrering fra Innstillinger. |
| 4 | Auto | La appen velge noten du spiller. |
| 5 | Venstre pil | Med en note festet, velg den neste nederste noten. |
| 6 | Noter navn | Klikk for å feste gjeldende notat. Klikk igjen, eller bruk **Auto**, for å frigjøre den. |
| 7 | Høyre pil | Med en note festet, velg den neste høyere tonen. |
| 8 | Enkelttone | Mål én tone med opptil tre siv som klinger sammen. |
| 9 | Oktaver | Mål en tone sammen med dens øvre oktaver. |
| 10 | Akkorder | Mål en tre-toners akkord. Notatfesting og reed-valgknapper er deaktivert her. |
| 11 | Siv 1 | Ta med det første sivet. I Octaves er dette grunntonen og forblir på. |
| 12 | Siv 2 | Ta med det andre sivet. I oktaver inkluderer du tonen en oktav høyere. |
| 13 | Siv 3 | Ta med det tredje sivet. I oktaver inkluderer du tonen to oktaver høyere. Minst ett siv må forbli valgt i Single note. |
| 14 | Høyttaler | Demp eller slå på lyden til appen: referansetoner og WAV-avspilling. Dette demper ikke mikrofonen. |
| 15 | Volumglidebryter | Endre hvor høyt appen spiller av lyd. Hold markøren for å se prosentandelen. Slå på lyden først hvis glidebryteren er deaktivert. |
| 16 | Bølgesymbol | Åpne eller lukk signalgeneratoren beskrevet nedenfor. |
| 17 | Snøfnugg | Hold hver stabil lesing til notatet slutter. Klikk igjen for å slå av dette. |
| 18 | Øre | Lær rommets bakgrunnsstøy igjen. Hold deg stille i omtrent fire sekunder. Tilgjengelig mens mikrofonen går og ikke allerede lærer. |
| 19 | Stem | Gå tilbake til innstillingsskjermen. |
| 20 | Innstillinger | Åpne innstillingene beskrevet nedenfor. |
| 21 | Hjelp | Vis de innebygde instruksjonene og hurtigtastene. Lukk med **X**. |
| 22 | Om SmeggTuner | Vis versjonen, bruksveiledningen for bruk uten nett, personvernreglene og lisensen. Bruk e-postlenken for å kontakte teknisk støtte, eller Ko-fi for å gi en donasjon. Lukk med **X**. |

## Innstillinger

Endringer lagres automatisk. Klikk **Stem** for å gå tilbake.

[![De fire innstillingsgruppene forstørret: mikrofon, deteksjon, avlesninger og utseende](../../assets/screenshots/usage-settings-nb.png)](../../assets/screenshots/usage-settings-nb.png)

| Gruppe | Kontroll | Mening |
|---|---|---|
| A - Mikrofon | Inndataenhet + oppdateringspil | Velg mikrofonen; oppdater listen etter at du har koblet en til. Stopp innstillingen før du endrer den. |
| A | Nettbrumming: Ingen / 50 Hz / 60 Hz | Forlat **Ingen** med mindre du hører nettsumming. Velg riktig frekvens for å filtrere den. Stopp tuning før du endrer dette. |
| A | Lydkortkalibrering: Åpne | Vis kalibreringsskjermen uten å starte en måling. |
| A | Kalibrer / Avbryt | Start kalibrering, eller avbryt en som kjører. Den nærliggende teksten viser statusen. |
| A | Automatisk inngangsnivå | La appen justere mikrofonnivået mens den måler, hvis enheten støtter det. |
| B - Gjenkjenning | Rask / Balansert / Stabil | **Rask** følger endringer raskt, men kan velge feil notat. **Balansert** er en mellominnstilling. **Stabil** endrer notater saktere. |
| B | Transponere: minus / pluss | Still inn hvor mange halvtoner instrumentet høres over notenavnene, fra 0 til 11. Brukes i enkeltnotemodus. La 0 stå for et utransponert instrument. |
| B | Vis løpende måleverdier ved manuelt tonevalg | Vis oppdateringer før det manuelt valgte notatet har låst seg. |
| B | Lås kammertonen | Forhindre endringer i A4-feltet på innstillingsskjermen. |
| C - Målinger | Toleranser: Reed / Beat | Skriv inn hvor mye avvik du godtar. Mindre tall betyr strengere dømmekraft. Disse innstillingene endrer ikke lyden. |
| C | Avviksenhet: Enheter / Cent | Velg hvordan reed-avvik skal vises. En enhet er 0,06 % av seddelens frekvens; en cent er en hundredel av en halvtone. |
| C | Enhet for slag | Velg **Hz** for å lese slagfrekvensen i hertz. Den andre knappen viser enheten valgt for reed-avvik. |
| C | Tonenavn | Velg internasjonale B-, tyske **H**-, Do Re Mi- eller polske C Cis D... H-navn. |
| D - Utseende | Tema: System / Lys / Mørk | Følg skrivebordstemaet, eller velg en lys eller mørk skjerm. |
| D | Aksent: Desktop / Custom | Følg skrivebordsfargen, eller velg din egen. Under **Egendefinert** klikker du på fargefirkanten for å åpne velgeren. Velg en farge → **Godta**. **Avbryt** eller **X** forkaster valget. |
| D | Fargevelger | Klikk på en forhåndsinnstilt firkant, skriv inn en fargekode i #rrggbb, eller dra **Fargetone** (farge), **Metning** (fargestyrke) og **Lysstyrke** (lysstyrke). Forhåndsvisningsfeltet viser valget ditt. **Godta** bruker det; Avbryt / X forkaster den. |
| D | Språk | Velg visningsspråk fra listen. |
| D | Minimer til systemstatusfeltet ved lukking | Når du lukker vinduet, kjører appen ved siden av skrivebordsklokken. Klikk på ikonet for å skjule/vise det; skuffmenyen har **Vis** og **Avslutt**. |

## Signalgenerator

Klikk på verktøylinjeknapp 16 for å åpne den. Den spiller en referanselyd for sammenligning etter gehør. Klikk 16 igjen for å gå tilbake til avlesningene.

[![Signalgenerator med sine seks grupper av kontroller merket](../../assets/screenshots/usage-signal-nb.png)](../../assets/screenshots/usage-signal-nb.png)

| Nei. | Kontroll | Hva den gjør |
|---|---|---|
| 1 | Venstre / høyre piler og note | Velg en lavere eller høyere tone. Noten og frekvensene under viser hva som skal spilles. Overskriften viser A4-referansen. |
| 2 | Minus / tall / pluss | Angi hver tones forskyvning i cent. Minus senker den med én cent; pluss hever det. Du kan også skrive inn nummeret og trykke Enter. Område: -100 til +100. **Esc** kansellerer skriving. |
| 3 | X ved siden av en tone | Fjern den tonen. Den siste tonen kan ikke fjernes. |
| 4 | Legg til en tone | Legg til en annen lyd, opptil fire sammen. Hver får sin egen offset. |
| 5 | Sinus / Tungeklang | **Sinus** spiller en ren tone. **Tungeklang** legger til overtoner for å imitere et siv. |
| 6 | Spill av / Stopp | Start eller stopp referanselyden. Med ingen tone valgt, venter Play på den første oppdagede noten. Mens tonen høres, stopper mikrofonmålingen. |

Den øverste høyttaleren og volumglidebryteren styrer også denne lyden. **Inngang**-kortet forblir over generatoren.

## WAV-opptak

Mikrofonmeny 2 → **Analyser opptak…** → velg en WAV-fil → **Åpne**. **Avbryt** lar gjeldende inngang være uendret. Filkortet erstatter **Inngang**.

[![WAV-avspillingsknapper og bølgeformen med nummererte kontroller](../../assets/screenshots/usage-file-nb.png)](../../assets/screenshots/usage-file-nb.png)

| Nei. | Kontroll | Hva den gjør |
|---|---|---|
| 1 | Spill av / Pause | Spill av og mål opptaket; pause ved gjeldende posisjon. |
| 2 | Stopp | Stopp og gå tilbake til starten av den valgte delen. |
| 3 | Hopp for å starte | Hopp til starten av den valgte delen. |
| 4 | Hopp til slutt | Hopp til slutten. |
| 5 | Løkke | Gjenta den valgte delen, eller hele filen hvis ingenting er valgt. |
| 6 | Forstørrelsesglass minus | Zoom ut for å se mer av opptaket. |
| 7 | Forstørrelsesglass pluss | Zoom inn for å se en mindre del i detalj. |
| 8 | Utvid pilene | Vis hele opptaket. |
| 9 | Fjern valg | Velg hele opptaket på nytt. |
| A | Bølgeform og tidslinje | Klikk for å flytte avspillingsposisjonen. Dra over bølgeformen for å velge en del. Dra spillehodet eller tidslinjen for å flytte gjennom lyden. Zoomer på musehjul; Shift + hjul flytter visningen sidelengs. |
| B | Nederste oversiktslist | Klikk eller dra for å flytte det synlige vinduet gjennom opptaket. |
| - | Filnavn og tidsteller | Overskriften viser filnavnet, gjeldende posisjon og total varighet. |

Bruk topphøyttaleren og volumglidebryteren for å spille av lyd. I et lite vindu er filens ekstra kontroller under tuning-kontrollknappen. For å gå tilbake til live tuning: stopp avspilling → mikrofonmeny → velg mikrofonen din → **Start måling med mikrofon**.

## Kalibrering av lydkort

Åpne klokkeknappen 3, eller Innstillinger → Lydkortkalibrering → Åpne. Den korrigerer lydkortets timing, separat for hver mikrofon. Ingen tone må spilles.

[![Kalibreringstrinn, status, målinger og handlingsknapper](../../assets/screenshots/usage-calibration-nb.png)](../../assets/screenshots/usage-calibration-nb.png)

| Nei. | Område eller kontroll | Hva det betyr |
|---|---|---|
| 1 | Varm opp → Mål → Ferdig | Det nåværende stadiet. En fremdriftsindikator vises under måling. |
| 2 | Status og resultat | Sier om kalibrering mangler, kjører, vellykket eller upålitelig. Følg meldingen hvis den ber deg om å prøve på nytt. |
| 3 | Klokkefigurer og graf | Klokkeforskyvning: målt tidsfeil. Stabilitet: hvor mye varierer det. Samplingshastighet: lydprøver per sekund. Forløpt: tid brukt. Frafall: manglende lydblokker. Dette er målinger, ikke innstillinger. |
| 4 | Tilbake / Avbryt | Gå tilbake til forrige skjermbilde; mens du måler, kansellerer denne knappen kalibreringen. |
| 5 | Kalibrer / Kalibrer på nytt | Start en måling eller gjenta den. Vent til den er ferdig, vanligvis omtrent et minutt. |

Ved første start åpnes **Kalibrer nå** og starter denne prosessen. **Fortsett uten korreksjon** begynner å stille inn uten den korrigeringen. Etter kalibrering går du tilbake til Tune og trykker på Start.

## Tastatur og små vinduer

| Hvor | Nøkler | Handling |
|---|---|---|
| Hovedskjermer | 1 / 2 | Tune / Innstillinger. Disse tastene velger ikke reed counts. |
| Tuner | A | Bytt automatisk/manuelt notatvalg. |
| Festet notat | Venstre / Høyre, eller komma / punktum | Forrige/neste notat. |
| Tuner | **H**; **Space** med mikrofoninngang | Slå på hold. |
| Signalgenerator | **Space**; Venstre / Høyre; Ned / Opp | Spill/stopp; endre en halvtone; endre en oktav. |
| WAV-fil | **Space**, **Home** / **End**, **L**, **M** | Spill av/pause, valgt start/slutt, loop, mute. |
| WAV-fil | + / -, **F**, **S** | Zoom inn/ut, passe hele filen, passe valgt del. |

Snarveier tar ikke over mens du skriver i et felt eller bruker en åpen dialog. I et lite vindu bruker du Input / Notes / Spectrum-fanene, verktøylinjens ekstrakontrollmeny og pilene ved siden av resultatkort.

## Hvis ingenting vises

Stopp → sjekk mikrofonen → Start. Hold deg stille mens appen lærer romstøyen, og hold deretter en tone stødig. **For svakt** betyr at den ikke kan høre nok lyd. **Signalet er upålitelig** betyr at inngangen ikke er pålitelig. En grå kontroll blir ofte tilgjengelig etter å ha stoppet, endret modus eller valgt et notat; hold musepekeren over den av grunnen.

Hvis et feilrapportvindu åpnes, beskriver meldingen og detaljene feilen. De tilgjengelige knappene er:

| Knapp | Handling |
|---|---|
| Kopier rapport / Lagre rapport | Kopier rapporten eller lagre den i en fil. |
| E-postrapport / Vis loggfil | Åpne e-postprogrammet med rapporten, eller åpne loggfilen. |
| Vent / Lukk og rapporter | Gi en app som ikke reagerer mer tid, eller lukk den og klargjør rapporten. |
| Lukk / Start på nytt | Lukk rapportvinduet eller prøv å starte appen på nytt. |
