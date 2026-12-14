---
title: "Týden čtyřicátý - REN rozšiřuje parcelní agendy, MAT propojuje registry a platby"
date: 2026-12-13
week: "Týden čtyřicátý"
period: "07. 12. 2026 - 13. 12. 2026"
tags:
  - post
  - neo-hef
  - historie
  - tyden
layout: layouts/post.njk
lang: cs
translationKey: neo-hef-2026-w50
summary: "Začíná období dovolených a další pravidelné zprávy přineseme až 4. ledna 2027. Do konce roku plánujeme především vydání beta verzí UIR (územní identifikační registr), ROB (registr obyvatel) a SAU (správa aplikací a uživatelů) pro pilotní testování. Tento týden přinesl rozšíření parcelních agend REN (registr nemovitostí), propojení registrů a plateb v MAT (matrika) a návrh plánu migrace MTZ (sklady)."
---

## Shrnutí pro netechnické čtenáře

Ve čtyřicátém týdnu projektu NEO_HEF pokračoval tým HAIFA v propojování převedených funkcí do celých pracovních postupů. **REN (registr nemovitostí) rozšířil práci s parcelami o zjednodušenou evidenci, údaje o bonitě a souhrnné přehledy pozemků.** U těchto částí už proběhlo přímé porovnání nové a původní aplikace, včetně ovládání a tiskových výstupů.

**MAT (matrika) pokročil v napojení na základní registry a v návaznosti úředních úkonů na platby a tisk dokladů.** Důležité je, aby spolu jednotlivé části správně spolupracovaly: například aby chyba tisku nezrušila již zaznamenanou úhradu. Automatické kontroly tyto vazby ověřují; jejich vyzkoušení se skutečnými navazujícími systémy zůstává další etapou.

U **MTZ (sklady)** navázal na rozbor původního programu návrh implementačního plánu. Rozděluje budoucí migraci do třiceti kroků a je připravený ke schválení. Projekt tak vedle rozpracovaných modulů připravuje i další převod.

## Co se stalo

Týden od 7. do 13. prosince 2026 posunul REN k dalším uceleným parcelním agendám a MAT k ověřování vzájemně propojených částí aplikace.

### REN zapojuje zjednodušenou evidenci parcel

Na soupisy a výběry z minulého týdne navázalo **deset položek nabídky zjednodušené evidence**. Zpřístupňují jednotlivou parcelu, srovnání s katastrem nemovitostí, parcely na listu vlastnictví, přehledy podle původu i výběr skupiny parcel.

Živé porovnání s původní aplikací zahrnulo otevření těchto agend, vnitřní tlačítka a dialogy i navazující sestavy. Ověřilo také situaci, kdy pro dané katastrální území nejsou ve zjednodušené evidenci žádné údaje a příslušná nabídka má zůstat nepřístupná. Nalezené chyby nové aplikace byly opraveny; zbývající rozdíly jsou popsané v registru odchylek.

Pro uživatele je významné, že se převádí celá cesta od výběru evidence přes dohledání parcely až k výstupu. Tato část REN má doložené provedení a porovnání, zatímco formální převzetí a migrace celého modulu pokračují.

### REN přidává bonitu a souhrnné přehledy pozemků

Dalších sedm položek nabídky propojuje údaje o bonitě parcel, sumarizace za katastrální území či okres a úhrnné hodnoty druhů pozemků. Vedle jednotlivých nemovitostí tak REN rozšiřuje i pohled na území jako celek.

Také zde proběhlo živé srovnání obou aplikací. U souhrnných sestav se porovnávaly řádky výstupů pro katastrální území i okres; po vynechání proměnlivého data tisku se kontrolované výstupy shodovaly. Převod těchto přehledů je důležitý pro práci, při níž nestačí otevřít detail jedné parcely, ale je potřeba získat souhrn nad větším souborem údajů.

### MAT propojuje základní registry a pokladní postupy

U základních registrů se podařilo automaticky ověřit společné zapojení čtyř matričních knih a detailu **VIL (vidimace a legalizace)**. Kontroly doložily, že tyto části používají společné připojení a služby pro dotazy do registrů. Živé ověření komunikace se skutečnými registry je předané do navazující kontrolní etapy.

V pokladních postupech VIL pokračovalo propojení s Pantheonem. Integrační kontroly sledovaly cestu od příkazu v knize přes vytvoření dokladu a místní záznam úhrady až k automatickému nebo opakovanému tisku. Zahrnovaly i selhání zápisu a situaci, kdy se tisk nezdaří až po uložení úhrady.

Tyto testy používají skutečné aplikační příkazy, ale vnější systém a další vstupy nahrazují testovacími adaptéry. Dokládají tedy chování propojeného kódu; ověření skutečného přenosu a jeho dopadů v obou systémech ještě navazuje.

### MAT má vstupní automatické ověření pro další integrační práci

Po zapojování jednotlivých částí proběhl souhrnný běh vývojářských a architektonických testů. **Úspěšně skončilo 26 907 testovacích variant, žádná neselhala a 25 nebylo provedeno.** Běh zahrnoval MAT i vybrané kontroly sdílených služeb a souvisejících modulů.

Výsledek poskytuje ověřený výchozí stav pro další integrační práci. Má přitom konkrétní rozsah: některé kontroly vyžadující živou databázi byly z tohoto běhu vyřazeny a samostatně pokračují živé průchody aplikací. Nejde proto o oznámení dokončení MAT, ale o důležitý podklad pro další ověřování celku.

### MTZ má návrh plánu migrace

Pro MTZ vznikl kompletní návrh implementačního plánu rozdělený do **třiceti kroků**. Navazuje na rozbor původního zdrojového kódu a určuje, co převést, v jakém pořadí a jak zachování chování ověřit.

Plán prošel kontrolami jednotlivých kroků i jejich návazností a je vedený jako návrh ke schválení. Dosud otevřené otázky mají vlastní úlohy pro došetření. Je to posun od mapování původního programu ke konkrétnímu zadání migrace; samotnou realizaci MTZ tento milník ještě neznamená.

[Zpět na hlavní stránku]({{ lang | homeUrl | url }})
