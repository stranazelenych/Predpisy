# Předpisy Strany zelených

Historie vnitrostranických předpisů Strany zelených: stanov, řádů, etických
kodexů a směrnic. Každý předpis má vlastní složku a každé jeho přijaté znění je
jeden commit s datem přijetí, takže je vidět, co se kdy změnilo.

| Předpis | Složka | Počet verzí | Období |
|---|---|---:|---|
| Stanovy | [`stanovy/`](stanovy/) | 17 | 2002-05-14 – 2025-12-13 |
| Etický kodex pro přijímání darů | [`eticky-kodex-dary/`](eticky-kodex-dary/) | 1 | 2011-09-13 |
| Etický kodex zvolených zastupujících | [`eticky-kodex-zastupujicich/`](eticky-kodex-zastupujicich/) | 2 | 2017-05-28 – 2023-11-26 |
| Hospodářský řád | [`hospodarsky-rad/`](hospodarsky-rad/) | 11 | 2010-01-09 – 2025-12-24 |
| Jednací řád | [`jednaci-rad/`](jednaci-rad/) | 14 | 2010-01-09 – 2023-11-26 |
| Řád odborných sekcí Strany zelených | [`rad-odbornych-sekci/`](rad-odbornych-sekci/) | 2 | 2006-01-15 – 2011-11-27 |
| Řád primárních voleb a organizace volební kampaně Strany zelených | [`rad-primarnich-voleb/`](rad-primarnich-voleb/) | 3 | 2021-02-13 – 2023-11-26 |
| Řád vnitrostranického referenda | [`rad-referenda/`](rad-referenda/) | 2 | 2007-11-03 – 2023-02-12 |
| Revizní řád Strany zelených | [`revizni-rad/`](revizni-rad/) | 2 | 2015-11-07 – 2022-11-27 |
| Rozhodčí a smírčí řád | [`rozhodci-smirci-rad/`](rozhodci-smirci-rad/) | 1 | 2006-04-08 |
| Směrnice o proplácení cestovních náhrad | [`smernice/cestovni-nahrady/`](smernice/cestovni-nahrady/) | 2 | 2010-11-01 – 2022-11-27 |
| Směrnice Strany zelených o používání názvu strany, znaku a loga SZ | [`smernice/nazev-znak-logo/`](smernice/nazev-znak-logo/) | 1 | 2009-02-23 |
| Směrnice pro oběh a přezkušování účetních dokladů | [`smernice/obeh-dokladu/`](smernice/obeh-dokladu/) | 1 | 2023-11-26 |
| Směrnice o zpracovávání osobních údajů ve Straně zelených | [`smernice/osobni-udaje/`](smernice/osobni-udaje/) | 2 | 2006-01-15 – 2022-11-27 |
| Směrnice k používání rozesílače hlavni-list@zeleni.cz | [`smernice/rozesilac/`](smernice/rozesilac/) | 2 | 2016-11-12 – 2022-11-27 |
| Směrnice pro sestavování rozpočtů a kontroling | [`smernice/rozpocty-kontroling/`](smernice/rozpocty-kontroling/) | 3 | 2010-01-06 – 2022-11-27 |

### Zrušené předpisy

Předpisy, které už neplatí a nemají jednoho nástupce, jsou ve složce
`zrusene/`. Etické kodexy pro jednotlivé funkce nahradil v roce 2023 jediný
etický kodex zvolených zastupujících. Řády primárních voleb pro jednotlivé
volby nahradil v roce 2021 jediný řád primárních voleb. Samostatné jednací řády PSZ, RR a ÚRK
nahradil od roku 2020 Jednací řád SZ.

| Předpis | Složka | Počet verzí | Období |
|---|---|---:|---|
| Etické kodexy pro jednotlivé funkce | [`zrusene/eticke-kodexy/`](zrusene/eticke-kodexy/) | 7 | 2005-10-22 – 2023-11-26 |
| Jednací řády orgánů | [`zrusene/jednaci-rady-organu/`](zrusene/jednaci-rady-organu/) | 9 | 2005-10-04 – 2022-05-28 |
| Řády primárních voleb pro jednotlivé volby | [`zrusene/rady-primarnich-voleb/`](zrusene/rady-primarnich-voleb/) | 11 | 2005-12-03 – 2021-02-13 |
| Směrnice o uplatňování sníženého členského příspěvku | [`zrusene/snizeny-clensky-prispevek/`](zrusene/snizeny-clensky-prispevek/) | 2 | 2010-01-11 – 2018-01-10 |

## Jak historii číst

- **Celá historie jednoho předpisu:** na GitHubu tlačítko *History* u složky,
  nebo `git log -p -- stanovy/`.
- **Historie jednoho článku či paragrafu:** každý článek (`cl-NN.md`) nebo
  paragraf (`par-NN-nazev.md`) je samostatný soubor, např.
  `git log -p --follow -- jednaci-rad/par-13-zapis.md`.
- **Jedno konkrétní znění:** tagy `<složka>/<rok>`, např. `stanovy/2019`;
  má-li předpis v jednom roce více znění, pak `<rok>-1`, `<rok>-2` atd.,
  např. `jednaci-rad/2021-3`.
- **Co se ve straně měnilo najednou:** `git log` celého repozitáře řadí změny
  všech předpisů podle data.

Texty jsou upravené pro porovnávání: každá věta a každý bod výčtu je na
samostatném řádku, takže změna jedné věty se ukáže jako změna jednoho řádku.
Prázdné řádky soubory nemají; zpětné lomítko na konci řádku je zalomení
řádku v Markdownu, aby se věty i na GitHubu zobrazovaly pod sebou.
Proto nejde o úřední podobu předpisu; tou zůstává znění zveřejněné stranou.

## Na co si dát pozor

- **Datum commitu je datum přijetí** (sjezdem, Republikovou radou,
  Předsednictvem). U stanov může registrace na Ministerstvu vnitra přijít až o
  několik měsíců později.
- **Některá znění jsou rekonstruovaná,** protože se nedochovala v úplném
  znění (např. stanovy z let 2004 a 2005, jednací řád z let 2012 a 2014).
  Commit to vždy výslovně uvádí a popisuje, z čeho rekonstrukce vychází.
- **Commity „Přečíslování … (technická revize)“ nemění text,** jen
  přejmenovávají soubory, když novela přečísluje články či paragrafy. Díky tomu
  změna v následujícím commitu ukazuje jen skutečné změny znění.
- **Zrušený předpis má ve složce už jen `00-prameny.md`;** jeho text zůstává
  v historii, např. poslední znění směrnice o sníženém členském příspěvku je
  pod tagem `zrusene/snizeny-clensky-prispevek/2012`. Ve složkách
  `zrusene/eticke-kodexy`, `zrusene/rady-primarnich-voleb`
  a `zrusene/jednaci-rady-organu` je každý předpis
  v jednom souboru a tagy mají tvar `<složka>/<soubor>/<rok>`, např.
  `zrusene/eticke-kodexy/senatora/2015`.
- **Soubory `00-prameny.md` a složka `prameny/`** popisují, z jakých dokumentů
  je historie sestavena.

## Co se nedochovalo

Následující znění zápisy stran dokládají, ale jejich text se v archivu ÚRK
nenašel. Kde to šlo, je znění rekonstruováno ze sousedních znění a doslovných
změn v zápisech (commit to vždy uvádí slovem REKONSTRUKCE); jinak v historii
chybí.

- **Stanovy:** úplná znění z prosince 2004, z roku 2005, z 28. 11. 2015
  a z 24. 1. 2016 (rekonstruována).
- **Jednací řád:** původní znění z 15. 1. 2006 a souvislá znění do roku 2010;
  znění z let 2012 a 2014 jsou rekonstruována.
- **Hospodářský řád:** původní znění z 15. 1. 2006 a souvislá znění z let
  2006–2009.
- **Řád vnitrostranického referenda:** Směrnice vnitrostranického referenda
  (RR 24. 2. 2008), která nahradila řád z roku 2007.
- **Směrnice o proplácení cestovních náhrad:** znění ze 16. 10. 2006.
- **Směrnice k používání rozesílače:** všechna znění před rokem 2016
  (směrnice existovala nejpozději od roku 2005).
- **Směrnice pro sestavování rozpočtů a kontroling:** znění ze 14. 4. 2019
  (rekonstruováno).
- **Směrnice o sníženém členském příspěvku:** původní znění z 6. 1. 2010
  (dochovalo se až po novele z 11. 1. 2010); znění z roku 2012 je
  rekonstruováno.
- **Etické kodexy:** Etický kodex poslance Evropského parlamentu (návrh PSZ
  23. 2. 2009).
- **Řády primárních voleb:** první řád pro volby do Senátu (RR 10. 6. 2006),
  řád pro volby do Evropského parlamentu v roce 2009 (RR 22. 11. 2008)
  a směrnice pro mimořádné volby do Poslanecké sněmovny 2013 (PSZ 2013).
- **Jednací řády orgánů:** Zásady jednání PSZ (do 4. 10. 2005), usnesení PSZ
  14/2013 o jednání PSZ, původní jednací řád ÚRK a jeho změny z 25. 8. 2007;
  pravidla hlasování RR per rollam z 14. 9. 2013 jsou rekonstruována.
- **Mimo tuto sbírku** (jen v zápisech PSZ): směrnice o financování krajských,
  městských a základních organizací (PSZ 2. 12. 2005), směrnice o financování
  krajských volebních kampaní (PSZ 7.–8. 4. 2006) a Organizační řád Hlavní
  kanceláře (PSZ per rollam 30. 7. 2013).
