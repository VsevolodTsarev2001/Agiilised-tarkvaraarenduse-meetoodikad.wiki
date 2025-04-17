# Iteratiivne mudel / Inkrementaalne mudel

## 1. Iteratiivne mudel

### 🧾 Definitsioon oma sõnadega
Iteratiivne mudel on tarkvaraarenduse lähenemisviis, kus süsteemi arendatakse samm-sammult korduvate tsüklite (iteratsioonide) kaudu. Iga tsükkel hõlmab planeerimist, disaini, arendust ja testimist ning tagasiside abil täiustatakse järgmisi versioone.

### 📌 Peamised omadused
- Iga iteratsioon täiendab eelmist – parandused ja muudatused.
- Võimaldab varakult tuvastada nõrkusi disainis või nõuetes.
- Keskendub tarkvara arendamisele prototüüpide kaudu.
- Varasemate tsüklite tagasiside mõjutab järgmisi etappe.
- Kõiki funktsioone ei arendata korraga – keskendutakse olemasoleva täiustamisele.

### 💡 Iteratsiooni näide
Näide: mobiilirakendus ilmateate kuvamiseks.
- **Iteratsioon 1**: Põhi kasutajaliides + asukoha tuvastus.
- **Iteratsioon 2**: Lisatakse hetke ilm.
- **Iteratsioon 3**: Lisatakse prognoos + hoiatused.

Iga samm täiustab eelmist versiooni kasutajate tagasiside alusel.

### 🧭 Skeem
```[Planeeri] → [Disaini] → [Arenda] → [Testi] → [Hinda]```
                     ```↑                         ↓```
                     ```← ← ← ← ← ← ← ← ← ← ← ← ← ← ←```


### ✅ Eelised
- **Varajane testimine ja tagasiside** – aitab parandada kvaliteeti.
- **Paindlik muudatuste osas** – sobib muutuvatele nõuetele.
- **Parem riskijuhtimine** – vead leitakse varem.

### ❌ Puudused
- **Rohkem ressursse kulub** – rohkem tsükleid tähendab rohkem aega ja kulusid.
- **Ulatus võib hajuda** – pidevad muudatused võivad segada projekti fookust.

---

## 2. Inkrementaalne mudel

### 🧾 Definitsioon oma sõnadega
Inkrementaalne mudel on meetod, kus tarkvara arendatakse ja tarnitakse osade (inkrementide) kaupa. Iga inkrement lisab süsteemile uue funktsionaalsuse, kuni kogu süsteem on valmis.

### 📌 Peamised etapid
1. **Nõuete kogumine**
2. **Süsteemi disain**
3. **Inkrementaalne arendus**
4. **Integreerimine ja testimine**
5. **Lõplik juurutus**

Iga uus inkrement läbib need sammud uuesti.

### 💡 Inkrementide näide
Näide: e-poe platvormi loomine.
- **Inkrement 1**: Kasutaja registreerimine ja sisselogimine.
- **Inkrement 2**: Toodete sirvimine.
- **Inkrement 3**: Ostukorv.
- **Inkrement 4**: Makse integreerimine.

### 🧭 Skeem

Inkrement 1 ───> [Sisselogimissüsteem]
Inkrement 2 ───> [Toodete sirvimine]
Inkrement 3 ───> [Ostukorv]
Inkrement 4 ───> [Makse süsteem]


### ✅ Eelised
- **Varajane tarnimine** – osa süsteemist on kiiresti kasutatav.
- **Parem ressursside juhtimine** – väiksemad arendusüksused.
- **Riskide vähendamine** – olulised osad tehakse valmis esimesena.
- **Kasutajate kaasatus** – saab osalist süsteemi varakult testida.

### ❌ Puudused
- **Nõuab tugevat planeerimist** – eriti arhitektuuri osas.
- **Integreerimise probleemid** – hilisemad osad võivad olla vastuolus varasematega.
- **Terviktestimine hilineb** – kogu süsteemi funktsioonide koosmõju selgub alles lõpus.

---

## 3. Iteratiivne vs Inkrementaalne – Võrdlustabel

| Tunnus                         | Iteratiivne mudel                      | Inkrementaalne mudel                    |
|-------------------------------|----------------------------------------|-----------------------------------------|
| **Lähenemine**                | Tsükliline täiustamine                 | Samm-sammuline kasv                     |
| **Tagasiside sagedus**        | Iga iteratsiooni järel                 | Iga funktsionaalse inkremendi järel     |
| **Projekti sobivus**          | Paindlikud või muutuvad nõuded         | Hästi määratletud ja jagatud süsteemid  |
| **Riskijuhtimine**            | Katsetamine ja tagasiside igas tsüklis | Riskide hajutamine osa-kaupa tarnimisega |
| **Funktsionaalsuse järjekord**| Olemasoleva täiustamine                | Uute funktsioonide järjestikune lisamine |

---

## 🏁 Kumb on parem?

> See sõltub projektist.

- Kasuta **iteratiivset mudelit**, kui nõuded pole veel selged või projekt vajab sagedast tagasisidet – näiteks kasutajaliidesed, startupid.
- Kasuta **inkrementaalset mudelit**, kui süsteem on hästi planeeritud ja koosneb selgetest osadest – näiteks API-d või infosüsteemid.

💬 _Isiklikult eelistan **inkrementaalset mudelit** paljudele pärisprojektidele, kuna see võimaldab kiiremat väärtuse pakkumist ja hoiab arenduse modulaarse ja hallatavavana._
