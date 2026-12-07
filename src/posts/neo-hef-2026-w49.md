---
title: "Týden devětatřicátý - ROB uzavírá závěrečné vyhodnocení, REN a MAT propojují další agendy"
date: 2026-12-06
week: "Týden devětatřicátý"
period: "30. 11. 2026 - 06. 12. 2026"
tags:
  - post
  - neo-hef
  - historie
  - tyden
layout: layouts/post.njk
lang: cs
translationKey: neo-hef-2026-w49
summary: "ROB uzavřel otevřené body závěrečného reportu shody s původní aplikací a předává výsledky navazujícímu QA. REN rozšířil soupisy a výběry parcel, MAT (matrika) pokročil v tiscích a exportu eMatriky. U MTZ (sklady) a RUV (rozpočet) začal rozbor původního kódu jako příprava migrace."
---

## Shrnutí pro netechnické čtenáře

V devětatřicátém týdnu projektu NEO_HEF dospěl **ROB (registr obyvatel) k uzavření otevřených bodů závěrečného reportu shody s původním programem**. Tým má doložené pokrytí požadavků testy i výsledky cíleného ověřování. Je to další krok v přípravě modulu pro zákaznické testování, o které jsme psali minulý týden. Navazující kontroly kvality pokračují. **Na příští týden je plánováno vydání beta verzí ROB, SAU (správa aplikací a uživatelů) a UIR (územní identifikační registr) pro pilotní testování.** Zpřístupnění této trojice modulů zákazníkům k testování je obsahem závazku pro čtvrtý kvartál roku 2026.

**REN (registr nemovitostí) rozšířil práci s parcelami od jednotlivých evidencí k soupisům a výběrům.** Uživatel tak získává další cesty, jak dohledat potřebné nemovitosti a připravit z nich přehled nebo tiskový výstup.

V MAT (matrika) se propojují doklady, jejich tisk a elektronické výstupy. U exportu eMatriky prošlo automatizované ověření celé cesty od spuštění exportu po vytvoření souboru a odpovídající změny v databázi. Živé porovnání některých postupů s původní aplikací ještě čeká na tým kvality.

Do přípravy migrace vstoupily také **MTZ (sklady) a RUV (rozpočet)**. U obou modulů začal rozbor původního kódu, který má zmapovat jejich funkce, pravidla a návaznosti jako podklad pro plánování převodu.

## Co se stalo

Týden od 30. listopadu do 6. prosince 2026 zachycuje několik souběžných fází práce týmu HAIFA na projektu NEO_HEF. ROB soustředil výsledky migrace do závěrečného vyhodnocení. V REN a MAT pokračovalo spojování převedených funkcí do pracovních postupů, které uživatel potřebuje od otevření agendy až po výstup. MTZ a RUV zahájily přípravu rozborem původního kódu.

### ROB uzavírá otevřené body závěrečného reportu

Na konci listopadu vznikl závěrečný report porovnání ROB s původní aplikací. Opakované vyhodnocení z 2. prosince už uvádí uzavření všech čtyř dříve otevřených bodů reportu. Závěrečný krok implementačního plánu je označen jako dokončený.

Kontroly ověřily, že požadavky vedené v plánu mají dohledatelné testy a že evidence odchylek odpovídá jejich pokrytí. Sestavení aplikace proběhlo bez chyb a cílené sady ověřily mimo jiné start programu a práci s oddělenými kopiemi testovací databáze. Pro převzetí modulu je podstatné, že výsledky jsou propojené s konkrétními požadavky a doloženými měřeními.

**Uzavření reportu má přesně vymezený rozsah.** Část výsledků průchodů uživatelským rozhraním pochází z dřívějších běhů a předchází posledním úpravám aplikace. Report to výslovně rozlišuje a navazující práce QA zahrnuje aktualizaci testů a další ověřování. Tento milník proto sám o sobě neoznamuje zahájení zákaznického testování ani ostrého provozu.

### REN přidává soupisy a podrobnější výběry parcel

Na hlavní evidence nemovitostí z minulého týdne navázalo zapojení soupisů do nabídky aplikace. Devět položek menu zpřístupňuje soupisy parcel podle skupin a čísel i přehledy domů, staveb a garáží. U těchto cest proběhlo živé porovnání nové a původní aplikace nad testovací databází, včetně návazností a výstupů v rozsahu dané úlohy.

Další práce se soustředila na běžné a speciální výběry parcel. Přibyly výběrové dialogy, práce s uloženými podmínkami, třídění a zobrazení výsledků s navazujícími sestavami. Smyslem je umožnit uživateli sestavit přehled podle konkrétního zadání a pokračovat z výsledku k detailu či tisku.

Rozsah ověření se mezi částmi liší. Soupisy už mají doložené živé průchody; u nových výsledkových oken speciálních výběrů jsou připravené cílené testy a živé ověření navazuje v dalším kroku. REN tak rozšiřuje použitelné agendy, zatímco převod celého modulu pokračuje.

### MAT propojuje tisk dokladů a elektronické výstupy

U tisků matričních dokladů pokračovalo ověřování po zapojení do aplikace. Cílené testy kontrolují volbu sestavy, předávání údajů, náhledy, storno a chybové situace pro čtyři matriční knihy i duplikáty. U výstupů do Wordu zahrnují také výběr úložiště a návaznost na evidenci vydaných dokladů. Provozní porovnání se skutečným Wordem, Crystal Reports a původní aplikací je předané QA.

U eMatriky prošlo všech **24 případů integračního ověření exportu**. Testy sledovaly cestu od tlačítka přes výběr knihy a vytvoření souboru až po kontrolu jeho struktury a zápis verze exportu do databáze. Pokrývaly čtyři knihy ve třech etapách exportu, ale také prázdný výběr, zrušení operace a vybrané chybové situace.

To dokládá propojení důležitých částí exportu. Živé ovládání na obrazovce a úplné porovnání výstupů s původním programem však zůstávají samostatnými kontrolami. Pro další postup MAT je právě ověření těchto souvislých cest zásadní: správný výsledek musí vzniknout nejen uvnitř jednotlivé funkce, ale i při běžné práci uživatele.

### MTZ a RUV zahajují rozbor původního kódu

U modulů **MTZ (sklady) a RUV (rozpočet)** začala fáze *code-dissection*, tedy systematický rozbor původního zdrojového kódu. Jejím účelem je popsat skutečné chování aplikací: jaké funkce nabízejí, jak pracují s daty a na které další části systému navazují.

Tento rozbor vytváří podklady pro plán migrace a následné ověřování shody nové aplikace s původní. Oba moduly jsou tak na začátku přípravy převodu; v této fázi se teprve mapuje, co bude potřeba zachovat a převést.

[Zpět na hlavní stránku]({{ lang | homeUrl | url }})
