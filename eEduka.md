# eEduka
## Projekri Kirjeldus
**Projektinimi**: eEduka<br>
Tegemist on uue haridusrakendusega, mis aitab gümnaasiumide õpetajatel planeerida tunde, jagada õppematerjale ja jälgida õpilaste arengut. Rakendus peab töötama nii mobiilis kui veebis.

## Kas Crystal-meetod sobib sellele projektile?

Ma arvan, et Crystal-meetod *võib* sobida sellele projektile, aga see sõltub päris mitmest asjaolust. Esiteks – tiimi suurus on 10 inimest, kuid kui vaadata reaalselt neid, kes aktiivselt arendavad ja disainivad, siis neid on umbes 6. See sobib üsna hästi Crystal Clear'i profiiliga, mis ongi mõeldud väikestele meeskondadele (kuni 8 inimest). Nii et selles mõttes võiks see töötada.

Aga see, et kogu projekt tehakse kaugtööna, muudab olukorra keerulisemaks. Crystal eeldab küll palju suhtlust ja koostööd, aga ta ei kirjelda väga täpselt, *kuidas* seda teha, eriti kui inimesed ei tööta ühes ruumis. Me peaksime siis ise looma väga hea kommunikatsioonistruktuuri – näiteks igapäevased stand-up'id, Slacki/Teamsi aktiivne kasutus, selged failihalduse ja dokumentatsiooni reeglid jne.

Lisaks on üks suur miinus see, et klient saab kohtuda ainult kord nädalas. Crystal aga eeldab pigem tihedat ja vahetut suhtlust kliendiga. See tähendab, et me peame oma töö väga hästi organiseerima ja arvestama sellega, et tagasisidet tuleb harva – ehk siis kõik peab olema juba esimesest korrast hästi läbi mõeldud ja selgelt esitletud.

Teine asi on praktikandid. Kuna neil pole kogemust, siis nad vajavad kindlasti rohkem juhendamist. Crystal ei paku väga tugevat raamistikku praktikantide toetamiseks – seda peaks meeskond ise juurde looma, näiteks läbi paarisprogrammeerimise või regulaarse mentorluse.

Kokkuvõttes ma arvan, et Crystal võiks sobida, aga ainult siis, kui me teadlikult loome lisastruktuure – tugeva suhtluskorra, kliendi kaasamise strateegia ja praktikantide toetussüsteemi. Samas võib olla mõistlik kaaluda ka mõne teise agiilse metoodika, näiteks Scrum’i või selle hübriidvariandi, kasutamist. Crystal töötab hästi siis, kui meeskond on iseorganiseeruv ja kogenud – meil on aga mõned vähemkogenud liikmed ja piiratud kliendisuhtlus, mis vajab natuke rohkem raamistikku.

## Millist Crystal “värvi” varianti kasutaksid ja miks?
Sellise meeskonna ja projekti puhul kasutaksin kõige tõenäolisemalt Crystal Yellow varianti. Kuigi ka Crystal Clear võiks esmapilgul tunduda sobiv, on siin mõned põhjused, miks Yellow oleks realistlikum valik:
* Tiimi suurus
* Projekti keerukus
* Praktikandid ja mitmekesisus rollides
* Kaugkoostöö

## Kuidas kohandaksid järgmisi Crystal-elemente sellele olukorrale?
### Osmootne kommunikatsioon
Crystal-metoodikas tähendab osmootne kommunikatsioon loomulikku ja pidevat info liikumist inimeste vahel – justkui "õhust" kuuldes, mida teised teevad. Kaugtöö puhul sellist füüsilist keskkonda ei ole, seega tuleb seda saavutada digivahenditega. Selleks võiks kasutada pidevalt avatud suhtluskanaleid nagu Slack või Microsoft Teams, kus igal arendustiimi liikmel on nähtav, millega keegi tegeleb. Oluline on hoida töö läbipaistvana – näiteks kasutades Kanban-tahvlit (nt Trello või Jira) ja jagades regulaarselt lühikesi tööarutelusid. Soovitav oleks ka vähemalt üks igapäevane 15–30-minutiline stand-up, kus igaüks räägib, mida ta teeb ja kas on mingeid takistusi. Lisaks võiks mõelda paarisprogrammeerimise või töögruppide peale, et teadmised liiguksid vabamalt.
### Isiklik turvalisus
Isiklik turvalisus tähendab, et tiimiliikmed tunnevad end emotsionaalselt turvaliselt, et jagada oma ideid, muresid ja ka vigu. Selleks tuleks teadlikult kujundada toetav meeskonnakultuur. Näiteks võiks projektijuht (või keegi teine eestvedaja) seada tooniks, et küsimuste küsimine ja kahtluste jagamine on normaalne ning oodatud. Kord nädalas võiks toimuda mitteformaalne “retro” või lihtsalt vabamas vormis arutelu, kus räägitakse, mis töötab ja mis mitte – ilma süüdistuseta. Praktikantide puhul on eriti tähtis, et neil oleks kindel inimene, kelle poole nad saavad alati pöörduda, nt mentor. Samuti aitab isiklikku turvalisust kasvatada see, kui kõik tiimiliikmed jagavad aeg-ajalt oma töö edenemist ja ka raskusi – see normaliseerib probleeme kui loomulikku osa arendusest.
### Iteratiivne arendus ja ajaraamid (timeboxing)
Projekt kestab 4 kuud, seega oleks mõistlik planeerida see 4–5 iteratsiooniks. Iga iteratsioon võiks olla 3 nädalat pikk, et jääks piisavalt aega nii arenduseks, testimiseks kui ka tagasisideks. Esimene iteratsioon võiks keskenduda arhitektuuri ja põhifunktsioonide vundamendi loomisele, järgmised juba konkreetsete moodulite või kasutajateekondade arendamisele. Iga iteratsioon peaks lõppema demo või ülevaatega (näiteks kliendi või tiimi jaoks), mille järel tehakse väike retrogatiiv ja planeeritakse järgmine tsükkel. Timeboxing aitab hoida fookust, välistada lõputut “täiustamist” ja tagab, et 4 kuu lõpus on tõesti olemas töötav MVP.
### Kliendi kaasamine
Kuna klient saab kohtuda ainult kord nädalas, tuleb see aeg maksimaalselt hästi ära kasutada. Kõigepealt tuleb juba esimesel kohtumisel kokkuleppida, kuidas see koostöö välja näeb – näiteks et iganädalane kohtumine on kindlal ajal ja alati kindla agendaga. Et klient oleks pidevalt informeeritud, võiks talle saata kord nädalas ka lühikese kokkuvõtte edenemisest – mida tehti, mis on järgmine samm, ja mis vajab otsustamist. Demod tuleks planeerida vähemalt iga kahe nädala järel, isegi kui need on lühikesed. Samuti võib kasutada mõnd tööriista (nt Miro, Figma või Confluence), kuhu kliendil on alati ligipääs, et ta saaks soovi korral ise jälgida arenduse kulgu ja jätta kommentaare. Nii saab kliendi vähest aega targalt kompenseerida läbipaistvuse ja hästi korraldatud suhtlusega.
### Pidev õppimine meeskonnas (nt praktikandid)
Praktikantide olemasolu tähendab, et meeskonnas peab olema süsteemne ja toetav õppimiskultuur. Esmalt tuleks igale praktikandile määrata mentor – keegi, kellelt nad saavad igapäevaselt tuge ja kes aitab neil arenduskeskkonda, tööriistu ja töövoogu tundma õppida. Lisaks võiks planeerida korrapärased õppetunnid (nt kord nädalas 30 minutit), kus keegi tiimist jagab oma kogemust mõne tööriista, arenduspraktika või UX-põhimõtte kohta. Samuti toimib hästi “varjutamine” (shadowing), kus praktikant jälgib mõnda kogenumat arendajat paarisprogrammeerimise või koodiülevaatuste käigus. On oluline, et õppimine ei jääks kõrvaltegevuseks, vaid oleks teadlik osa projektist – näiteks võiks iga sprint lõppeda küsimusega: "Mida uut keegi selle jooksul õppis?" See toetab ka tiimi kui terviku kasvu.
## Millised on 3 suurimat riski Crystal’i rakendamisel selles kontekstis ja kuidas neid vähendada?
### 1.Kommunikatsioonikatkestus kaugtöös
**Risk:** Kuna kogu meeskond töötab distantsilt ja Crystal rõhtab tihedat suhtlust,võib info kaduma minna või tekkida arusaamatusi.Kui kommunikatsioon ei ole sujuv, võib põhjustada töökadu, dubleerimist või oluliste detailide jäävadtähelepanuta.

**Lahendus:** Ma määraks kindlad kellaajad millal tiim saab kusagil kokku või siis teecad kõne kusagil veebis ja räägivad enda ideed ära, mis võiks ka muuta.
### 2. Ebakindlus rollides ja vastutustes
**Risk:** Crystal eeldab, et tiimil on selged rollid ja kõik teavad oma vastutust. Kuid praktika näitab, et eriti uute töötajate ja praktikantide puhul võivad rollid segadusse minna, mis vähendab efektiivsust ja tekitab frustratsiooni.

**Lahendus:** Selge rollijaotus juba projekti alguses – näiteks dokumenteerida, kes vastutab millise osa eest (arendus, testimine, disain, kommunikatsioon jne). Praktikantidele määrata mentorid, kes aitavad neid rollide ja töökorraldusega kohaneda. Lisaks võiks regulaarselt (nt igas sprinti ülevaates) kontrollida, kas kõik mõistavad oma ülesandeid ja vajadusel korrigeerida rollide jaotus.
### 3. Praktikantide aeglane sisseelamine ja vähene kogemus
**Risk:** Praktikantide vähene kogemus võib pidurdada arendusprotsessi, tekitada kvaliteediprobleeme ja koormata kogenud töötajaid, kes peavad neid pidevalt juhendama.

**Lahendus:** Luua struktureeritud sisseelamisprogramm, mis sisaldab selgeid juhendeid, koolitusi ja paarisprogrammeerimist. Määrata igale praktikandile püsiv mentor, kes toetab nende igapäevast tööd ja arengut. Lisaks võiks kasutada väiksemaid ja lihtsamaid ülesandeid, mis võimaldavad praktikantidel sammhaaval oskusi arendada, ilma et see mõjutaks kogu projekti edenemist. Regulaarne tagasiside ja julgustamine aitavad praktikante motiveerida ja kiirendada nende õppimist.

## Ajakava ja iteratsioonide plaan
**Iteratsioonide arv ja pikkus:** Kokku 4 iteratsiooni × 3 nädalat = 12 aktiivset nädalat, millele lisandub nädal puhvrit ja paari planeerimise ning tagasiside sessiooni jaoks.

### Iteratsioonide ülesehitus:

**1. iteratsioon:** Fookuses on põhistruktuuri loomine ja tehnilise platvormi valik (veeb ja mobiil). Tähtis on selge arhitektuuri loomine ning MVP põhifunktsioonide (nt tunniplaani koostamine) prototüüpimine. Tagasiside kogutakse sisemeeskonnalt ja projektijuhilt.

**2. iteratsioon:** Arendatakse edasi õppematerjalide jagamise ja õpilaste jälgimise funktsioone. Täiendatakse kasutajaliidest disainerite abiga. Tagasisidet kogutakse ka kliendilt iganädalastel kohtumistel ning tiimi retrospektiivides.

**3. iteratsioon:** MVP funktsioonide täiendamine ja testimine. Praktikandid saavad rohkem vastutust väiksemate ülesannete näol, toetades testimist ja dokumentatsiooni. Tagasiside põhineb kasutajate testidel ja kliendi märkustel.

**4. iteratsioon:** Viimistlus, vigade parandamine ja lõplik kasutajaliidese täiustamine. Valmistatakse ette esitlused ja demo kliendile. Tagasiside kogutakse kliendi kohtumisel ning tiimi lõppretrospektiivis.

**Tagasiside kogumine:** Iganädalased kliendikohtumised on tähtsad, kuigi klient osaleb vaid kord nädalas. Lisaks toimuvad igapäevased lühikesed stand-up’id ja iga iteratsiooni lõpus retrospektiivid, kus meeskond analüüsib oma tööd ja teeb parendusettepanekuid. Lisaks kasutatakse projektihaldustööriistu läbipaistvuse tagamiseks. See tagab pideva õppimise ja kiire reageerimise muutuvatele nõudmistele.

## Tööjaotus ja rollid meeskonnas
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr>
      <th>Roll</th>
      <th>Ülesanded projektis</th>
      <th>Crystal’i põhimõtte tugi</th>
      <th>Märkused</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Projektijuht</td>
      <td>Projekti planeerimine, kliendisuhtlus, riskide juhtimine</td>
      <td>Suhtlus ja isiklik turvalisus</td>
      <td>Tagab, et info liigub ja meeskond toetatud</td>
    </tr>
    <tr>
      <td>Disainer</td>
      <td>Kasutajaliidese kujundamine, kasutajakogemuse parendamine</td>
      <td>Osmootne kommunikatsioon</td>
      <td>Tihe koostöö arendajatega, kliendiga</td>
    </tr>
    <tr>
      <td>Arendaja</td>
      <td>Rakenduse funktsioonide loomine ja integreerimine</td>
      <td>Iteratiivne arendus, timeboxing</td>
      <td>Aktiivne osalemine sprintides ja demo'des</td>
    </tr>
    <tr>
      <td>Testija</td>
      <td>Veaparandus, testide koostamine ja läbiviimine</td>
      <td>Isiklik turvalisus, pidev tagasiside</td>
      <td>Tugev roll kvaliteedi tagamisel</td>
    </tr>
    <tr>
      <td>Praktikant</td>
      <td>Testimine, dokumentatsiooni kirjutamine, väiksed arendusülesanded</td>
      <td>Pidev õppimine, isiklik turvalisus</td>
      <td>Vajab mentorit ja juhendamist</td>
    </tr>
  </tbody>
</table>

## Crystal-põhimõtete realiseerumine sinu projektis
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr>
      <th>Crystal omadus</th>
      <th>Kuidas see ilmneb projektis?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sage tarnimine</td>
      <td>MVP iga 2 nädala tagant testijale ja kliendile</td>
    </tr>
    <tr>
      <td>Isiklik turvalisus</td>
      <td>Arutelud ilma hinnanguteta, retrospektiivid ja avatud tagasiside keskkond</td>
    </tr>
    <tr>
      <td>Osmootne kommunikatsioon</td>
      <td>Igapäevased 15-minutilised videokoosolekud, pidev suhtlus Slackis ja tööde nähtavus Jira/Trellos</td>
    </tr>
    <tr>
      <td>Iteratiivne arendus</td>
      <td>4 iteratsiooni, iga 3 nädalat, mille järel demod ja tagasiside kogumine</td>
    </tr>
    <tr>
      <td>Kliendi kaasamine</td>
      <td>Iganädalased kohtumised kliendiga ja regulaarne eduaruanne e-posti teel</td>
    </tr>
    <tr>
      <td>Pidev õppimine</td>
      <td>Mentorlus praktikantidele, regulaarsed teadmiste jagamise sessioonid ja paarisprogrammeerimine</td>
    </tr>
    <tr>
      <td>Lihtsus</td>
      <td>Fookus MVP-l, vältides üleliigset funktsionaalsust ja keerukust</td>
    </tr>
    <tr>
      <td>Paindlikkus</td>
      <td>Kiire reageerimine kliendi tagasisidele ja vajadusel prioriteetide muutmine iteratsioonide vahel</td>
    </tr>
    <tr>
      <td>Väike ja võimekas meeskond</td>
      <td>10-liikmeline tiim koos selgelt jaotatud rollidega ning praktikantide toetusega</td>
    </tr>
    <tr>
      <td>Väärtusliku töö keskendumine</td>
      <td>Funktsionaalsused, mis toetavad otseselt õpetajate töö hõlbustamist ja õpilaste arengut</td>
    </tr>
  </tbody>
</table>

##  Crystal-meetodi visuaalne skeem
