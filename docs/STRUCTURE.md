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

`testy/` je učivo, `tests/` kontroluje program. Aplikácia načítava priamo `testy/*.json`; hotové testy nepresúvať do ročníkových podadresárov. Ročník a predmet určujú JSON metadáta. Podadresáre pod `testy/` obsahujú zachované podklady, reporty a staršie verzie, nie ďalšie aktívne testy. Výnimkou je `testy/assets/`: obrázky ukážkových riešení úloh na písanie a HTML stránky na čítanie (`studyMaterial`), ktoré aplikácia poskytuje na `/api/assets/`.

Nové podklady a návrhy ukladajte najprv do [work/](../work/README.md). Súbory môžu ležať priamo v ňom, podadresár podľa úlohy je voliteľný. Aplikácia ich automaticky nenačítava. Po dokončení úlohy patria uchované originály do `sources/`, trvalo používané importné pravidlá do `tools/imports/` a overené testy do príslušného dátového adresára. Rozpracovaná práca nie je cache na zmazanie.

Príprava pomôcok biochémie je v `work/biochemia-learning/`; pri pokračovaní najprv prečítať jeho `README.md` a report kontroly. Spracovaný je zatiaľ iba 3. týždeň: 84 otázok, z toho 44 pomôcok v stave `reviewed` a 40 návrhov `draft` s poznámkami k nejednoznačným zadaniam alebo kľúčom. Pomôcky sú overené na lokálnej kópii `.local/testy/Test – 03. týždeň.json`; pôvodné otázky a správne odpovede sa nemenili, verejné dáta v `testy/` zostali bez pomôcok. Náhľad, zdroje, reporty a samostatná záloha v `.local/backups/` sú mimo Gitu. Ďalšie týždne ani opravy kľúčov nie sú týmto schválené.

Testy `testy/Biochémia – WW. týždeň – Otázky s 8 možnosťami.json` (týždne 1, 4–12; pre týždne 1–6 zo strojovo čitateľnej kópie `cvicne otazky.pdf`, vstupy `w16/in`, výstupy `w16/out`) generuje `work/biochemia-8moznosti/build.py` z overených výstupov `out/*.json` (prepis zo zbierky „biochem 8 možnosti“ v `sources/testy-mix/`, kľúč overený v učebniciach a nezávislou slepou kontrolou `verify/`). Súbory nesú značku `generator`; skript neprepíše cudzí súbor. Kľúč je porovnaný aj s kľúčom autorov v `sources/testy-mix/…/cvicne otazky.pdf` (typový prepis tej istej zbierky, S/N na konci; energetické bilancie podľa starého prepočtu) a so slepou kontrolou Codexom; rozdiely sú v poli `source.crossCheck` a vo vysvetlení. Otázky s neistým kľúčom majú vo vysvetlení upozornenie a zoznam pre kontrolu je v `work/biochemia-8moznosti/review.md`.

Overenie kľúčov pôvodných týždenných testov biochémie je v `work/biochemia-overenie/` (`BRIEF.md`, návrhy `out/tWW.json`, `apply.py` ich zapíše do `testy/Test – WW. týždeň.json` a do podmnožiny „Lipoproteíny bez porúch“: kľúč, `learning` a `source.keyCheck` s pôvodným kľúčom; krížová kontrola s Moodle kľúčmi z `vela random zozbieranych otazok.pdf` a s balíkom Anki `work/biochemia-anki/anki_items.json`). Pôvodné bajty sú v `.local/backups/weekly-before-verify/`.

Testy `testy/Biochémia – WW. týždeň – Otázky z Moodle.json` generuje `work/biochemia-moodle/build.py` z overených `out_a.json`/`out_b.json` (Moodle otázky z `vela random zozbieranych otazok.pdf`, ktoré nie sú v iných testoch; zadanie v `BRIEF.md`). Z `out_skuska.json` (prepis `test skuskovy.pdf`) zostavuje test „Biochémia – Skúškové otázky (týždne 1–12)“; otázky mimo učiva týždňov 1–12 vynecháva.

Filter „Týždeň“ biochémie: polia `sectionLabel`/`section` nastavujú generátory v `work/` a pre ručne pripravené testy `work/biochemia-sekcie/split.py`, ktorý zároveň rozdelil „Test – Na zaradenie.json“ podľa overených týždňov (`work/biochemia-overenie/out/t13.json`, `suggestedWeek`) do testov „Biochémia – WW. týždeň – Ďalšie otázky“; presunuté otázky majú `source.movedFrom`. Záloha pred rozdelením je v `.local/backups/biochem-sections/`.

Stránky na čítanie biochémie `testy/assets/biochemia-wNN-citanie.html` (týždne 1–12) vznikajú v `work/biochemia-citanie/` (zadanie v `BRIEF.md`): výťah zo skrípt so stranami, vložené SVG z úloh na písanie a upozornenia na rozpory kľúčov. Generátory testov 8 možností a úloh na písanie im pridávajú `studyMaterial`.

Úlohy na písanie biochémie pre týždne 7–12 a mimo týždňov majú prekreslené riešenia: `work/biochemia-kreativne/chem.py` kreslí vzorce a reakcie do SVG, zadania s odpoveďou, „Prečo“ a zdrojom sú v `work/biochemia-kreativne/v2/tasks_*.py` a `v2/build.py` (beží v dočasnom kontajneri s RDKit) zapisuje `testy/assets/bio-<kľúč>.svg` a príslušné testy `selfcheck`. Pokrýva všetky týždne 1–12, úlohy z kariet aj zo zošita (s. 42–61, prepis v `v2/notebook_tasks.json`); cukry a nukleotidy kreslí `Haworth`. Pôvodné strany `kreativne-sNN.jpg` už žiadny test nepoužíva, zostávajú v `testy/assets/` ako história.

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
