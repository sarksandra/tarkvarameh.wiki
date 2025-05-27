# Crystal-meetodi sobivus projektile

## Crystal-meetodi sobivus

Crystal võib sellele projektile sobida, aga see sõltub mitmest tegurist:

- **Tiimi suurus**: tiimis on 10 inimest, aktiivseid arendajaid ja disainereid umbes 6. See sobib Crystal Clear’i väikese meeskonna (kuni 8 inimest) raamidesse.
- **Kaugtöö**: Crystal rõhub tihedale koostööle ja suhtlusele, kuid ei anna täpseid juhiseid distantsilt töötamiseks. Tuleb luua tugevad kommunikatsioonimehhanismid (nt igapäevased stand-up’id, aktiivne Slack/Teams, selged failihalduse reeglid).
- **Kliendisuhtlus**: klient on saadaval vaid kord nädalas. Crystal eelistab tihedat tagasisidet, seega on vaja kohtumised hoolikalt ette valmistada ja maksimaalselt ära kasutada.
- **Praktikandid**: neil puudub kogemus, mistõttu vajavad nad lisatoetust (paarisprogrammeerimine, mentorlus).

Kokkuvõttes: Crystal võiks sobida, kuid tuleb luua lisastruktuurid – tugev kommunikatsioon, läbimõeldud kliendisuhtlus ja praktikantide toetus. Samas tasub kaaluda ka muid agiilseid lähenemisi (nt Scrum või hübriidvariant), mis sobivad paremini vähemkogenud tiimidele.

## Millist Crystal “värvi” valida?

Sellises olukorras oleks mõistlik valida **Crystal Yellow**:

- Tiimi suurus ja projekti keerukus on suurem kui Crystal Clear’i raamid.
- Praktikantide kaasamine ja rollide mitmekesisus vajavad rohkem organiseeritust.
- Kaugtöö vajab tugevamat raamistikku ja selgemaid kokkuleppeid.

## Crystal-elementide kohandamine

### Osmootne kommunikatsioon

- Slack või Teams aktiivseks infovahetuseks.
- Kanban-tahvel (nt Trello, Jira) tööülesannete nähtavaks tegemiseks.
- Igapäevased stand-up’id ja paarisprogrammeerimine, et infot vabamalt liigutada.

### Isiklik turvalisus

- Kujundada avatud ja toetav keskkond, kus on ok küsimusi küsida ja vigu tunnistada.
- Praktikantidele määrata mentorid.
- Iganädalased retro-arutelud, et hoida meeskonnavaimu ja lahendada probleeme.

### Iteratiivne arendus ja ajaraamid

- 4-kuuline projekt jagada 4–5 iteratsiooniks (~3 nädalat igaüks).
- Iga iteratsioon lõppeb demo ja ülevaatega, millele järgneb tagasiside ja järgmise etapi planeerimine.

### Kliendi kaasamine

- Kord nädalas kindel kohtumisaeg ja ettevalmistatud agenda.
- Regulaarsete progressiraportite saatmine.
- Demod iga kahe nädala järel.
- Kasutada tööriistu nagu Miro või Confluence, et klient saaks ise arendust jälgida.

### Pidev õppimine (praktikandid)

- Praktikantidele kindlad mentorid.
- Igapäevased või iganädalased teadmiste jagamise sessioonid.
- Paarisprogrammeerimine ja koodirevüüd.
- Sprintide lõpus arutelu: mida igaüks uut õppis.

## Kolm suurimat riski ja lahendused

1. **Kommunikatsioonikatkestused kaugtöös**
   - Lahendus: igapäevased suhtlusajad (stand-up’id), videokõned, läbipaistvad tööprotsessid.

2. **Rollide ja vastutuste ebakindlus**
   - Lahendus: määrata projekti alguses selged rollid ja dokumenteerida need, praktikantidele määrata mentorid.

3. **Praktikantide aeglane kohanemine**
   - Lahendus: struktureeritud sisseelamisprogramm, väiksemate ülesannete andmine, mentorlus, regulaarne tagasiside.

## Ajakava ja iteratsioonid

| Iteratsioon         | Eesmärk                                                                      |
|---------------------|-----------------------------------------------------------------------------|
| **1. iteratsioon**  | Põhiarhitektuuri ja tehnilise platvormi valik, MVP põhifunktsioonide prototüüpimine, sisemine tagasiside. |
| **2. iteratsioon**  | Õppematerjalide jagamise ja jälgimise funktsioonid, UI täiendamine, kliendi tagasiside.                   |
| **3. iteratsioon**  | MVP täiustamine ja testimine, praktikantide suurem kaasamine.                                                 |
| **4. iteratsioon**  | Viimistlus, vigade parandused, lõplikud demo-esitlused kliendile.                                             |

Iga iteratsiooni lõpus: ülevaatus ja tagasiside kogumine.

## Tööjaotus ja rollid

| Roll            | Ülesanded                                            | Crystal’i tugi                  | Märkused                                  |
|-----------------|------------------------------------------------------|---------------------------------|------------------------------------------|
| Projektijuht    | Planeerimine, kliendisuhtlus, riskijuhtimine         | Suhtlus, isiklik turvalisus     | Info liikumise tagamine                  |
| Disainer        | UI/UX kujundamine                                    | Osmootne kommunikatsioon        | Koostöö arendajatega ja kliendiga        |
| Arendaja        | Funktsioonide loomine, integratsioon                 | Iteratiivne arendus             | Sprintides ja demo’del osalemine         |
| Testija         | Testide koostamine, vigade parandused                | Tagasiside, kvaliteedi tagamine | Kvaliteedi tagamine                      |