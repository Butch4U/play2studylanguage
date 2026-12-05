# Play2Study Language — Projekti ja koodibaasi spetsifikatsioon (`GEMINI.md`)

See dokument kirjeldab veebirakenduse **Play2Study Language** (`https://butch4u.github.io/play2studylanguage/`) mängureegleid, keelte loogikat, monetiseerimist ja andmestruktuuri, et tagada kogu rakenduse sujuv töö ja järjepidev arendus.

---

## 1. Rakenduse ülevaade ja arhitektuur
* **Tüüp:** Mänguline keeleõppe veebirakendus (SPA / Progressive Web App), mis töötab staatilise veebilehena (GitHub Pages).
* **Kasutajate haldus:**
  * Registreeritud konto (mängunimi, vanus, e-post, parool, „Jäta mind meelde“).
  * Google'i kontoga sisselogimine.
  * Külalisena mängimine (*Guest Mode* – kohene proovimine ilma registreerimiseta).
* **Visuaalne kohandamine:**
  * 5 tasuta alguslooma avatari + 6 tasulist loomaavatari pakki (3D-mudelid/ikoonid).
  * 13 taustavärvi teemat.
  * Vanusepõhine sisufilter (nt lastele suunatud režiim `🌱 Lastele`).

---

## 2. Sihtkeeled ja keelte sobitamise loogika (Any-to-Any)
Rakendus toetab **23 keelt**, mida kasutaja saab omavahel **vabalt kombineerida igas suunas** (mistahes keel A → mistahes keel B, mitte jäigad keelepaarid).

### 2.1 Toetatud keeled (23 keelt)
1. 🇪🇪 **Eesti keel** (`et`)
2. 🇬🇧 **Inglise keel / English** (`en`)
3. 🇱🇻 **Läti keel / Latviešu** (`lv`)
4. 🇱🇹 **Leedu keel / Lietuvių** (`lt`)
5. 🇪🇸 **Hispaania keel / Español** (`es`)
6. 🇫🇷 **Prantsuse keel / Français** (`fr`)
7. 🇩🇪 **Saksa keel / Deutsch** (`de`)
8. 🇮🇹 **Itaalia keel / Italiano** (`it`)
9. 🇯🇵 **Jaapani keel / 日本語** (`ja`)
10. 🇰🇷 **Korea keel / 한국어** (`ko`)
11. 🇨🇳 **Hiina keel / 中文** (`zh`)
12. 🇫🇮 **Soome keel / Suomi** (`fi`)
13. 🇸🇪 **Rootsi keel / Svenska** (`sv`)
14. 🇳🇴 **Norra keel / Norsk** (`no`)
15. 🇩🇰 **Taani keel / Dansk** (`da`)
16. 🇵🇱 **Poola keel / Polski** (`pl`)
17. 🇺🇦 **Ukraina keel / Українська** (`uk`)
18. 🇷🇺 **Vene keel / Русский** (`ru`)
19. 🇳🇱 **Hollandi keel / Nederlands** (`nl`)
20. 🇵🇹 **Portugali keel / Português** (`pt`)
21. 🇹🇷 **Türgi keel / Türkçe** (`tr`)
22. 🇬🇷 **Kreeka keel / Ελληνικά** (`el`)
23. 🇸🇦 **Araabia keel / العربية** (`ar`)

### 2.2 Keelte sobitamise ja keeletoe reeglid
* **Vaba suund (Any-to-Any):** Kasutaja valib eraldi oma **õppimiskeele (lähtekeele)** ja **võõrkeele (sihtkeele)** kõigi 23 keele seast. Iga keel võib olla nii lähtekeel kui ka sihtkeel.
* **Suuna muutmine:** Kasutaja saab profiili/seadete alt muuta lähtekeelt ja võõrkeelt vastavalt avamistingimustele (vt jaotis 3.3).
* **Kodeering ja suund:** Kõik täpitähed, diakriitikud ja mitte-ladina tähestikud (jaapani, korea, hiina, kirillitsa, kreeka, araabia) peavad olema UTF-8 kodeeringus korrektselt kuvatud. Araabia keele puhul arvestada paremalt-vasakule (`RTL`) tekstisuunaga.
* **Hääldus (TTS):** Võõrkeelsete sõnade ja lausete puhul kasutatakse Web Speech API (`speechSynthesis`) tuge vastavalt sihtkeele keelekoodile.

---

## 3. Mängureeglid, XP-süsteem ja auhinnad

### 3.1 Õppemoodulid ja XP teenimine
* **📖 Jutud (*Diglot Weave*):**
  * Lood pikkusega **1 kuni 10 lehekülge**.
  * Kasutaja valib võõrsõnade tiheduse lauses: **1 sõna, 2 sõna, 3 sõna, 4 sõna** või **Terved laused**.
  * Lugusid saab märkida lemmikuks (`⭐ Lemmikud`), et neid hiljem uuesti lugeda.
* **🪢 Poomismäng:**
  * Võõrkeelse sõna arvamine tähthaaval.
  * Õige lahendus annab **`+10 XP`**.
  * Reklaami vaatamine (`📺 Reklaam = välista 1 täht`) eemaldab ühe vale tähe.
* **🧠 Mälumäng:**
  * 4 sõnapaari ühendamine (lähtekeel ↔ sihtkeel).
  * Õige lahendus annab **`+15 XP`**.
  * Reklaami vaatamine (`📺 Reklaam = vihje`) annab vihje.
* **💬 Päriselu vestlused:** Dialoogipõhine harjutamine lähtekeele ja sihtkeele toega.
* **📒 Sõnavara vihik:** Kõik lugudes ja mängudes läbitud sõnad salvestuvad automaatselt kasutaja sõnavaravihikusse koos tõlkega.

### 3.2 Tasemed ja 7-päevase streaki auhinnad
* **XP-tasemed:**
  * **Algaja:** `0 – 499 XP`
  * **Avastaja:** `500 – 999 XP`
  * **Seikleja:** `1000 – 1499 XP`
  * **Meister:** `1500 – 1999 XP`
  * **Legend:** `2000+ XP` (avab tasuta juurdepääsu kõigi 23 keele vahetamisele).
* **🔥 Nädala streak (7 päeva järjest):**
  * Iga **7 järjestikuse õppepäeva** täitumisel teenib kasutaja **1 haruldase looma- või linnukaardi**.
  * **Kaardi sisu:**
    1. Haruldase looma/linnu illustratsioon/pilt.
    2. Looma nimi ja lühike tutvustus nii **õppekeeles (lähtekeeles)** kui ka **võõrkeeles (sihtkeeles)**.
    3. **Vähe teada olev fakt** looma kohta (kakskeelsena).
  * **Salvestamine ja allalaadimine:**
    * Teenitud kaardid salvestuvad püsivalt eraldi vaatesse (`🐾 animals`).
    * Kasutajal peab olema võimalus iga teenitud kaart endale **pildifailina (nt PNG/JPG) alla laadida**.

### 3.3 PayPal ja tasuliste funktsioonide reeglid
Kõik ostud ja toetused toimivad **PayPali** kaudu ning kinnitatakse makse summa sisestamise ja kontrolliga:
1. **Kõigi 23 keele avamine (`5,00 €`):**
   * Vaikimisi on kasutajal valitud üks keelekombinatsioon, mis pärast kinnitamist lukustub.
   * Kõigi 23 keele piiramatu avamine ja vaba vahetamine maksab **5,00 €** (ühekordne makse) + annab **`+10 XP`**.
   * *Tasuta alternatiiv:* Kasutaja saab kõik keeled tasuta avada ka siis, kui ta saavutab **Legend-taseme (`2000+ XP`)**.
2. **Loomaavatari pakid (`2,00 €` / pakk):**
   * Saadaolevad **6 teemapakki** on ostetavad ühekaupa hinnaga **2,00 € pakk** + iga ost annab **`+10 XP`**.
3. **Projekti toetamine (vaba summa):**
   * Kasutaja saab toetada Play2Study projekti vabalt valitud summaga läbi PayPali + teenib **`+10 XP`**.
4. **Maksete püsivus:**
   * Kõik avatud keeled, ostetud avataripakid ja XP-boonused salvestuvad kasutaja profiili andmetesse, et need ei kaoks lehe värskendamisel ega uuesti sisselogimisel.

---

## 4. Andmebaasi ja andmesalvestuse tööpõhimõtted

### 4.1 Andmestruktuurid
Kuna rakendus töötab staatilises keskkonnas, kasutatakse kliendipoolset püsivat salvestust (`localStorage` / `IndexedDB`, tulevikus sünkroniseeritav pilveandmebaasiga). Andmed jagunevad järgmisteks objektideks:

* **`userProfile` (Kasutaja profiil ja õigused):**
  * `id`, `username`, `email`, `age`, `isGuest`
  * `baseLanguage` (lähtekeele kood, nt `"et"`)
  * `targetLanguage` (sihtkeele kood, nt `"en"`)
  * `isLanguageLocked` (boolean)
  * `allLanguagesUnlocked` (boolean — `true`, kui ostetud `5,00 €` eest või `xp >= 2000`)
  * `avatarId`, `unlockedAvatarPacks` (massiiv ostetud pakkide ID-dest), `themeColor`
* **`progressData` (Edusammud ja streak):**
  * `xp` (täisarv), `level` (Algaja / Avastaja / Seikleja / Meister / Legend)
  * `streakDays` (järjestikuste päevade arv), `lastActiveDate` (YYYY-MM-DD formaadis streaki arvutamiseks)
  * `weeklyLeaderboardXP`, `monthlyLeaderboardXP`
* **`unlockedAnimalCards` (7-päevase streaki haruldased loomakaardid):**
  * Massiiv teenitud kaartidest: `[{ cardId, animalKey, earnedDate, baseLangAtEarn, targetLangAtEarn }]`
  * Kaardi kuvamisel ja allalaadimisel renderdatakse pilt, looma nimi, tutvustus ja vähetuntud fakt nii kasutaja lähtekeeles kui sihtkeeles.
* **`vocabularyNotebook` (Sõnavara vihik) & `favoriteStories` (Lemmiklood):**
  * Salvestatud sõnad: `[{ wordTarget, wordBase, targetLang, baseLang, learnedAt }]`
  * Lemmikute ID-de massiiv: `["story_1", "story_5", ...]`
* **`paymentHistory` (PayPali tehingud):**
  * `[{ txType, amountEUR, timestamp, status }]` — tagab, et avatud paketid ja keeled püsivad aktiivsena.

### 4.2 Keelte sisu andmemudel (Any-to-Any tugi)
Sõnavara, lood ja loomakaardid ei ole seotud üksikute paaridega, vaid **keelekoodipõhise sõnastikuga** (`i18n` / võti-väärtus mudel):
```json
{
  "word_id": "apple_01",
  "translations": {
    "et": "õun",
    "en": "apple",
    "de": "Apfel",
    "es": "manzana",
    "fi": "omena"
  }
}
## Google AdSense koodi ja poliitika kontroll

Kui palun sul kontrollida HTML-faile, `ads.txt` faili või AdSense'i valmisolekut, kontrolli alati järgmist:

1. **Põhiskripti asukoht ja vorming:**
   - `<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-6347791058416680" crossorigin="anonymous"></script>` peab asuma `<head>...</head>` sektsioonis.
   - Kontrolli, et skriptis poleks kirjavigu, topeltlisamisi ega katki murtud atribuute.

2. **ads.txt fail:**
   - Projekti juurkaustas peab olema `ads.txt` fail täpse sisuga:
     `google.com, pub-6347791058416680, DIRECT, f08c47fec0942fa0`

3. **Poliitika "Screens without publisher content" ennetamine:**
   - Reklaamiskript ega reklaamiplokid (`<ins class="adsbygoogle">`) ei tohi paikneda lehtedel, millel puudub sisuline tekst (nt tühi avaleht, ainult sisselogimise/laadimise kuva või "ehitamisel" leht).
   - Kui leht loob sisu peamiselt JavaScriptiga ja staatilises HTML-is on teksti vähe või üldse mitte, hoiata mind, et Google'i roomaja võib seda pidada sisuta leheks.

4. **Väljundi vorming:**
   - Too esmalt välja leitud vead ja riskid, seejärel anna parandatud koodilõik.
/initiate
