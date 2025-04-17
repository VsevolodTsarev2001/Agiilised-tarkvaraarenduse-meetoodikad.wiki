# Waterfall mudel

## 🧾 Definitsioon oma sõnadega

**Waterfall mudel** ehk *kose meetod* on **lineaarne ja järjestikune** tarkvaraarenduse metoodika. Arendusprotsess jaguneb fikseeritud etappideks – nõuded, disain, teostus, testimine ja hooldus – ning iga etapp viiakse lõpule enne järgmise alustamist. Kui üks etapp on lõpetatud, **pole tagasipöördumine lubatud**.

See on üks vanimaid ja struktureeritumaid arendusmudeleid ning sobib hästi valdkondadesse, kus on oluline dokumentatsioon, prognoositavus ja kontroll.

### 💡 Eluline näide

Kujuta ette, et ehitad maja:
- Sul on üksikasjalik plaan (nõuded).
- Siis töötatakse välja tehnilised joonised (disain).
- Maja ehitatakse täpselt nende jooniste järgi (teostus).
- Valminud hoone vaadatakse üle (testimine).
- Hiljem võib omanik taotleda hooldust või parandusi (hooldus).

Nagu majaehituses ei muudeta vundamenti pärast katuse paigaldamist, nii on ka Waterfall-mudelis tagasiliikumine keeruline.

---

## 🧱 Waterfall metoodika etapid

### 1. **Nõuded**
- Kõik nõuded kogutakse ja dokumenteeritakse enne disaini või koodi kirjutamist.
- Eesmärk on saada võimalikult täpne ja muutumatu spetsifikatsioon kliendilt.

### 2. **Disain**
- Luuakse süsteemi arhitektuur ja tehniline lahendus.
- Määratletakse kõrgtaseme disain (arhitektuur) ja detailne disain (moodulid, liidesed).

### 3. **Teostus**
- Arendajad kirjutavad koodi vastavalt disainile.
- Töö toimub ühe korraga, püüdes vältida kõrvalekaldeid plaanist.

### 4. **Kinnitamine (testimine)**
- Pärast arendust alustatakse kvaliteedikontrolli.
- Kõik nõuded testitakse ja kinnitatakse, vigu parandatakse vastavalt.

### 5. **Hooldus**
- Pärast süsteemi kasutuselevõttu käsitletakse vigu ja tehakse väiksemaid uuendusi.
- Suured muudatused on keerulised ja kulukad.

---

## ✅ Waterfall meetodi eelised

- **Selge struktuur ja distsipliin** – iga etapp on täpselt määratletud.
- **Hea dokumentatsioon** – sobib hästi auditeerimiseks ja ajaloo säilitamiseks.
- **Lihtne juhtida** – eriti kui eelarve ja tähtaeg on paigas.
- **Prognoositav tulemus** – lõpp-produkt on ette teada.
- **Sobib madala riskiga projektidele** – kui nõuded on kindlad ja stabiilsed.

---

## ❌ Waterfall meetodi piirangud

- **Väga jäik** – muudatused arenduse keskel on keerulised ja kallid.
- **Hiline testimine** – vead leitakse alles projekti lõpus.
- **Töötav tarkvara tuleb alles lõpus** – kliendil pole midagi katsetada enne lõppu.
- **Kõrge risk, kui nõuded on ebatäpsed** – vale algus rikub kogu projekti.
- **Kliendi tagasiside on piiratud** – ei saa protsessi jooksul sisendit anda.

---

## 📌 Millal kasutada Waterfall mudelit?

**Sobib, kui:**
- Nõuded on **selged ja ei muutu**.
- Projekt nõuab **tugevat dokumentatsiooni ja formaalseid protseduure**.
- Meeskond on **suur ja struktureeritud**.
- Töötad **reguleeritud valdkonnas** (nt tervishoid, kaitsetööstus).
- Arendad **riistvaraga seotud tarkvara** või sul on väga fikseeritud protsess.

**Vältida, kui:**
- Klient muudab sageli oma meelt.
- Projekt vajab palju **kasutajate kaasamist või loovust**.
- Tegu on **innovaatiivse või areneva tootega**.

---

## 📊 Võrdlus: Waterfall vs Iteratiivne vs Inkrementaalne

| Tunnus                        | **Waterfall mudel**                         | **Iteratiivne mudel**                            | **Inkrementaalne mudel**                           |
|------------------------------|---------------------------------------------|--------------------------------------------------|----------------------------------------------------|
| **Protsessi kulg**           | Lineaarne, etappide kaupa                   | Tsükliline, korduv täiustamine                   | Samm-sammuline funktsionaalsuse lisamine           |
| **Paindlikkus**              | Madal – muudatused keerulised               | Kõrge – võimalik muuta pärast iga iteratsiooni   | Keskmine – uued osad võivad kohaneda               |
| **Kasutaja tagasiside**      | Lõpus, pärast valmimist                     | Varajane ja korduv                               | Pärast iga inkremendi                              |
| **Varajane tarnimine**       | Ei – kõik valmib korraga lõpus              | Prototüübid või versioonid iga tsükliga          | Jah – iga osa annab midagi kasutatavat             |
| **Riskijuhtimine**           | Kõrge, kui nõuded pole täpsed               | Madalam – vigu leitakse varem                    | Madalam – oluline funktsionaalsus valmib esimesena |
| **Dokumentatsiooni nõue**    | Väga kõrge                                  | Keskmine                                         | Keskmine                                            |
| **Kulude ennustatavus**      | Kõrge, kui ei ole muudatusi                 | Muutuv, sõltuvalt tagasisidest                   | Mõõdukas kontroll                                   |
| **Millal kasutada?**         | Stabiilsed ja reguleeritud projektid        | Loovad, muutuvad või tagasisidepõhised projektid | Hästi määratletud ja modulaarsed süsteemid         |
| **Näited**                   | Pangandussüsteemid, manustarkvara           | Mobiiliäpid, mänguarendus                        | Veebirakendused, SaaS-teenused                     |

---

## 🏁 Kokkuvõte: Kas Waterfall on endiselt asjakohane?

Waterfall **pole aegunud** – see on endiselt levinud seal, kus on vaja täpsust, kontrolli ja ametlikke protsesse. Kuid see **ei sobi hästi muutuvatesse ja paindlikesse projektidesse**, kus nõuded arenevad pidevalt.

💬 *Waterfall sobib hästi siis, kui sa tead täpselt, mida sa ehitad – ja halvasti, kui sa seda ei tea.*


