# SmeggTuner: Käyttöopas

SmeggTuner 1.4.9

[Käyttöopas (smeggtuner.com)](https://smeggtuner.com/fi/docs/)

1. [Ensimmäinen käyttökerta](#ensimmäinen-käyttökerta)
2. [Viritysnäyttö](#viritysnäyttö)
3. [Jokainen työkalupalkin painike](#jokainen-työkalupalkin-painike)
4. [Asetukset](#asetukset)
5. [Signaaligeneraattori](#signaaligeneraattori)
6. [WAV-tallenteet](#wav-tallenteet)
7. [Äänikortin kalibrointi](#äänikortin-kalibrointi)
8. [Näppäimistö ja pienet ikkunat](#näppäimistö-ja-pienet-ikkunat)
9. [Jos mitään ei näy](#jos-mitään-ei-näy)

Vie hiiri painikkeen päälle ja odota hetki nähdäksesi, mitä se tekee. Klikkausta ei tarvita. Klikkaa kuvaa suurentaaksesi sen. Värillinen painike on valittu; vaalea painike ei ole käytettävissä nykyisessä tilassa.

Tämä opas ja sen kuvat ovat saatavilla offline-tilassa **Ohje**:n kautta tai Tietoja → SmeggTunerin käyttäminen. Tietoja → Tietosuojakäytäntö selittää, kuinka sovellus käsittelee tietojasi, myös ilman Internet-yhteyttä.

Androidissa salli mikrofonin käyttö pyydettäessä. Voit silti analysoida WAV-tiedoston, jos kieltäydyt. Äänen tallennus pysähtyy, kun poistut sovelluksesta. Puhelimessa viritin näyttää yhden kaavion kerrallaan: sen yläpuolella olevat välilehdet vaihtelevat Input, Notes ja Spectrum välillä. Lähtömäärä on siellä **Asetukset**:ssä, ja **Ohje** ja **Tietoja** ovat omia huoneita **Viritys**:n ja **Asetukset**:n rinnalla. Vain työpöytäasetukset, kuten ilmaisinalue, eivät koske Androidia.

## Ensimmäinen käyttökerta

1. [Lataa ja asenna](https://smeggtuner.com/fi/#downloads) → avaa **SmeggTuner** sovellusvalikosta.
2. Liitä mikrofoni → avaa mikrofonivalikko → valitse se.
3. Valitse ensimmäiseksi kokeiluksi haitarissa yksikiekkoinen rekisteri. Jätä **Automaattinen**, **Yksi sävel** ja **Kielet** 1 valituiksi.
4. Napsauta vihreää **Aloita mittaus**-kolmiota. Jos kysytään: **Kalibroi nyt** → odota noin minuutti → **Palaa** → **Aloita mittaus** uudelleen.
5. Pysy hiljaa muutaman ensimmäisen sekunnin ajan → toista yksi nuotti tasaisesti → lue numero **Kieli 1**:stä. Negatiivinen lukema tarkoittaa, että nuotti on litteä. Positiivinen lukema tarkoittaa, että nuotti on terävä. Nolla tarkoittaa, että nuotti on vireessä.
6. Napsauta **Pysäytä**-neliötä, kun olet valmis.

Tremolo-ruoko on tarkoituksella kompensoitu. Kaikkien ei tarvitse lukea nollaa.

## Viritysnäyttö

Tässä esimerkissä on valittuna kaikki kolme haitariruokoa, joten jokainen tuloskortti on näkyvissä.

[![Kaikki viritysnäytön kortit, merkityt A–G](../../assets/screenshots/usage-fi.png)](../../assets/screenshots/usage-fi.png)

| kortti | Mitä se näyttää tai tekee |
|---|---|
| A - Tulo | Ääni saavuttaa mikrofonin. Sen otsikko näyttää syöttötason ajon aikana. **Signaali liian voimakas** tarkoittaa, että ääni ylikuormittaa tuloa; siirry kauemmas tai alenna tulotasoa. |
| B - Nuotit | Nuottialue. Napsauta muistiinpanoa valitaksesi sen manuaalisesti. Kun pidät hiirtä painettuna, myös nuotti toistetaan, ellei lähtöä ole mykistetty; vetämällä liikkeitä nuottien välillä. **Automaattinen** palaa automaattiseen tunnistustilaan. Sointutilassa napsauttaminen toistaa nuotin, mutta ei kiinnitä sitä. |
| C - Spektri | Äänen taajuudet. Huiput auttavat sinua näkemään ruokot ja niiden sävyt. Tämä on näyttö, ei painike. |
| D - Note ja A4 | Nuotin nimi, taajuus hertseinä ja tila. **Vakaa lukema** tulee näkyviin, kun virittimen lukema on tasainen. Napsauta **A4**-numeroa, kirjoita viitekorkeus ja paina **Enter**. Alue on 430-450 Hz; **Esc** peruuttaa muokkauksen. Jätä se arvoon 440, ellet tarvitse toista viitettä. |
| E - Poikkeamaasteikko | Näyttää kuinka kaukana ääni on valitusta sävelkorkeudesta: vasen on matalampi, oikea on korkeampi, keskipiste on nolla. |
| F - Kieli 1 / Kieli 2 / Kieli 3 | Jokainen kortti näyttää tuon kaivon poikkeaman. Tyhjä tai **ei havaittu**-tulos ei ole nolla. Oktaavit ja soinnut muuttavat, mitä ääniä nämä kortit edustavat. |
| F - Beat 1-2 | Ryöstön nopeus ensimmäisen ja toisen kielekkeen välillä. |
| F - Beat 2-3 | Ryöstön nopeus toisen ja kolmannen kielekkeen välillä. |
| G - Alapalkki | Sovelluksen nimi, versio, viestit, **Ohje** ja **Tietoja**. Tässä oleva virheilmoitus selittää toiminnon, joka epäonnistui. |

Pienessä ikkunassa Input / Notes / Spectrum muuttuvat välilehdiksi. Tuning-controls -painike avaa työkalupalkin ylimääräiset säätimet. Tuloskorttien vieressä olevat vasen/oikea painikkeet näyttävät muut tulokset, kun ne eivät kaikki mahdu.

## Jokainen työkalupalkin painike

[![Laajennettu työkalurivi, jossa jokainen säädin on numeroitu 1-22](../../assets/screenshots/usage-toolbar-fi.png)](../../assets/screenshots/usage-toolbar-fi.png)

| Ei | Painike tai säädin | Mitä tehdä |
|---|---|---|
| 1 | Aloita mittaus / Pysäytä | Vihreä kolmio: kuuntele mikrofonia. Neliö: lopeta kuunteleminen. Jos kyseessä on WAV-tiedosto, käytä sen omaa toistopainiketta. |
| 2 | Mikrofoni / tiedostovalikko | Avaa WAV-tiedosto valitsemalla **Järjestelmän oletusmikrofoni**, nimetty mikrofoni tai **Analysoi äänite…**. **Päivitä laiteluettelo** etsii juuri kytkettyä mikrofonia. Pysäytä ensin muuttaaksesi tuloa. |
| 3 | Kello / kalibrointi | Avaa äänikortin kalibrointi. Tämä muistutus tulee näkyviin, kun kalibrointi puuttuu, se on epäluotettava tai käynnissä. Voit myös avata kalibroinnin Asetuksista. |
| 4 | Automaattinen | Anna sovelluksen valita soittamasi nuotti. |
| 5 | Vasen nuoli | Kun nuotti on kiinnitetty, valitse seuraava alempi nuotti. |
| 6 | Huomaa nimi | Kiinnitä nykyinen muistiinpano napsauttamalla. Napsauta uudelleen tai vapauta se **Automaattinen**:llä. |
| 7 | Oikea nuoli | Kun nuotti on kiinnitetty, valitse seuraavaksi korkeampi nuotti. |
| 8 | Yksi sävel | Mittaa yksi nuotti jopa kolmen kielen soiessa yhdessä. |
| 9 | Oktaavit | Mittaa sävel yhdessä sen yläoktaavien kanssa. |
| 10 | Soinnut | Mittaa kolmen nuotin sointu. Muistiinpanojen kiinnitys- ja reed-valintapainikkeet on poistettu käytöstä tässä. |
| 11 | Ruoko 1 | Sisällytä ensimmäinen ruoko. Octavesissa tämä on perussävel ja pysyy päällä. |
| 12 | Ruoko 2 | Sisällytä toinen ruoko. Sisällytä oktaaviin oktaavia korkeampi sävel. |
| 13 | Ruoko 3 | Sisällytä kolmas ruoko. Sisällytä oktaaviin kaksi oktaavia korkeampi sävel. Vähintään yhden kaivon on oltava valittuna Single note -kohdassa. |
| 14 | Kaiutin | Mykistä sovelluksen ääni tai poista mykistys: viiteäänet ja WAV-toisto. Tämä ei mykistä mikrofonia. |
| 15 | Äänenvoimakkuuden liukusäädin | Muuta kuinka kovaa sovellus toistaa ääntä. Vie osoitin nähdäksesi prosenttiosuuden. Poista mykistys ensin, jos liukusäädin on poistettu käytöstä. |
| 16 | Aallon symboli | Avaa tai sulje alla kuvattu signaaligeneraattori. |
| 17 | Lumihiutale | Pidä jokaista vakaata lukemaa, kunnes nuotti loppuu. Napsauta uudelleen poistaaksesi tämän käytöstä. |
| 18 | Korva | Opi huoneen taustamelu uudelleen. Ole hiljaa noin neljä sekuntia. Käytettävissä, kun mikrofoni on käynnissä eikä vielä opi. |
| 19 | Viritys | Palaa viritysnäyttöön. |
| 20 | Asetukset | Avaa alla kuvatut asetukset. |
| 21 | Ohje | Näytä sisäänrakennetut ohjeet ja pikanäppäimet. Sulje **X**:lla. |
| 22 | Tietoja | Näytä versio, offline-käyttöopas, tietosuojakäytäntö ja lisenssi. Käytä sähköpostilinkkiä ottaaksesi yhteyttä tekniseen tukeen tai Ko-fia tehdäksesi lahjoitus. Sulje **X**:lla. |

## Asetukset

Muutokset tallentuvat automaattisesti. Palaa napsauttamalla **Viritys**.

[![Neljä asetusryhmää laajennettiin: mikrofoni, tunnistus, lukemat ja ulkonäkö](../../assets/screenshots/usage-settings-fi.png)](../../assets/screenshots/usage-settings-fi.png)

| ryhmä | Ohjaus | Merkitys |
|---|---|---|
| A - Mikrofoni | Syöttölaite + päivitysnuoli | Valitse mikrofoni; päivitä luettelo sen liittämisen jälkeen. Lopeta viritys ennen kuin muutat sitä. |
| A | Verkko humina: ei mitään / 50 Hz / 60 Hz | Jätä **Ei mitään**, ellet kuule verkkovirrasta huminaa. Valitse sopiva taajuus suodattaaksesi sen. Lopeta viritys ennen kuin muutat tämän. |
| A | Äänikortin kalibrointi: Avaa | Näytä kalibrointinäyttö aloittamatta mittausta. |
| A | Kalibroi / Peruuta | Aloita kalibrointi tai peruuta käynnissä oleva kalibrointi. Lähellä oleva teksti näyttää sen tilan. |
| A | Automaattinen tulotason säätö | Anna sovelluksen säätää mikrofonin tasoa mittauksen aikana, jos laite tukee sitä. |
| B - Tunnistus | Nopea / Tasapainoinen / Vakaa | **Nopea** seuraa muutoksia nopeasti, mutta saattaa valita väärän nuotin. **Tasapainoinen** on keskimmäinen asetus. **Vakaa** muuttaa muistiinpanoja hitaammin. |
| B | Transponoi: miinus / plus | Aseta, kuinka monta puolisäveltä soitin soi nuottinimien yläpuolella, 0 - 11. Käytetään Single note -tilassa. Jätä 0 transponoimattomalle instrumentille. |
| B | Päivitä käsin valitun nuotin lukemaa jatkuvasti | Näytä päivitykset ennen kuin manuaalisesti valittu muistiinpano on lukittu. |
| B | Lukitse vertailusävelen taajuus | Estä viritysnäytön A4-kentän muutokset. |
| C - Lukemat | Toleranssit: Reed / Beat | Kirjoita, kuinka suuren poikkeaman hyväksyt. Pienemmät luvut tarkoittavat tiukempaa tuomiota. Nämä asetukset eivät muuta ääntä. |
| C | Poikkeaman yksikkö: yksikköä / senttiä | Valitse, kuinka reed-poikkeama näytetään. Yksikkö on 0,06 % nuotin taajuudesta; sentti on yksi sadasosa puolisävelestä. |
| C | Huojunnan yksikkö | Valitse **Hz** lukeaksesi syketaajuuden hertseinä. Toinen painike näyttää reed-poikkeamalle valitun yksikön. |
| C | Nuottien nimet | Valitse kansainväliset B-, saksalaiset **H**-, Do Re Mi- tai puolalaiset C Cis D... H-nimet. |
| D - Ulkoasu | Teema: Järjestelmä / Vaalea / Tumma | Seuraa työpöydän teemaa tai valitse vaalea tai tumma näyttö. |
| D | Aksentti: työpöytä / mukautettu | Seuraa työpöydän väriä tai valitse omasi. Napsauta **Oma**-kohdassa värineliötä avataksesi valitsin. Valitse väri → **Hyväksy**. **Peruuta** tai **X** hylkää valinnan. |
| D | Värinvalitsin | Napsauta esiasetettua neliötä, kirjoita värikoodi kohtaan #rrggbb tai vedä **Värisävy** (väri), **Kylläisyys** (värin voimakkuus) ja **Kirkkaus** (kirkkaus). Esikatseluruutu näyttää valintasi. **Hyväksy** käyttää sitä; Peruuta / X hylkää sen. |
| D | Kieli | Valitse näytön kieli luettelosta. |
| D | Pienennä suljettaessa ilmoitusalueelle | Ikkunan sulkeminen jättää sovelluksen toimimaan työpöytäkellon vieressä. Napsauta sen kuvaketta piilottaaksesi tai näyttääksesi sen; lokerovalikossa on **Näytä** ja **Lopeta**. |

## Signaaligeneraattori

Napsauta työkalupalkin painiketta 16 avataksesi sen. Se toistaa vertailuäänen korvalla vertailua varten. Napsauta uudelleen 16 palataksesi lukemiin.

[![Signaaligeneraattori, jonka kuusi ohjausryhmää on merkitty](../../assets/screenshots/usage-signal-fi.png)](../../assets/screenshots/usage-signal-fi.png)

| Ei | Ohjaus | Mitä se tekee |
|---|---|---|
| 1 | Vasen/oikea nuoli ja huomautus | Valitse matalampi tai korkeampi sävel. Nuotti ja sen alla olevat taajuudet osoittavat, mitä soitetaan. Otsikossa näkyy A4-viittaus. |
| 2 | Miinus / numero / plus | Aseta kunkin sävyn siirtymä sentteinä. Miinus alentaa sitä yhdellä sentillä; plus nostaa sitä. Voit myös kirjoittaa numeron ja painaa Enter. Alue: -100 - +100. **Esc** peruuttaa kirjoittamisen. |
| 3 | X äänimerkin vieressä | Poista se sävy. Viimeistä ääntä ei voi poistaa. |
| 4 | Lisää ääni | Lisää toinen ääni, enintään neljä yhdessä. Jokainen saa oman korvauksensa. |
| 5 | Siniaalto / Harmonikan kieliääni | **Siniaalto** soittaa puhdasta sävyä. **Harmonikan kieliääni** lisää ylisävyjä jäljittelemään ruokoa. |
| 6 | Toista / Pysäytä | Aloita tai lopeta viiteääni. Kun nuottia ei ole valittu, Play odottaa ensimmäistä havaittua nuottia. Äänen soidessa mikrofonin mittaus pysähtyy. |

Yläkaiutin ja äänenvoimakkuuden liukusäädin ohjaavat myös tätä ääntä. **Tulo**-kortti jää generaattorin yläpuolelle.

## WAV-tallenteet

Mikrofonivalikko 2 → **Analysoi äänite…** → valitse WAV-tiedosto → **Avaa**. **Peruuta** jättää nykyisen tulon ennalleen. Tiedostokortti korvaa **Tulo**:n.

[![WAV-toistopainikkeet ja aaltomuoto numeroiduilla säätimillä](../../assets/screenshots/usage-file-fi.png)](../../assets/screenshots/usage-file-fi.png)

| Ei | Ohjaus | Mitä se tekee |
|---|---|---|
| 1 | Toista / Tauko | Toista ja mittaa tallenne; tauko nykyiseen paikkaan. |
| 2 | Pysäytä | Pysäytä ja palaa valitun osan alkuun. |
| 3 | Siirry alkuun | Siirry valitun osan alkuun. |
| 4 | Siirry loppuun | Hyppää sen loppuun. |
| 5 | Silmukka | Toista valittu osa tai koko tiedosto, jos mitään ei ole valittu. |
| 6 | Suurennuslasi miinus | Loitonna nähdäksesi lisää tallennetta. |
| 7 | Suurennuslasi plus | Lähennä nähdäksesi pienemmän osan yksityiskohtaisesti. |
| 8 | Laajenna nuolet | Näytä koko tallenne. |
| 9 | Tyhjennä valinta | Valitse koko tallenne uudelleen. |
| A | Aaltomuoto ja aikajana | Napsauta siirtääksesi toistopaikkaa. Valitse osa vetämällä aaltomuodon poikki. Vedä toistopaikkaa tai aikaviivaa liikkuaksesi äänessä. Hiiren pyörän zoomaus; Vaihto + pyörä siirtää näkymää sivuttain. |
| B | Alempi yleiskatsauslista | Napsauta tai vedä siirtääksesi näkyvää ikkunaa tallenteen läpi. |
| - | Tiedoston nimi ja aikalaskuri | Otsikko näyttää tiedostonimen, nykyisen sijainnin ja kokonaiskeston. |

Käytä yläkaiutinta ja äänenvoimakkuuden liukusäädintä äänen toistoon. Pienessä ikkunassa tiedoston lisäsäätimet ovat sen viritys-ohjaimet-painikkeen alla. Palaaminen live-viritykseen: Pysäytä toisto → mikrofonivalikko → valitse mikrofonisi → **Aloita mittaus**.

## Äänikortin kalibrointi

Avaa kellopainike 3 tai Asetukset → Äänikortin kalibrointi → Avaa. Se korjaa äänikortin ajoituksen erikseen kullekin mikrofonille. Nuottia ei tarvitse soittaa.

[![Kalibrointivaiheet, tila, mittaukset ja toimintopainikkeet](../../assets/screenshots/usage-calibration-fi.png)](../../assets/screenshots/usage-calibration-fi.png)

| Ei | Alue tai ohjaus | Mitä se tarkoittaa |
|---|---|---|
| 1 | Lämmittely → Mittaa → Valmis | Nykyinen vaihe. Mittauksen aikana näkyy edistymisen ilmaisin. |
| 2 | Tila ja tulos | Kertoo, puuttuuko kalibrointi, onko se käynnissä, onnistunut tai epäluotettava. Seuraa viestiä, jos se pyytää sinua yrittämään uudelleen. |
| 3 | Kellon luvut ja kaavio | Kellon siirtymä: mitattu ajoitusvirhe. Vakaus: kuinka paljon se vaihtelee. Näytetaajuus: ääninäytteitä sekunnissa. Kulunut: käytetty aika. Pudotukset: puuttuvat äänilohkot. Nämä ovat lukemia, eivät asetuksia. |
| 4 | Palaa / Peruuta | Palaa edelliseen näyttöön; mittauksen aikana tämä painike peruuttaa kalibroinnin. |
| 5 | Kalibroi / Kalibroi uudelleen | Aloita mittaus tai toista se. Odota, kunnes se päättyy, yleensä noin minuutti. |

Ensimmäisessä käynnistyksessä **Kalibroi nyt** avautuu ja käynnistää tämän prosessin. **Jatka ilman korjausta** aloittaa virityksen ilman tätä korjausta. Palaa kalibroinnin jälkeen kohtaan Tune ja paina Start.

## Näppäimistö ja pienet ikkunat

| Missä | Avaimet | Toiminta |
|---|---|---|
| Päänäytöt | 1 / 2 | Viritä / Asetukset. Nämä näppäimet eivät valitse ruokolukuja. |
| Viritin | A | Vaihda automaattinen/manuaalinen nuotinvalinta. |
| Kiinnitetty muistiinpano | Vasen / Oikea tai pilkku / piste | Edellinen/seuraava huomautus. |
| Viritin | **H**; **Space** mikrofonitulolla | Vaihda pito. |
| Signaaligeneraattori | **Space**; Vasen / Oikea; Alas / Ylös | Toista/pysäytys; vaihtaa yksi puolisävel; vaihtaa yhden oktaavin. |
| WAV-tiedosto | **Space**, **Home** / **End**, **L**, **M** | Toisto/tauko, valittu aloitus/loppu, silmukka, mykistys. |
| WAV-tiedosto | + / -, **F**, **S** | Suurenna/pienennä, sovita koko tiedosto, sovita valittu osa. |

Pikanäppäimet eivät ota valtaa, kun kirjoitat kenttään tai käytät avointa valintaikkunaa. Käytä pienessä ikkunassa Input / Notes / Spectrum -välilehtiä, työkalupalkin lisäsäädinvalikkoa ja tuloskorttien vieressä olevia nuolia.

## Jos mitään ei näy

Pysäytä → tarkista mikrofoni → Käynnistä. Pysy hiljaa, kun sovellus oppii huoneen melun, ja paina sitten yhtä nuottia tasaisesti. **Liian hiljainen** tarkoittaa, että se ei kuule tarpeeksi ääntä. **Signaali epäluotettava** tarkoittaa, että tulo ei ole luotettava. Harmaa säädin tulee usein saataville pysähtymisen, tilan vaihtamisen tai nuotin valinnan jälkeen; vie hiiri sen päälle syystä.

Jos virheraporttiikkuna avautuu, viesti ja tiedot kuvaavat virhettä. Sen käytettävissä olevat painikkeet ovat:

| Painike | Toiminta |
|---|---|
| Kopioi raportti / Tallenna raportti | Kopioi raportti tai tallenna se tiedostoon. |
| Sähköpostiraportti / Näytä lokitiedosto | Avaa sähköpostisovelluksesi raportin kanssa tai avaa lokitiedosto. |
| Odota / sulje ja ilmoita | Anna reagoimattomalle sovellukselle lisää aikaa tai sulje se ja valmistele raportti. |
| Sulje / Käynnistä uudelleen | Sulje raporttiikkuna tai yritä käynnistää sovellus uudelleen. |
