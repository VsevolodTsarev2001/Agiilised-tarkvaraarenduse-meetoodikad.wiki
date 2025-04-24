# Kanban-meetodi Rakendamine TrackFlow Logistics Projektis

---

## 1. Teoreetiline Taust

### Kanban'i Tähendus ja Põhimõtted

**Kanban** (jaapani keeles *Kan* – "nähtav", *Ban* – "kaart" või "tahvel") on visuaalne töövoohaldamise meetod, mis võimaldab jälgida töö edenemist ning hallata ressursse ja töökoormust optimaalselt. Kanban aitab vähendada raiskamist, parandada läbipaistvust ning hoida tööd liikumas ilma katkestusteta.

Algupäraselt pärineb Kanban Toyota tootmissüsteemist (1940ndad), kus seda kasutati komponentide tellimuste ajastamiseks "just-in-time" printsiibi alusel. Tänapäeval kasutatakse Kanban'it laialdaselt tarkvaraarenduses, teenusehalduses, turunduses ja logistikasektoris.

Kanban pole ainult tööriist – see on **mõtteviis**, mis keskendub järk-järgulisele parendamisele, meeskonna autonoomiale ja kliendile väärtuse loomisele. 

Lisaks sobib Kanban hästi keerulistesse ja kiiresti muutuvatesse keskkondadesse, kus prioriteedid võivad vahetuda päeva jooksul. Selle paindlikkus ja läbipaistvus loovad eelduse hästi juhitud ja efektiivseks meeskonnatööks.

#### Kanban’i põhieesmärgid:
- Läbipaistvuse suurendamine tööprotsessis
- Efektiivse töövoo saavutamine
- Ülekoormuse vähendamine läbi WIP-limiitide
- Pidev täiustamine
- Klientide vajaduste täitmine lühima ajaga ja kõrgeima kvaliteediga

#### Kanban’i väärtused:
1. **Läbipaistvus**
2. **Tasakaal**
3. **Koostöö**
4. **Kliendikesksus**
5. **Voog**
6. **Juhtkond**
7. **Mõistmine**
8. **Nõusolek**
9. **Lugupidamine**

### Kanban’i Põhiprintsiibid

1. **Visualiseerimine**
2. **WIP-limiidid (Work In Progress)**
3. **Töövoo mõõtmine ja optimeerimine**
4. **Jätkuv täiustamine**
5. **Reageerimisvõime suurendamine**

### Kanban-tahvli Elementide Selgitus

- **Veerud**
- **Kaardid**
- **WIP-limiidid**

### Definition of Done (DoD)

- Töökorras ja testitud kood
- Dokumentatsioon olemas
- Kliendi või Product Owneri kinnitusega
- Vastavuses kvaliteedistandarditega
- Integreeritud süsteemi
- Läbinud kontrolli

---

## 2. Scrum vs Kanban – Võrdlus

| Aspekt               | Scrum                            | Kanban                           |
|----------------------|----------------------------------|-----------------------------------|
| **Struktuur**         | Range raamistik, rollid ja sprint | Paindlik töövoohaldus             |
| **Sprintid**          | Jah (nt 2 nädalat)                | Ei, töö toimub pidevalt           |
| **Rollid**            | Scrum Master, PO, tiim           | Pole ametlikke rolle              |
| **Muutused**          | Pole soovitatavad sprindi keskel | Lubatud igal hetkel               |
| **Planeerimine**      | Story Points, sprint planning    | Tööaeg, jooksvalt prioriseerimine |
| **Fookus**            | Sprinti tulemused                | Pidev töövoo parendamine          |
| **Tööriistad**        | Jira, Scrum Board                | Trello, Kanban Board              |

---

## 3. Rakendamine Praktikas – TrackFlow Logistics

### Ettevõtte Kirjeldus

**TrackFlow Logistics** tegeleb rahvusvahelise veoga Euroopas, omades 150 veokit ja 10 logistikakeskust. Ettevõtte eesmärk on pakkuda reaalajas jälgitavust, optimeeritud marsruute ja keskkonnasäästlikke lahendusi.

### Projekti Eesmärk

Luua süsteem, mis võimaldab:
- Reaalajas jälgida veokeid GPS-i abil
- Arvutada marsruute liiklusolude ja ilmaga arvestades
- Anda dispetšeritele hoiatavaid teavitusi
- Kliendile kuvada saadetise olekut ja ETA

### Trello Tahvli Struktuur

- **Backlog**
- **To Do**
- **In Progress** (WIP-limiit: 3)
- **Done**

### Ülesannete Näited ja Hindamine

| Ülesanne                      | Kirjeldus                                              | Aeg (h) | DoD Kriteeriumid                                                                 |
|------------------------------|----------------------------------------------------------|---------|----------------------------------------------------------------------------------|
| **GPS-andmete kogumine**     | Asukoha salvestamine ja serverisse saatmine             | 8       | HTTPS, logimine, testitud 3 stsenaariumiga                                       |
| **Marsruudi optimeerimine**  | Optimaalne tee arvutamine reaalajas                     | 16      | ETA täpne, testitud 5 juhuga                                                     |
| **Teavitussüsteem**          | Märguanne kõrvalekaldest marsruudilt                    | 10      | Alla 10s viivitus, sisaldab ID ja asukohta                                       |
| **Kliendiportaal**           | Kuvab saadetise olekut ja ETA                           | 12      | Staatuste vahetus, ETA nähtav, testitud 3 kliendikasutusega                     |

### Definition of Done Rakendamine

Ülesanded märgitakse „Done“, kui:
- Kood töötab ja on testitud
- Dokumentatsioon lisatud
- Lahendus on integreeritud
- Kinnitused saadud
- Läbinud Code Review

---

## 4. Kokkuvõte

Kanban osutus sobivaimaks meetodiks TrackFlow projektile, kus on vaja pidevat kohanemisvõimet, nähtavust ja paindlikkust.

✅ **Paindlikkus** – ülesandeid saab lisada jooksvalt  
✅ **Läbipaistvus** – kõik näevad töö seisu  
✅ **WIP-limiidid** – väldivad ülekoormust ja parendavad fookust  
✅ **Definition of Done** – tagab töö kvaliteedi ja süsteemi terviklikkuse

Kanban võimaldas meeskonnal töötada voogrežiimis, hoides fookust kõige olulisemal – **väärtuse loomisel kliendile**.
