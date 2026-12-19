# IT

Niūrus, tamsus platformeris naršyklei. Mažas raudonas velniukas IT su švytinčiais ragiukais klaidžioja po tamsų mišką, pilną spąstų ir baisių padarų. Jo ragiukai šviečia tamsoje, o padarus jis gali sudeginti liepsna.

Žaidimą sudaro vienas `index.html` failas. Jam nereikia jokių bibliotekų ar paveikslėlių. Niūrią muziką ir garsus naršyklė sugeneruoja pati: žemą dūzgimą, šnabždesius, varpą, širdies plakimą ir griaustinį.

## Galvosūkiai ir sąveika

- **Dėžės**: jas galima stumti, o laikant E / ✋ – ir traukti.
- **Svirtys**: atidaro vartus arba sustabdo švytuokles.
- **Slėgio plokštės**: ant jų užstumta ar užtraukta dėžė laiko vartus atvirus.
- **Voratinkliai**: užtveria kelią, juos reikia sudeginti liepsna.
- **Virvės tiltai**: sudegini virvę ir lenta nukrenta per bedugnę.

## Priešai

- **Šliužas**: žemai šliaužiantis padaras raudonomis akimis. Jį sudegina 2 šūviai.
- **Vaiduoklis**: skraido, praeina kiaurai sienas ir tyliai artėja. Jį sudegina 2 šūviai.
- **Kolosas**: didelis, lėtas, su šakotais ragais. Jį sudegina 5 šūviai.

## Lygiai

1. **Miškas**: bėgimas, šuoliai, spygliai ir pirmieji spąstai
2. **Senoji lentpjūvė**: dėžes reikia stumti ir ant jų lipti
3. **Geležiniai dantys**: pjūklai, švytuoklės ir krentančios lentos
4. **Juodas vanduo**: kabančios platformos virš vandens
5. **Šešėlis**: reikia pabėgti nuo besivejančio padaro

Žaidimas išsaugo, iki kurio lygio nueita, todėl kitą kartą galima tęsti nuo ten.

## Valdymas

| Veiksmas | Klaviatūra | Telefonas |
|---|---|---|
| Judėti | ← → arba A D | ◀ ▶ mygtukai |
| Šokti (paspaudus antrą kartą ore – aukščiau) | Tarpas, ↑, W | ▲ mygtukas |
| Liepsna | X, F, J, K arba Ctrl | 🔥 mygtukas |
| Griebti dėžę (laikyti) / patraukti svirtį | E, Shift, S arba ↓ | ✋ mygtukas |
| Pradėti nuo kontrolinio taško | R | — |
| Pauzė (meniu: tęsti, garsas, nuo kontrolinio taško, į pradžią) | P arba Esc, arba ⏸ mygtukas | ⏸ mygtukas viršuje |
| Garsas įjungti / išjungti | M | — |
| Naujas žaidimas (pradžios ekrane) | N | „naujas žaidimas“ |

Žaidžiant telefone, geriausia jį laikyti gulsčiai.

## Kaip paleisti

Atidaryk `index.html` naršyklėje. Daugiau nieko daryti nereikia.

## Kaip įkelti į GitHub ir paskelbti (GitHub Pages)

1. GitHub svetainėje spausk **New repository**, pavadink jį `IT` ir sukurk.
2. Spausk **uploading an existing file** ir įkelk `index.html` bei `README.md`, tada **Commit changes**.
3. Atsidaryk **Settings → Pages**.
4. Skiltyje **Source** pasirink `Deploy from a branch`, šaką `main`, aplanką `/ (root)` ir spausk **Save**.
5. Maždaug po minutės žaidimas bus pasiekiamas adresu `https://fojerbachas.github.io/IT/`.

Jei naudoji komandinę eilutę:

```bash
git init
git add .
git commit -m "IT – pirmoji versija"
git branch -M main
git remote add origin https://github.com/TAVO-VARDAS/IT.git
git push -u origin main
```

## Kaip pridėti naujų lygių

Kiekvienas lygis aprašytas `index.html` faile kaip funkcija (`lv1` … `lv5`). Lygiai statomi iš paprastų komandų, koordinatės nurodomos plytelėmis (viena plytelė yra 32 px):

- `G(L, nuo, iki, viršus)`: žemė
- `BL(L, x1, y1, x2, y2)`: kabantis blokas
- `HILL(L, nuo, iki, aukštis)`: švelni kalva (aukštis plytelėmis, pvz. 0.8)
- `SP(L, nuo, iki, viršus)`: spygliai
- `WA(L, nuo, iki, paviršius)`: vanduo
- `EN(L, 'crawler' | 'wraith' | 'brute', x, eilutė)`: priešas
- `GATE(L, id, x, aukštis)`, `LEVER(L, x, { gates: [id] })`, `PLATE(L, x, id, plokščia?)`: vartai, svirtis, slėgio plokštė
- `WEB(L, x, aukštis)`: voratinklis, `BRIDGE(L, kraštas, ilgis, kuolas)`: virvės tiltas
- `HINT(L, x, 'tekstas')`: užuomina
- `BOX`: dėžė, `TRAP`: spąstai, `SAW`: pjūklas, `PEND`: švytuoklė
- `MP`, `VP`: horizontaliai ir vertikaliai judančios platformos
- `FP`: krentanti lenta
- `CP`: kontrolinis taškas, `START`: pradžia, `EXIT`: išėjimas

Parašytą funkciją pridėk į masyvą `LEVELS`, o jos numerį romėniškais skaitmenimis į `ROMAN`.
