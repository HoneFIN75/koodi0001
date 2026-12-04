# KilpailuKalenteri – Prototyyppi v1

Selainkäyttöinen käyttöliittymäprototyyppi **Suomen Frisbeegolfliiton** kilpailukalenterille ja hakemusten hallinnalle.  
Ei backend-riippuvuuksia, ei tietokantaa, ei autentikointia – pelkkä frontend mock-datalla.

**Ulkoiset riippuvuudet (CDN):** Leaflet 1.9.4 (kartta) + OpenStreetMap-taustakartta.
---

## 🚀 Käynnistys

### Vaihtoehto 1 – Suoraan selaimessa (nopein)

Avaa tiedosto suoraan selaimessa:

```
index.html
```

Kaksoisnapsauta tiedostoa tai vedä se selainikkunaan. Toimii kaikilla moderneilla selaimilla
(Chrome, Edge, Firefox, Safari).

### Vaihtoehto 2 – Paikallinen kehityspalvelin (suositus)

Jos sinulla on Node.js asennettuna:

```bash
npx serve .
```

tai Python:

```bash
python3 -m http.server 8080
```

Avaa sen jälkeen selaimessa: `http://localhost:8080`

---

## 🗂️ Rakenne

```
koodi0001/
└── index.html    ← koko prototyyppi yhdessä tiedostossa (HTML + CSS + JS)
```

---

## 🧭 Navigaation osiot

### Etusivu
Yleiskatsaus prototyypistä ja lyhyt kuvaus jokaisesta osiosta.

### Hakemukset *(vain työroolit)*
Kanban-taulu, jossa hakemukset on ryhmitelty elinkaaren tilojen mukaan sarakkeisiin.
- Haku nimellä, paikkakunnalla, tasolla tai radalla
- Suodatus kilpailutason (A/B/C/L-tier) ja elinkaaren tilan mukaan
- Hakemuksen valitseminen avaa yksityiskohtapaneelin elinkaariaskelmalla
- **"+ Uusi hakemus"** -painike avaa hakemuslomake-mockunäkymän omana sivuna

### Uusi hakemus *(lomakemockup)*
Täysikokoinen hakemussivunäkymä, jossa 11 accordion-osioita:
1. Hakemuksen ohjeistus (kustannukset, linkit, yhteystiedot)
2. Hakijan yhteystiedot
3. Kilpailun perustiedot
4. Kilpailun yhteystiedot (julkaistavat)
5. Kilpailun toimihenkilöt (TD ja apu-TD)
6. Aikataulu
7. Kilpailun tyyppi, taso, muoto ja luokat
8. Pros Playing Am
9. Paikallis- ja erikoissäännöt
10. Kilpailun maksut ja palkinnot
11. Faciliteetit

> Huom: Lomake on mockup – tietoja ei tallenneta. "Tallenna luonnos" näyttää vain toast-ilmoituksen.
> "Lähetä hakemus" tarkistaa pakolliset kentät (merkitty tähdellä), sähköpostien ja PDGA-numeroiden
> muodon sekä sen, ettei päätöspäivä ole ennen aloituspäivää. Virheet kootaan lomakkeen alkuun
> linkkeinä, jotka avaavat oikean osion ja vievät kenttään.

### Kalenteri
Hyväksytyt ja julkiset kilpailut korttinäkymänä. Korttia klikkaamalla avautuu kilpailun lisätietomodaali.
Kuukausinavigointi: ←/→ -nuolet, "Kaikki tulevat kilpailut" ja "Nykyinen kuukausi".

### Lista
Tiivis taulukkonäkymä julkisista kilpailuista samoilla kuukausinavigointisuodattimilla.
Riviä klikkaamalla avautuu kilpailun lisätietomodaali.

### Kartta
Kilpailut paikkakunnittain Leaflet + OpenStreetMap -kartalla.
- Yksi ympyrämarkeri per paikkakunta; markerin koko kasvaa kilpailumäärän mukaan
- Markeria klikkaamalla avautuu popup, jossa paikkakunnan kilpailut linkkeinä lisätietomodaaliin
- Kuukausinavigointisuodattimet käytössä kuten Kalenterissa ja Listassa

---

## 🗺️ Karttakoordinaatit

Tuetut paikkakunnat (koordinaatit kovakoodattu `CITY_COORDS`-objektiin):
Espoo, Helsinki, Hämeenlinna, Joensuu, Jyväskylä, Kajaani, Kotka, Kouvola, Kuopio,
Lahti, Mikkeli, Oulu, Pori, Rovaniemi, Seinäjoki, Tampere, Turku, Vaasa.

Puuttuvat paikkakunnat tulostetaan varoituksena selaimen konsoliin.

---

## 👥 Roolit ja oikeudet

| Rooli            | Oletusnäkymä | Hakemukset | Kalenteri / Lista / Kartta | Raportointi |
|------------------|-------------|------------|----------------------------|-------------|
| Admin            | Etusivu     | ✅ kaikki tilat | Hyväksytyt + julkaistut | ✅ kaikki tilat |
| Liitto           | Etusivu     | ✅ kaikki tilat | Hyväksytyt + julkaistut | ✅ kaikki tilat |
| Kilpailunjohtaja | Etusivu     | ✅ kaikki tilat | Hyväksytyt + julkaistut | ✅ kaikki tilat |
| Kilpailija       | Etusivu     | ❌          | Julkaistut                 | ✅ julkaistut |
| Yleisö           | Etusivu     | ❌          | Julkaistut                 | ✅ julkaistut |

Roolia vaihdetaan yläpalkin pudotusvalikosta – käyttäjähallintaa ei ole.

Kaikki roolikohtaiset säännöt ovat yhdessä paikassa, `ROLE_PERMISSIONS`-objektissa (`index.html`):
näkymät (`views`), Hakemukset-näkymän tilat (`kanbanStatuses`), julkisten näkymien tilat
(`publicStatuses`), raporttien tilat (`reportStatuses`) ja toiminnot (`actions`: create, edit,
changeStatus, comment). Valikko, suodatus ja painikkeet luetaan tästä määrittelystä, ja
`navigate()` estää siirtymisen näkymään, johon roolilla ei ole oikeutta.

Raportit on lueteltu `REPORTS`-taulukossa. Jokaisella raportilla on lista rooleista, jotka saavat ajaa
sen. Tällä hetkellä kaikki raportit ovat kaikkien roolien käytössä; raporttikohtaiset näkyvyydet
tarkennetaan myöhemmin.

> Selaimessa tehtävä roolien piilotus on vain demo. Tuotannossa oikeudet tarkistetaan palvelimella,
> ja `ROLE_PERMISSIONS`-rakenne toimii pohjana tietokannan rooli- ja oikeustauluille.

---

## 📅 Demodata

Mock-data on CSV-merkkijonona (`COMPETITIONS_CSV_RAW`). Sen päivämäärät ovat yhden kauden malli
(vuosi 2026). Sovellus rakentaa niistä kaksi kautta suhteessa kuluvaan päivään: kuluvan ja seuraavan
vuoden. Näin demo pysyy ajan tasalla ilman käsin tehtäviä päivityksiä.

- Menneet kilpailut ovat tilassa **Julkaistu**.
- Tulevat kilpailut jaetaan deterministisesti kaikkiin tiloihin (luonnos, lähetetty, käsittelyssä,
  hyväksytty, hylätty 10 % kukin, julkaistu 50 %).
- Jos valitulla kuukaudella ei ole kilpailuja, näkymä tarjoaa siirtymää seuraavaan kuukauteen, jossa on.

## 🗄️ Datakerros

Näkymät lukevat datan vain `DataStore`-olion kautta (`getAll`, `getById`, `getByStatuses`).
Kun prototyyppi siirtyy tietokannan päälle, nämä funktiot korvataan API-kutsuilla eikä näkymiin
tarvitse koskea.

---

## 🏅 Kilpailutasot ja värikoodit

| Taso   | Väri           |
|--------|---------------|
| A-tier | Violetti       |
| B-tier | Sininen        |
| C-tier | Syaani         |
| L-tier | Vihreä         |

---

## 📊 Hakemuksen statukset ja värikoodit

| Status       | Väri          | Kuvaus                         |
|-------------|---------------|-------------------------------|
| Luonnos      | Harmaa        | Kesken, ei lähetetty           |
| Lähetetty    | Sininen       | Odottaa käsittelyä             |
| Käsittelyssä | Keltainen     | Liitto/Admin käsittelee       |
| Hyväksytty   | Vihreä        | Vahvistettu, ei vielä julkinen |
| Julkaistu    | Turkoosi      | Julkinen, näkyy kaikille      |
| Hylätty      | Punainen      | Ei hyväksytty                  |

---

## 🚀 Julkaisu

GitHub Actions (`.github/workflows/deploy.yml`) vie `main`-haaran palvelimelle rsyncillä.
Tarvittavat secretit: `SSH_KEY`, `SSH_HOST`, `SSH_USER`, `DEPLOY_PATH` ja suositeltavasti
`SSH_KNOWN_HOSTS` (palvelimen julkinen host key, esim. `ssh-keyscan -H palvelin.fi`).
Ilman `SSH_KNOWN_HOSTS`-secretiä host key haetaan julkaisun aikana, eikä palvelimen aitoutta varmenneta.

---

## 🔮 Myöhempiin vaiheisiin jätetty (tarkoituksella)

- Tietokantaintegraatio (MySQL)
- Käyttäjähallinta ja autentikointi
- Hakemuksen tietojen tallennus ja editointi
- Workflow-toiminnot (tilanmuutokset, kommentointi, hyväksynnät)
- Hakemusten massatuonti tiedostosta
- Roolikohtaiset näkyvyyssäännöt hakemuksen kentille
- Backend API -integraatio
