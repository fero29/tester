# Usporiadanie projektu

Toto je aktuálny stav po reorganizácii. Spustenie a použitie sú v [README](../README.md), ochrana dát a pracovný postup v [AGENTS](../AGENTS.md), zálohy a nasadenie v [DEPLOYMENT](DEPLOYMENT.md).

## Strom

Koreň obsahuje malú aplikáciu a jej spustenie. Podklady, historické kópie a ručné importy sú oddelené podľa účelu. Interné adresáre nástrojov a cache sú v prehľade vynechané.

```text
tester/
├── README.md                  vstup pre človeka, spustenie a používanie
├── AGENTS.md                  spoločné pravidlá a kontext pre AI
├── CLAUDE.md                  import AGENTS.md
├── Dockerfile
├── docker-compose.yml
├── docker-compose.local.yml
├── docker-compose.lan.yml
├── docker-compose.test.yml
├── requirements.txt
├── requirements-dev.txt
├── VERSION
├── .dockerignore
├── .gitignore
├── .env.example
├── .env                       súkromná produkčná konfigurácia, mimo Gitu
├── .env.local                 súkromná lokálna konfigurácia, mimo Gitu
├── .env.lan                   súkromná LAN konfigurácia, mimo Gitu
├── app.py                     endpointy a AI
├── storage.py                 JSON úložisko
├── security.py                prihlásenie a ochrana požiadaviek
├── static/                    JS a CSS
├── templates/                 HTML
├── tests/                     technické regresné kontroly
├── testy/                     hotové používateľské testy v Gite (bez PDF); zachovať aj podadresáre
├── data/                      eventy a automatické zálohy
├── .local/                    oddelené lokálne testovanie
├── docs/
│   ├── DEPLOYMENT.md           prevádzka, zálohy, presun PC
│   └── STRUCTURE.md            mapa projektu a pravidlá umiestňovania
├── examples/
│   └── test.json               ukážkový test
├── tools/
│   ├── manage.sh               spustenie, stav a odstránenie nasadenia cez Compose
│   ├── deploy.sh               nasadenie Git tagu na localhost a server
│   ├── prepare_local.py        bežná príprava lokálneho prostredia
│   ├── imports/               ručné extrakčné skripty aj ich JSON konfigurácie
│   ├── out/                   pracovné výsledky, mimo Gitu
│   └── pages/                 dočasné obrázky strán, mimo Gitu
├── work/                      nové podklady a rozpracované úlohy, obsah mimo Gitu
│   └── README.md              návod; jediný súbor vo work sledovaný Gitom
├── sources/                   vstupné materiály, mimo Gitu; zálohovať samostatne
│   ├── *.pdf
│   └── foto histo/
└── archive/                   historické kópie zachované aj v Gite
    ├── tests-aws/
    └── tests-clean/
```

## Kam patria nové súbory

`static/app.js` spravuje katalóg, editor, import a slovíčka. `static/practice.js` obsahuje nastaviteľný otázkový test, predvoľby, nápovedy, vysvetlenia a plánovanie opakovania. Súbory sa načítavajú v tomto poradí bez build kroku. Voliteľné pomôcky sú súčasťou JSON otázky v `learning`; osobné voľby a pokrok sú v prehliadači (`practiceSettings`, `learningProgress`, `testResults`), nie v spoločnom učive. Kontrakt a použitie opisuje README.

`tests/browser_practice.cjs` kontroluje otázkový priebeh a mobilné svetlé/tmavé rozloženie proti lokálnemu Docker prostrediu. Používa dočasný profil Chrome a otázky iba v pamäti; snímky ukladá do dočasného adresára. Automatické Python kontroly zostávajú v testovacom Compose profile.

| Obsah | Umiestnenie | Git |
| --- | --- | --- |
| Kód aplikácie | tri Python moduly, `static/`, `templates/` | áno |
| Technické kontroly | `tests/` | áno |
| Používateľské testy | `testy/`; lokálne kópie `.local/testy/`, LAN `.local/lan/testy/` | `testy/` áno (bez PDF), kópie nie |
| Eventy, hlásenia problémov (`reports.jsonl`) a automatické zálohy zápisov | `data/`, lokálne `.local/data/`, LAN `.local/lan/data/` | nie |
| Nové podklady pred spracovaním a rozpracované úlohy | `work/` | iba README; obsah zálohovať samostatne |
| PDF a fotografie | `sources/` | nie; samostatne zálohovať |
| Historické testy z pôvodných záloh | `archive/` | áno; nie sú aktívny katalóg |
| Ručné extrakcie a ich pravidlá | `tools/imports/` | áno |
| Správa nasadenia bez zmien konfigurácie hostiteľa | `tools/manage.sh`, `tools/deploy.sh` | áno |
| Vygenerované medzivýsledky | `tools/out/`, `tools/pages/` | nie |
| Návody | `docs/`, úvodné informácie v README | áno |
| Ukážkové vstupy | `examples/` | áno |
| Návratové zálohy pracovného projektu | `.local/backups/` | nie; môžu obsahovať tajomstvá |

`testy/` je učivo, `tests/` kontroluje program. Aplikácia načítava priamo `testy/*.json`; hotové testy nepresúvať do ročníkových podadresárov. Ročník a predmet určujú JSON metadáta. Podadresáre pod `testy/` obsahujú zachované podklady, reporty a staršie verzie, nie ďalšie aktívne testy. Výnimkou je `testy/assets/`: obrázky ukážkových riešení úloh na písanie a HTML stránky, ktoré otvárajú položky na čítanie (`testType: "reading"`, pole `studyMaterial`); aplikácia ich poskytuje na `/api/assets/`.

Nové podklady a návrhy ukladajte najprv do [work/](../work/README.md). Súbory môžu ležať priamo v ňom, podadresár podľa úlohy je voliteľný. Aplikácia ich automaticky nenačítava. Po dokončení úlohy patria uchované originály do `sources/`, trvalo používané importné pravidlá do `tools/imports/` a overené testy do príslušného dátového adresára. Rozpracovaná práca nie je cache na zmazanie.

Príprava pomôcok biochémie je v `work/biochemia-learning/`; pri pokračovaní najprv prečítať jeho `README.md` a report kontroly. Spracovaný je zatiaľ iba 3. týždeň: 84 otázok, z toho 44 pomôcok v stave `reviewed` a 40 návrhov `draft` s poznámkami k nejednoznačným zadaniam alebo kľúčom. Pomôcky sú overené na lokálnej kópii `.local/testy/Test – 03. týždeň.json`; pôvodné otázky a správne odpovede sa nemenili, verejné dáta v `testy/` zostali bez pomôcok. Náhľad, zdroje, reporty a samostatná záloha v `.local/backups/` sú mimo Gitu. Ďalšie týždne ani opravy kľúčov nie sú týmto schválené.

Histológia (2. ročník) má od v1.19.3 filter „Týždeň“ (02.–12. týždeň) a od v1.19.4 názvy ako biochémia: `Histológia – WW. týždeň – Skúškové otázky` (zbierka katedry Miko a kol., `work/histologia-zbierka/build.py`; v 9. a 12. týždni spojené dve kapitoly, v 3. týždni navyše `… – Skúškové otázky – zubné lekárstvo`) a `… – Zápočet` (týždne 2–7 z Quizletu overené fotkami, `work/histologia-zapocet1/build.py`; týždne 8–12 výroky zo zozbieraných zápočtových testov, kľúč overený v učebnici Domoráková: Základy histológie II, pole `source.keyConfidence`, pri `low` ⚠ vo vysvetlení, `work/histologia-zapocet2/build.py`, `README.md` tam). Kapitoly zbierky pre 1. ročník sú `Histológia – Skúškové otázky – N. …`. Staré názvy sú v `previousTitles`.

Biochémia (2. ročník) má od v1.19.0 v každom týždni (filter „Týždeň“: `sectionLabel`/`section`, 01.–12. týždeň a „Mimo týždňov“) štyri položky: `Biochémia – WW. týždeň – Na čítanie` (`testType: "reading"`, stránka `testy/assets/biochemia-wNN-citanie.html`), `… – Skúškové otázky` (iba otázky s 8 možnosťami), `… – Zápočet` (všetky otázky so 4 možnosťami) a `… – Tvorivé úlohy` (`selfcheck`). Zlúčenie urobil `work/biochemia-sekcie/reorganize.py` (záloha pred ním `.local/backups/biochem-reorganize/`); zdrojom pravdy sú odvtedy tieto súbory v `testy/`. Pôvod otázok je v ich `source`:
- Skúškové otázky = otázky s 8 možnosťami (id `bio8-`/`bio8c-`; `work/biochemia-8moznosti/`, krížová kontrola s kľúčom autorov, YURO, Codexom a Anki v `keys/`).
- Zápočet = pôvodný týždenný test z „Biochémia 1 otázky.pdf“ (kľúč overený v skriptách, `source.keyCheck` s pôvodným kľúčom; `work/biochemia-overenie/`), Moodle otázky (id `bioM-`; `work/biochemia-moodle/`) a otázky presunuté z bývalého „Na zaradenie“ (`source.movedFrom`).
- Otázky z fotiek testov `test skuskovy.pdf` (id `bioS-`, `work/biochemia-moodle/out_skuska.json`) majú 4 možnosti, preto sú v Zápočte; rozdelenie podľa počtu možností robí `work/biochemia-sekcie/split_by_options.py`.
- Pôvodné týždenné tvorivé úlohy generuje `work/biochemia-kreativne/v2/build.py` (SVG `testy/assets/bio-<kľúč>.svg`, `chem.py` vrátane Haworthových vzorcov; beží v dočasnom kontajneri s RDKit). Jeho `--write` nahrádza celé týždenné súbory; pri budúcej zmene treba zachovať novšie opravy a pôvodné bajty zálohovať.
- Stránky na čítanie vznikajú v `work/biochemia-citanie/` (zadanie v `BRIEF.md`).
Generátory `build.py` 8 možností a Moodle, `apply.py` a `split.py` sú po zlúčení vyradené (`--write` skončí hlásením); opravy otázok sa robia priamo v zlúčených súboroch. Otázky s neistým kľúčom majú vo vysvetlení „⚠ Na overenie u vyučujúceho“; súhrn je v `work/biochemia-na-overenie.md`.

Od v1.19.5 je v biochémii aj `Biochémia – 07.–12. týždeň – Navyše oproti Medify 2.json` (filter „07.–12. týždeň“): 150 zámerných kópií otázok z týždenných Zápočtov, ktoré pri porovnaní s kurzom Medify Biochémia 2 k 16. 12. 2026 nemali obsahovo rovnocenné zadanie a všetky štyri odpovede. Pôvodné otázky, kľúče a vysvetlenia sa nemenia. Pole testu `selection.origins` mapuje každú otázku na súbor, týždeň a pôvodnú pozíciu od 1; `selection.sourceFiles` obsahuje SHA-256 zdrojov. Je to výber k danému dátumu, bez automatickej synchronizácie s týždennými testami alebo Medify. [Report porovnania](BIOCHEMIA_COMPARISON.md) obsahuje aj prekryv so skúškovými otázkami; pracovné kandidáty a rozhodnutia sú v `work/medify-biochemia2/`, presná záloha zdrojov v `.local/backups/medify-extra-*/`.

Od v1.19.6 obsahujú súbory `testy/Biochémia – Tvorivé 2 – NN. <téma>.json` tematickú kolekciu druhého zápočtu: 103 úloh v 14 neprázdnych témach pod filtrom `2. zápočet – Tvorivé podľa tém`. Všetkých 99 tvorivých zadaní z porovnaného Medify Biochémia 2 dopĺňajú 4 naše úlohy; týždenné zdroje ostávajú nezmenené. `collection.id` je `biochemia-creative2`, otázky majú stabilné `id`; `source.medifyId` označuje zadanie a `source.localOrigins` pôvodný súbor, pozíciu od 1 a jeho SHA-256. Nejde o automatickú synchronizáciu. Riešenia používajú pôvodné SVG a 57 nových `testy/assets/bio-medify2-kr-*.svg`. Príprava a kontrolné mapovania sú v `work/medify-biochemia2/creative/`, nové vzorce v `solutions.py`; `build_collection.py` zapisuje iba do pracovného `out/`. [Report porovnania](BIOCHEMIA_COMPARISON.md#creative-collection-second-credit-test) opisuje pokrytie, zdroje a odborné spresnenia.

Od v1.19.7 pridávajú súbory `testy/Biochémia – Navyše 2 – NN. <téma>.json` filter `2. zápočet – Navyše podľa tém`: 15 tém v poradí Medify a presne 150 otázok zo spoločného výberu, každú práve raz. Otázkové objekty (vrátane odpovedí, kľúčov, vysvetlení a pôvodu) sú nezmenené kópie; pôvodný výber, týždenné testy aj tvorivé úlohy ostávajú zachované. `collection.id` je `biochemia-extra2-topics`, `collection.topic` identifikátor témy Medify a `collection.sourceSelection` obsahuje názov súboru, SHA-256 a pôvodné pozície od 1. `selection.origins` má iba pôvody otázok v konkrétnej téme. Pracovné mapovanie, generátor zapisujúci iba do `out/` a validátor sú v `work/medify-biochemia2/extra-topics/`; presná vstupná záloha v `.local/backups/medify-extra-topics-*/`. [Report porovnania](BIOCHEMIA_COMPARISON.md#thematic-extra-question-tests) vysvetľuje hranice tém a úplné mapovanie. Výber sa automaticky nesynchronizuje s pôvodnými testami.

## Ručné nástroje

`tools/manage.sh` poskytuje `local|lan|public` a akcie `up|down|status`; beží v Bashi na hostiteľovi a spája existujúce príkazy Compose. `tools/prepare_local.py` vykonáva prípravu lokálnych dát v kontajneri, s `--environment lan` vytvára oddelené LAN dáta. Ostatné skripty a tri konfiguračné JSON súbory sú v `tools/imports/`. Nie sú súčasťou produkčného image; testovací Docker stage zahŕňa importy aj správu prostredí pre regresné kontroly.

Skripty odvodzujú koreň od svojho umiestnenia, nie od aktuálneho pracovného adresára. JSON konfigurácie ležia vedľa príslušných skriptov. PDF sa hľadajú v `sources/`; názov `curriculumFile` v biochémii ostáva pôvodným názvom dokumentu, takže sa nemenia metadáta už vytvorených otázok. Obrázkové extrakcie dostávajú vstupný adresár ako argument, napríklad `sources/foto histo/`.

Pred spustením prečítať docstring konkrétneho skriptu. PDF nástroje vyžadujú Poppler, farebná extrakcia aj Pillow/NumPy, AI nástroje Anthropic SDK a kľúč. Niektoré skripty píšu nové testy alebo vykonávajú platené volania. Pri overovaní používať nový dočasný výstup. `test_ai.py` je ručný platený helper s povinnou cestou k JPEG obrázku; jeho import a `--help` API nevolajú.

## Záznam presunov

| Pôvodná cesta | Aktuálna cesta |
| --- | --- |
| `DEPLOYMENT.md` | `docs/DEPLOYMENT.md` |
| `example_test.json` | `examples/test.json` |
| PDF v koreni a `foto histo/` | `sources/` s pôvodnými názvami |
| `testy_backup_aws/` | `archive/tests-aws/` |
| `testy_backup_clean/` | `archive/tests-clean/` |
| `tools/*.py` okrem `prepare_local.py` | `tools/imports/` |
| `tools/biochemia1_*.json` | `tools/imports/` |

Pri migrácii sa nemení obsah hotových testov, PDF, fotografií ani historických kópií. Návratová záloha obsahuje pôvodný pracovný strom aj `.git`; `moves.json` vedľa nej mapuje staré/nové cesty a SHA-256. Ďalšie úpravy dokumentácie a kódu ciest zachytáva Git. Obnovu archívu robiť do nového prázdneho adresára, nie cez novšie živé dáta.

## KISS

Tri Python moduly a Compose zostávajú v koreni; nevzniká ďalší balík, framework ani databáza. Jeden krátky `tools/manage.sh` spája príkazy potrebné na prenosné spustenie a odstránenie nasadenia. Pravidlá pre AI majú jeden zdroj v AGENTS a krátky CLAUDE import. Nové priečinky vytvárať podľa konkrétnej potreby, nie pre hypotetický rast. Upratovanie stromu nie je dôvod mazať učivo či zálohy.
