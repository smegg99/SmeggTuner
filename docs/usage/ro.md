# SmeggTuner: Ghid de utilizare

SmeggTuner 1.4.9

[Ghid de utilizare (smeggtuner.com)](https://smeggtuner.com/ro/docs/)

1. [Prima utilizare](#prima-utilizare)
2. [Ecranul de reglare](#ecranul-de-reglare)
3. [Fiecare buton din bara de instrumente](#fiecare-buton-din-bara-de-instrumente)
4. [Setări](#setări)
5. [Generator de semnal](#generator-de-semnal)
6. [Înregistrări WAV](#înregistrări-wav)
7. [Calibrarea plăcii de sunet](#calibrarea-plăcii-de-sunet)
8. [Tastatură și ferestre mici](#tastatură-și-ferestre-mici)
9. [Dacă nu apare nimic](#dacă-nu-apare-nimic)

Treceți cu mouse-ul peste un buton și așteptați un moment pentru a vedea ce face. Nu este nevoie de clic. Faceți clic pe o imagine pentru a o mări. Este selectat un buton colorat; un buton pal nu este disponibil în modul curent.

Acest ghid și imaginile sale sunt disponibile offline prin **Ajutor** sau Despre → Cum se utilizează SmeggTuner. Despre → Politica de confidențialitate explică modul în care aplicația vă gestionează datele, de asemenea, fără o conexiune la internet.

Pe Android, permiteți accesul la microfon când vi se cere. Puteți analiza în continuare un fișier WAV dacă refuzați. Captura audio se oprește când părăsiți aplicația. Pe un telefon, tunerul arată câte un grafic: filele de deasupra acestuia comută între Intrare, Note și Spectru. Volumul de ieșire este în **Setări** acolo, iar **Ajutor** și **Despre** sunt camere proprii, alături de **Acordaj** și **Setări**. Setările doar pentru desktop, cum ar fi bara de sistem, nu se aplică pe Android.

## Prima utilizare

1. [Descărcați și instalați](https://smeggtuner.com/ro/#downloads) → deschideți **SmeggTuner** din meniul aplicațiilor dvs.
2. Conectați-vă microfonul → deschideți meniul microfonului → alegeți-l.
3. Pentru o primă încercare, alegeți un registru cu o singură trestie pe acordeon. Lăsați **Automat**, **O notă** și **Ancii** 1 selectate.
4. Faceți clic pe triunghiul verde **Pornește**. Dacă este întrebat: **Calibrează acum** → așteptați aproximativ un minut → **Înapoi** → **Pornește** din nou.
5. Stai liniștit pentru primele câteva secunde → cântă o notă în mod constant → citește numărul de sub **Ancia 1**. O citire negativă înseamnă că nota este plată. O citire pozitivă înseamnă că nota este ascuțită. Zero înseamnă că nota este în ton.
6. Faceți clic pe pătratul **Oprește** când ați terminat.

Tremolole sunt compensate în mod deliberat. Nu trebuie să citească toate zero.

## Ecranul de reglare

Acest exemplu are selectate toate cele trei treburi de acordeon, astfel încât fiecare card de rezultat este vizibil.

[![Toate cardurile de pe ecranul de reglare, marcate de la A la G](../../assets/screenshots/usage-ro.png)](../../assets/screenshots/usage-ro.png)

| Card | Ce arată sau face |
|---|---|
| A - Intrare | Sunetul ajunge la microfon. Antetul său arată nivelul de intrare în timpul rulării. **Semnal prea puternic** înseamnă că sunetul supraîncărcă intrarea; deplasați-vă mai departe sau reduceți nivelul de intrare. |
| B - Note | Gama de note. Faceți clic pe o notă pentru a o alege manual. Ținând apăsat mouse-ul, redă și nota respectivă, cu excepția cazului în care ieșirea este dezactivată; tragerea mișcărilor între note. **Automat** revine la detectarea automată. În modul Acorduri, făcând clic se redă o notă, dar nu o fixează. |
| C - Spectru | Frecvențele din sunet. Vârfurile vă ajută să vedeți stuf și tonurile lor. Acesta este un afișaj, nu un buton. |
| D - Notă și A4 | Numele notei, frecvența în Hz și starea. **Stabil** apare când tunerul are o citire constantă. Faceți clic pe numărul **A4**, introduceți pasul de referință și apăsați **Enter**. Intervalul este de 430-450 Hz; **Esc** anulează editarea. Lăsați-l la 440 dacă nu aveți nevoie de altă referință. |
| E - Scala de abatere | Afișează cât de departe este sunetul de înălțimea selectată: stânga este mai jos, dreapta este mai mare, centrul este zero. |
| F - Ancia 1 / Ancia 2 / Ancia 3 | Fiecare card arată deviația acelui trestie. Un rezultat necompletat sau **nu se aude** nu este zero. Octavele și acordurile schimbă sunetele pe care le reprezintă aceste cărți. |
| F - Bate 1 la 2 | Viteza de bătaie între prima și a doua trestie. |
| F - Bate 2 la 3 | Viteza de bătaie între a doua și a treia trestie. |
| G - Bara de jos | Numele aplicației, versiunea, mesajele, **Ajutor** și **Despre**. Un mesaj de eroare aici explică o acțiune care a eșuat. |

Într-o fereastră mică, Intrare / Note / Spectru devin file. Butonul de control pentru reglare deschide comenzile suplimentare din bara de instrumente. Butoanele stânga/dreapta de lângă cărțile cu rezultate arată celelalte rezultate atunci când nu se potrivesc toate.

## Fiecare buton din bara de instrumente

[![Bară de instrumente mărită cu fiecare control numerotat de la 1 la 22](../../assets/screenshots/usage-toolbar-ro.png)](../../assets/screenshots/usage-toolbar-ro.png)

| Nu. | Buton sau control | Ce să faci |
|---|---|---|
| 1 | Pornește / Oprește | Triunghi verde: ascultați microfonul. Square: nu mai asculta. Pentru un fișier WAV, utilizați propriul său buton Redare. |
| 2 | Meniul microfon/fișier | Alegeți **Dispozitivul implicit al sistemului**, un microfon numit sau **Analizează înregistrarea…** pentru a deschide un fișier WAV. **Actualizează lista dispozitivelor** caută un microfon nou conectat. Opriți mai întâi pentru a schimba intrarea. |
| 3 | Ceas / calibrare | Deschideți calibrarea plăcii de sunet. Acest memento apare atunci când calibrarea lipsește, nu este de încredere sau este în curs de desfășurare. De asemenea, puteți deschide calibrarea din Setări. |
| 4 | Automat | Lasă aplicația să aleagă nota pe care o redați. |
| 5 | Săgeată stânga | Cu o notă fixată, alege următoarea notă inferioară. |
| 6 | Notă numele | Faceți clic pentru a fixa nota curentă. Faceți clic din nou sau utilizați **Automat** pentru a-l elibera. |
| 7 | Săgeată dreapta | Cu o notă fixată, alege următoarea notă mai mare. |
| 8 | O notă | Măsurați o notă cu până la trei treburi care sună împreună. |
| 9 | Octave | Măsurați o notă împreună cu octavele sale superioare. |
| 10 | Acorduri | Măsurați un acord de trei note. Rețineți că butoanele de fixare și de selecție a treselor sunt dezactivate aici. |
| 11 | Stuf 1 | Includeți prima trestie. În Octave, aceasta este nota de bază și rămâne activată. |
| 12 | Stuf 2 | Includeți a doua trestie. În octave, includeți nota cu o octavă mai sus. |
| 13 | Stuf 3 | Includeți a treia trestie. În octave, includeți nota cu două octave mai sus. Cel puțin o trestie trebuie să rămână selectată în Notă simplă. |
| 14 | Difuzor | Dezactivați sau dezactivați sunetul aplicației: tonuri de referință și redare WAV. Acest lucru nu dezactivează microfonul. |
| 15 | Glisor de volum | Schimbați cât de tare redă aplicația sunetul. Plasați cursorul pentru a vedea procentul. Activați mai întâi sunetul dacă glisorul este dezactivat. |
| 16 | Simbolul valului | Deschideți sau închideți generatorul de semnal descris mai jos. |
| 17 | Fulg de nea | Țineți fiecare citire stabilă până când nota se termină. Faceți clic din nou pentru a dezactiva acest lucru. |
| 18 | ureche | Învață din nou zgomotul de fundal al camerei. Stai liniștit aproximativ patru secunde. Disponibil în timp ce microfonul funcționează și nu învață deja. |
| 19 | Acordaj | Reveniți la ecranul de reglare. |
| 20 | Setări | Deschideți setările descrise mai jos. |
| 21 | Ajutor | Afișați instrucțiunile încorporate și comenzile rapide de la tastatură. Închideți cu **X**. |
| 22 | Despre | Afișați versiunea, ghidul de utilizare offline, politica de confidențialitate și licența. Utilizați linkul de e-mail pentru a contacta asistența tehnică sau Ko-fi pentru a face o donație. Închideți cu **X**. |

## Setări

Modificările se salvează automat. Faceți clic pe **Acordaj** pentru a reveni.

[![Cele patru grupuri de setări mărite: microfon, detecție, citiri și aspect](../../assets/screenshots/usage-settings-ro.png)](../../assets/screenshots/usage-settings-ro.png)

| grup | Control | Înțeles |
|---|---|---|
| A - Microfon | Dispozitiv de introducere + săgeată de reîmprospătare | Alegeți microfonul; reîmprospătați lista după ce ați conectat una. Opriți reglarea înainte de a o schimba. |
| A | Zumzet la rețea: Niciunul / 50 Hz / 60 Hz | Lăsați **Niciuna** dacă nu auziți zumzetul de la rețea. Alegeți frecvența potrivită pentru a o filtra. Opriți reglarea înainte de a schimba acest lucru. |
| A | Calibrarea plăcii de sunet: Deschis | Afișați ecranul de calibrare fără a începe o măsurătoare. |
| A | Calibrează / Anulează | Începeți calibrarea sau anulați una care rulează. Textul din apropiere arată starea acestuia. |
| A | Volum de intrare automat | Lăsați aplicația să ajusteze nivelul microfonului în timp ce măsoară, dacă dispozitivul îl acceptă. |
| B - Detectare | Rapidă / Echilibrată / Stabilă | **Rapidă** urmează rapid modificările, dar poate alege nota greșită. **Echilibrată** este o setare de mijloc. **Stabilă** modifică notele mai lent. |
| B | Transpune: minus / plus | Setați câte semitonuri sună instrumentul deasupra numelor notei sale, de la 0 la 11. Folosit în modul Single note. Lăsați 0 pentru un instrument netranspus. |
| B | Actualizează continuu valoarea notei selectate manual | Afișează actualizările înainte ca nota aleasă manual să se blocheze. |
| B | Blochează frecvența de referință A4 | Preveniți modificările la câmpul A4 de pe ecranul de reglare. |
| C - Măsurători | Toleranțe: Reed / Beat | Introduceți câtă abatere acceptați. Un număr mai mic înseamnă o judecată mai strictă. Aceste setări nu schimbă sunetul. |
| C | Unitate de abatere: Unități / Centi | Alegeți modul în care este afișată abaterea lamelă. O unitate este 0,06% din frecvența notei; un cent este o sutime de semiton. |
| C | Unitatea frecvenței bătăilor | Alegeți **Hz** pentru a citi frecvența bătăilor în herți. Celălalt buton arată unitatea selectată pentru abaterea lamelă. |
| C | Denumirea notelor | Alegeți nume internaționale B, germană **H**, Do Re Mi sau poloneză C Cis D... H. |
| D - Aspect | Tema: Sistem / Lumină / Întuneric | Urmați tema desktopului sau alegeți un ecran deschis sau întunecat. |
| D | Accent: Desktop / Personalizat | Urmați culoarea desktopului sau alegeți-o pe a dvs. Sub **Personalizată**, faceți clic pe pătratul de culoare pentru a deschide selectorul. Alegeți o culoare → **Acceptă**. **Anulează** sau **X** renunță la alegere. |
| D | Selector de culoare | Faceți clic pe un pătrat prestabilit, introduceți un cod de culoare în #rrggbb sau trageți **Nuanță** (culoare), **Saturație** (intensitatea culorii) și **Luminozitate** (luminozitate). Pătratul de previzualizare arată alegerea dvs. **Acceptă** îl aplică; Anulează / X îl elimină. |
| D | Limbă | Alegeți limba de afișare din listă. |
| D | Minimizează în zona de notificare la închidere | Închiderea ferestrei lasă aplicația rulată lângă ceasul de pe desktop. Faceți clic pe pictograma tavă pentru ao ascunde/afișa; meniul tavă are **Afișează** și **Ieșire**. |

## Generator de semnal

Faceți clic pe butonul 16 din bara de instrumente pentru ao deschide. Redă un sunet de referință pentru comparație după ureche. Faceți clic din nou pe 16 pentru a reveni la citiri.

[![Generator de semnal cu cele șase grupuri de comenzi marcate](../../assets/screenshots/usage-signal-ro.png)](../../assets/screenshots/usage-signal-ro.png)

| Nu. | Control | Ce face |
|---|---|---|
| 1 | Săgeți stânga/dreapta și notă | Alegeți o notă mai mică sau mai mare. Nota și frecvențele de sub ea arată ce se va reda. Antetul arată referința A4. |
| 2 | Minus / număr / plus | Setați offset-ul fiecărui ton în cenți. Minus o scade cu un cent; plus o ridică. De asemenea, puteți introduce numărul și apăsați Enter. Interval: de la -100 la +100. **Esc** anulează tastarea. |
| 3 | X lângă un ton | Eliminați acel ton. Ultimul ton nu poate fi eliminat. |
| 4 | Adaugă o voce | Adăugați un alt sunet, până la patru împreună. Fiecare primește propria compensație. |
| 5 | Sinusoidă / Timbru de ancie | **Sinusoidă** redă un ton pur. **Timbru de ancie** adaugă tonuri pentru a imita o trestie. |
| 6 | Redă / Oprește | Porniți sau opriți sunetul de referință. Fără nicio notă aleasă, Play așteaptă prima notă detectată. În timp ce sunetul sună, măsurarea microfonului se întrerupe. |

Difuzorul superior și glisorul de volum controlează și acest sunet. Cardul **Intrare** rămâne deasupra generatorului.

## Înregistrări WAV

Meniul Microfon 2 → **Analizează înregistrarea…** → selectați un fișier WAV → **Deschide**. **Anulează** lasă intrarea curentă neschimbată. Cardul de fișiere înlocuiește **Intrare**.

[![Butoanele de redare WAV și forma de undă cu comenzi numerotate](../../assets/screenshots/usage-file-ro.png)](../../assets/screenshots/usage-file-ro.png)

| Nu. | Control | Ce face |
|---|---|---|
| 1 | Redă / Pauză | Redați și măsurați înregistrarea; pauză la poziția curentă. |
| 2 | Oprește | Opriți și reveniți la începutul părții selectate. |
| 3 | Sari pentru a incepe | Salt la începutul părții selectate. |
| 4 | Sari la final | Sari la final. |
| 5 | Buclă | Repetați partea selectată sau întregul fișier dacă nu este selectat nimic. |
| 6 | Lupa minus | Micșorați pentru a vedea mai mult din înregistrare. |
| 7 | Lupa plus | Măriți pentru a vedea o parte mai mică în detaliu. |
| 8 | Extinde săgețile | Arată întreaga înregistrare. |
| 9 | Ștergeți selecția | Selectați din nou întreaga înregistrare. |
| A | Forma de undă și linia timpului | Faceți clic pentru a muta poziția de redare. Trageți peste forma de undă pentru a selecta o parte. Trageți capul de redare sau linia temporală pentru a vă deplasa prin sunet. Rotița mouse-ului mărește; Shift + rotiță mută vizualizarea în lateral. |
| B | Bandă de prezentare de jos | Faceți clic sau trageți pentru a muta fereastra vizibilă prin înregistrare. |
| - | Numele fișierului și contorul de timp | Antetul arată numele fișierului, poziția curentă și durata totală. |

Utilizați difuzorul superior și glisorul de volum pentru redarea sunetului. Într-o fereastră mică, controalele suplimentare ale fișierului se află sub butonul de reglare. Pentru a reveni la acordul live: opriți redarea → meniul microfon → alegeți microfonul → **Pornește**.

## Calibrarea plăcii de sunet

Deschideți butonul de ceas 3 sau Setări → Calibrare placă de sunet → Deschidere. Corectează sincronizarea plăcii de sunet, separat pentru fiecare microfon. Nu trebuie redată nicio notă.

[![Etape de calibrare, stare, măsurători și butoane de acțiune](../../assets/screenshots/usage-calibration-ro.png)](../../assets/screenshots/usage-calibration-ro.png)

| Nu. | Zona sau control | Ce înseamnă |
|---|---|---|
| 1 | Încălzire → Măsurare → Terminat | Etapa actuală. În timpul măsurării, apare un indicator de progres. |
| 2 | Stare și rezultat | Spune dacă calibrarea lipsește, rulează, reușește sau nu este de încredere. Urmați mesajul dacă vă solicită să reîncercați. |
| 3 | Cifrele de ceas și graficul | Clock offset: eroare de sincronizare măsurată. Stabilitate: cât de mult variază. Frecvența de eșantionare: mostre audio pe secundă. S-a scurs: timp petrecut. Abandonări: lipsesc blocuri audio. Acestea sunt citiri, nu setări. |
| 4 | Înapoi / Anulează | Reveniți la ecranul anterior; în timpul măsurării, acest buton anulează calibrarea. |
| 5 | Calibrează / Recalibrează | Începeți o măsurătoare sau repetați-o. Așteptați până se termină, de obicei aproximativ un minut. |

La prima pornire, **Calibrează acum** se deschide și începe acest proces. **Continuă fără corecție** începe reglarea fără acea corecție. După calibrare, reveniți la Tune și apăsați Start.

## Tastatură și ferestre mici

| Unde | Chei | Acțiune |
|---|---|---|
| Ecranele principale | 1 / 2 | Tune / Setări. Aceste taste nu selectează numărul de lamele. |
| Tuner | A | Comutați selecția automată/manuală a notei. |
| Notă fixată | Stânga/Dreapta sau virgulă/punct | Nota anterioară/următoare. |
| Tuner | **H**; **Space** cu intrare pentru microfon | Comutați apăsat. |
| Generator de semnal | **Space**; Stânga/Dreapta; Jos / Sus | Redare/oprire; schimbați un semiton; schimba o octava. |
| Fișier WAV | **Space**, **Home** / **End**, **L**, **M** | Redare/pauză, început/sfârșit selectat, buclă, sunet. |
| Fișier WAV | +/-, **F**, **S** | Măriți/micșorați, potriviți întregul fișier, potriviți partea selectată. |

Comenzile rapide nu preiau controlul în timp ce introduceți un câmp sau utilizați un dialog deschis. Într-o fereastră mică, utilizați filele Intrare/Note/Spectru, meniul de control suplimentar al barei de instrumente și săgețile de lângă cardurile cu rezultate.

## Dacă nu apare nimic

Opriți → verificați microfonul → Start. Stai liniștit în timp ce aplicația învață zgomotul camerei, apoi ține o notă în mod constant. **Semnal prea slab** înseamnă că nu poate auzi suficient sunet. **Semnal nesigur** înseamnă că intrarea nu este de încredere. Un control gri devine adesea disponibil după oprire, schimbarea modului sau selectarea unei note; plasați cursorul peste el pentru motiv.

Dacă se deschide o fereastră de raport de eroare, mesajul și detaliile descriu eșecul. Butoanele sale disponibile sunt:

| Buton | Acțiune |
|---|---|
| Copiază raportul / Salvează raportul | Copiați raportul sau salvați-l într-un fișier. |
| Raport prin e-mail / Afișați fișierul jurnal | Deschideți aplicația de e-mail cu raportul sau deschideți fișierul jurnal. |
| Așteptați / Închideți și raportați | Acordați mai mult timp unei aplicații care nu răspunde sau închideți-o și pregătiți-i raportul. |
| Închide / Repornește | Închideți fereastra de raport sau încercați să porniți din nou aplicația. |
