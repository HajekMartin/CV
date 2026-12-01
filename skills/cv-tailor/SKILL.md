---
name: cv-tailor
description: Udržuje komplexní hlavní CV, profesní profil a projektové podklady pro případné portfolio Martina Hájka a připravuje z nich specializované životopisy, průvodní a motivační dopisy (cover letter) a medailonky pro konkrétní firmy. Použij pro jeho profesní podklady, výběr doložených zkušeností a odevzdání výstupů v tomto repozitáři.
---

# CV Tailor — Martin Hájek

Před obsahovou prací přečti celý [profesní profil](references/professional-profile.md). Obsahuje úplný inventář znalostí, pracovní a akademické zkušenosti, zdroje tvrzení i otevřené otázky. Kontakty načítej z kořenového `info.tex`, včetně GitHubu. Nová přímá potvrzení uživatele mají přednost před historickými CV.

Při každé nové přihlášce před úpravou CV přečti a dodržuj celý [postup přihlášky, kontroly duplicit a uložení inzerátu](references/application-workflow.md). Lokální větev může vzniknout před kontrolou. Porovnej obsah nového inzerátu s ostatními přihláškami stejné firmy podle `application.json` i README; při duplicitě nebo nevyřešené nejistotě zastav a oznam důvody, bez pushnutí. Původní znění nabídky ukládej do `application.json` jako `job_posting` podle uvedeného formátu, bez vlastního výkladu nebo domýšlení.

V profesním profilu je také vlastní rozpracovaný open source projekt **Codex Powerline** pod organizací [powerline-dev](https://github.com/powerline-dev). Pro nabídky zaměřené na vývoj, AI nástroje nebo ukázky práce zvaž stručnou zmínku s odkazem. Podrobnosti a hranice tvrzení čti v části „Vlastní open source projekt Codex Powerline“ profesního profilu.

## Hlavní CV a specializované verze

`main` obsahuje komplexní hlavní CV: profesní profil, zaměstnání a konkrétní činnosti, vzdělání, všechny potvrzené technologické oblasti, AI zaměření, jasně označené základní znalosti a jazyky. Výchozí PDF neobsahuje samostatné portfolio projektů. Je to obsahový základ pro další přihlášky. Udržuj jej ucelený, věcný a profesionální; délku řeš čitelnou sazbou a uspořádáním, ne vynecháním podstatných zkušeností nebo drobným písmem.

Pro konkrétní firmu vyber a seřaď relevantní zkušenosti z hlavního CV a profilu. Uprav úvod, důraz pracovních bodů, výběr technologií a případný motivační dopis podle nabídky. Zachovej doložená fakta a požadovaný jazyk. Specializovaná verze může být kratší; úzké zaměření jedné přihlášky nepřenášej zpět do `main`.

Projektové podklady jsou uložené pro nabídky, které požadují portfolio. V takovém případě vyber relevantní příklady do odpovědi nebo samostatného přehledu: účel, osobní role, doložený kontext a u veřejných kurzových ukázek odkaz na repozitář. Rozlišuj pracovní projekty KAMAX a učební příklady Hugging Face/Laba. Volitelnou sazbu poskytuje `portfolio.tex`, který výchozí `body.tex` nenačítá. Portfolio připoj přímo do CV pouze na výslovné zadání uživatele. Zdroj faktů a omezení rolí zůstává v profesním profilu. Tuto preferenci uživatel výslovně upřesnil 2026-11-19.

## Oblasti, které má profil pokrývat

- **Vývoj:** full-stack podnikové aplikace v C#/.NET, TypeScriptu, Reactu a Angularu; interní systémy kvality a výrobní logistiky, REST API a databáze. Další potvrzené backendové a frontendové technologie vybírej z inventáře v profilu.
- **Integrace a provoz:** MES, SAP, SharePoint, autentizace, GitLab a GitLab CI/CD, IIS, Docker a Linux. Odděluj doloženou pracovní činnost od obecné znalosti nástroje.
- **Pracovní portfolio:** Smart Shopfloor hostovaný v AWS — přizpůsobení a zavedení v KAMAX Turnov, MES integrace; obměna MES — člen projektového týmu; mezinárodní .NET aplikace — spolupráce s IT týmy v Německu na vývoji a integraci pro závody TUR. Přesné role a hranice tvrzení jsou v profesním profilu.
- **Mezinárodní projekty:** spolupráce s IT týmy v Německu na vývoji .NET řešení a integraci pro závody TUR, pracovní komunikace v angličtině, u vybraných projektů vedení.
- **Koordinace dodavatele v KAMAX:** komunikace s externím partnerem, kontrola postupu a řešení otevřených bodů v týdenních sprintech. Konkrétní kontext je zavádění MES na platformě Ignition; podle nabídky lze zdůraznit platformu, nebo obecnější koordinaci dodávky softwaru.
- **AI:** zájem o AI, LLM API a prompt engineering, propojování LLM s aplikacemi a nástroji, MCP servery a obecné principy návrhu AI agentů. AI agents/MCP/smolagents je společně hodnocená položka. LangChain a LangGraph uživatel nově uvedl mezi AI znalostmi 2026-11-16, bez samostatného hodnocení hloubky nebo pracovního použití. Akademický kontext tvoří neuronové sítě v bakalářské práci a predikce výroby FVE v diplomové práci.
- **Vzdělání a jazyky:** Aplikovaná informatika na TUL, Ing. s vyznamenáním; čeština rodilá, angličtina B2 s pracovní komunikací. Uživatel B2 výslovně potvrdil 2026-11-16 jako vlastní hodnocení. Úroveň němčiny ani oficiální jazyková certifikace potvrzené nejsou.

## Úroveň a přesnost tvrzení

- YES potvrzuje znalost nebo používání, nikoli automaticky profesionální praxi, senioritu, počet let nebo dokončený projekt.
- Java je doložená pouze ve školních projektech; Python ve školních projektech a AI kurzech podle přímého upřesnění 2026-11-16. Neuváděj u nich pracovní praxi ani dobu používání bez dalšího potvrzení. Od 2026-11-19 jsou doložené kurzové repozitáře Hugging Face a Laba; použij konkrétní příklady z profilu v kurzovém kontextu. Komerční AI projekt zatím potvrzený není.
- BASICS vždy označ jako základní znalost. NO neuváděj jako dovednost. Zachovej společně hodnocené skupiny; neodvozuj zvláštní úroveň každé dílčí technologie.
- Aktuální zaměstnání KAMAX uživatel potvrdil 2026-11-16 a odkázal na chronologii profilu: 06/2022–08/2024 a 01/2025–dosud, ioLabs 09/2024–11/2024. Období KAMAX neslučuj do nepřetržitého zaměstnání.
- Koordinace sprintů není důkazem formální role Scrum Master, Product Owner či Project Manager. Koordinace zavádění Ignition nedokládá jeho programování, administraci ani architektonickou odpovědnost.
- Znalosti AI a akademické práce nedokládají komerční AI projekt nebo produkční nasazení. AWS, Azure a společná položka Azure AI/AWS Bedrock zůstávají BASICS.
- U Smart Shopfloor je AWS doložený jako prostředí aplikace. Potvrzená role se týká přizpůsobení, zavedení používání a MES integrací; nevyvozuj z ní správu cloudové infrastruktury ani vyšší obecnou úroveň AWS.
- Nepřidávej výsledkové metriky, certifikace, absolvovaná školení ani rozsah odpovědnosti bez podkladu. Pokud je cílový výstup potřebuje, upřesni konkrétní chybějící údaj s uživatelem a pokračuj v podložených částech.

## Kontrola přihlášky a cover letter

Při přípravě přihlášky otevři nabídku a zkus tlačítko „Odpovědět“, „Apply“ nebo obdobný vstup do přihlášky. Prohlédni přihlašovací formulář včetně případného přesměrování na kariérní portál firmy. Zjisti, zda obsahuje pole pro průvodní či motivační dopis, zprávu zaměstnavateli nebo přílohu cover letteru a zda je povinné či volitelné. Jde o prohlídku formuláře bez odeslání přihlášky.

Projdi celou dostupnou stránku odeslání přihlášky: pokyny u polí, doplňující otázky, povinná i volitelná pole, požadované přílohy a omezení délky či formátu. Pokud má formulář více kroků, prohlédni dostupné další kroky pouze tehdy, když přechod neodesílá přihlášku ani neukládá osobní údaje. Nepřístupné kroky označ jako neověřené.

Konkrétní požadavky zaměstnavatele na obsah dopisu (například odpověď na otázku, důvod zájmu, odkaz na práci nebo uvedení určité informace) zapracuj přímo do cover letteru, pokud pro ně existuje doložený podklad. Údaje nebo odpovědi požadované v jiném poli připrav samostatně pro toto pole; samotná zmínka v dopisu nenahrazuje samostatnou odpověď či přílohu. Požadované ukázky práce vybírej podle pravidel portfolia, bez automatického přidání portfolia do CV.

Pokud údaj chybí nebo vyžaduje osobní rozhodnutí (například očekávaná mzda, termín nástupu či souhlas), nevymýšlej jej. Při předložení výsledku konkrétně uveď pole nebo požadavek a co potřebuješ doplnit od uživatele; na nezbytné údaje se zeptej a mezitím pokračuj v ostatních podložených částech. Stručně shrň zjištěné zvláštní požadavky a jejich splnění, chybějící podklady i omezení kontroly. Bez ověření netvrď, že formulář další požadavky nemá. Tuto podrobnější kontrolu uživatel požadoval v chatu 2026-12-01.

Pokud formulář takové pole obsahuje, automaticky připrav dopis podle následující části, i když jej uživatel samostatně nezadal a pole je volitelné. Dopis připrav také při výslovném požadavku v inzerátu nebo od uživatele. Délku a styl zvol samostatně podle výchozí preference a konkrétní nabídky; rutinně se na ně neptej. Pokud dopis nepožaduje nabídka, formulář ani uživatel, automaticky jej nevytvářej. Je-li nabídka neaktuální, formulář za přihlášením nebo technicky nedostupný, sděl konkrétní omezení a netvrď, že jsi ověřil jeho obsah. Při výslovné žádosti o dopis pokračuj podle ní.

## Cover letter na požádání

Dopis vytvářej na výslovné požádání uživatele či zaměstnavatele v inzerátu nebo po zjištění příslušného pole v přihlášce, samostatně nebo spolu s CV. Výchozí preference pro všechny přihlášky je **úplně krátký, převážně věcný dopis**: nejvýše 5 vět těla, které propojí nejrelevantnější doložené zkušenosti s potřebami pozice. Oslovení, podpis a závěrečný LinkedIn se do limitu nepočítají. Délku a styl vol samostatně bez dotazu uživateli. Výslovné zadání uživatele a konkrétní požadavky nabídky či formuláře na obsah nebo rozsah mají přednost; samotný dojem z firmy není důvodem pro prodloužení dopisu.

Před psaním zvaž zaměření firmy, produkt či poslání, náplň role a tón inzerátu. Pokud z nich plyne konkrétní důvod zájmu, který odpovídá potvrzeným zájmům nebo zkušenostem uživatele, můžeš v rámci krátkého dopisu přidat jednu stručnou motivační větu. Výslovnou otázku zaměstnavatele na motivaci zodpověz přímo. U vedoucích rolí použij také následující pravidlo; u ostatních rolí bez konkrétního důvodu k motivaci zachovej čistě věcný text. Styl přizpůsob konkrétním podkladům, nikoli stereotypu o velikosti nebo odvětví firmy; vynech obecnou chválu a domnělé osobní motivace. Volbu stručně vysvětli při předložení hotového dopisu, bez předchozího schvalování.

**Vedoucí, manažerské a projektově řídicí pozice:** pokud náplň zahrnuje vedení lidí, projektů nebo širší odpovědnost za provoz, piš o něco sebevědoměji. Rozhoduj podle skutečných odpovědností, nikoli jen názvu pozice. Propoj doložené zkušenosti se záměrem převzít širší odpovědnost a s uživatelem potvrzenou důvěrou, že tuto roli zvládne. Používej přímé formulace, například „Chci převzít odpovědnost za…“ nebo „Na těchto zkušenostech chci stavět při…“, vždy doplněné podle konkrétní nabídky. Nezačínej omluvou za chybějící manažerský titul a automaticky nezdůrazňuj nesplněné požadavky ani uživatele neoznačuj za nevhodného kandidáta. Pokud zaměstnavatel výslovně žádá odpověď na konkrétní zkušenost, odpověz pravdivě podle podkladů; chybějící údaj si vyžádej. Sebevědomý tón nesmí vytvářet nedoložené zkušenosti s vedením lidí, rozpočty nebo výsledky. Zachovej výchozí limit 5 vět a pravidla určující, kdy dopis vzniká. Tuto preferenci uživatel výslovně potvrdil v chatu 2026-12-01; zdrojem motivace a vlastního přesvědčení je profesní profil.

Příklad tónu pro odpovídající nabídku: „V KAMAX samostatně vedu vývojové projekty a koordinuji externího dodavatele. Na těchto zkušenostech chci stavět v roli s širší odpovědností a věřím, že ji zvládnu.“ Příklad není povinná šablona.

Tuto trvalou preferenci uživatel výslovně doplnil v chatu 2026-12-01; nahrazuje původní povinné dotazování na délku a styl z 2026-11-16. Následující varianty slouží pro výslovné zadání nebo konkrétní požadavky zaměstnavatele:

| Délka | Rozsah |
| --- | --- |
| Úplně krátká | Nejvýše 5 vět těla dopisu; stručné a přirozeně dlouhé věty. Oslovení, podpis a závěrečný LinkedIn se do limitu nepočítají. |
| Střední | Přibližně 150–220 slov těla dopisu ve 3–4 krátkých odstavcích. |

Jiný výslovně zadaný limit má přednost.

| Styl | Důraz |
| --- | --- |
| Motivační | Proč mě zajímá daná role a její zaměření, kam se chci profesně posunout a čím mohu přispět. Motivaci opři o uživatelem uvedené zájmy a doložené zaměření pozice. |
| Věcný | Konkrétní požadavky nabídky spoj s relevantními, doloženými zkušenostmi a jejich přínosem pro práci. |
| Kombinovaný | Krátká konkrétní motivace a několik nejrelevantnějších zkušeností. Použij, pokud ji odůvodňuje konkrétní nabídka a potvrzené zájmy uživatele. |

Firmu, pozici a kontext načti z aktuální přihlášky; jazyk přebírej z `application.json`, pokud uživatel nepožádá o jiný. Pro každou délku i styl platí stejná pravidla důkazů jako pro CV. Nezaměňuj zájem o oblast nebo znalost frameworku za pracovní zkušenost. U motivačního stylu nevymýšlej osobní příběh, dlouhodobý vztah k firmě ani její kulturu. Věcný styl může být plynulý text; nemusí mít podobu seznamu.

Na úplný konec **každého** dopisu, za podpis, vždy přidej samostatný řádek `LinkedIn: https://www.linkedin.com/in/<mylinkedin>/`. Hodnotu `mylinkedin` načti z `info.tex`; aktuálně odpovídá profilu `hajek-martin`. V souboru zachovej úplnou URL, v chatu může být klikací. Za tento řádek už nepatří další obsah dopisu.

Hotový text předlož v chatu ke snadnému zkopírování a ulož ve větvi dané přihlášky jako `output/Cover-Letter-Martin-Hajek-<větev>.txt`. PDF připrav, pokud jej uživatel požaduje. Dopis ani volby a odpovědi z chatu nekopíruj do README. Před odevzdáním ověř rozsah, styl, doloženost tvrzení, jazyk a závěrečný LinkedIn. Pravidla odevzdání uživatel doplnil 2026-11-16; výchozí délku a samostatnou volbu stylu upřesnil 2026-12-01.

## Větev a popis pozice

Novou přihlášku zakládej z aktuální lokální `main`; zachovej rozpracované změny. Použij `python3 scripts/cv.py new --company "Firma" --position "Pozice" --job-url "https://example.com/pozice"`, případně úlohu **CV: Nová přihláška** ve VS Code. Odkaz na inzerát je volitelný. Osobní zadání z chatu slouží k práci s CV a nekopíruje se do README.

Před založením proveď `git fetch --prune origin` a ověř, že lokální `main` obsahuje aktuální `origin/main` i dokončené místní úpravy šablony. Pokud zaostává, aktualizuj ji fast-forwardem v jejím vlastním worktree; rozchod historie vyřeš se zachováním změn před založením přihlášky. Samotný fetch uvnitř `scripts/cv.py new` lokální `main` neaktualizuje. Toto pravidlo platí i při spouštění z jiné větve nebo Orca worktree. Existující přihláška zůstává ve své větvi.

Větev pojmenuj podle firmy, malými písmeny bez diakritiky, s pomlčkami místo mezer. Další přihlášky do stejné firmy čísluj `firma-2`, `firma-3` atd., i při stejném názvu pozice. Lokální větev může vzniknout před kontrolou; před tvorbou CV ale musí projít obsahovým porovnáním podle postupu výše. Číslování samo duplicitu neodhaluje. Úpravy již existující přihlášky zůstávají v její větvi; nalezení duplicity nové přihlášky však není pokynem k úpravě původní. Pozici nepřidávej do názvu větve.

README dané větve obsahuje veřejný popis pozice, odkaz na nabídku a základní údaje: firmu, pozici, jazyk CV, větev a odkaz na PDF. Neuváděj osobní prompt, citace z chatu, doplňující odpovědi ani interní poznámky o kandidátovi nebo tvorbě CV. `application.json` musí odpovídat skutečné větvi a jazyku verze.

## Sazba, kompilace a odevzdání

Používej profesionální sazbu s dobře čitelným písmem a výraznější barevnou hierarchií. Aktuální návrh má tmavě modrou hlavičku, tyrkysové akcenty a světlé modré podklady znalostí. Uživatel požádal o živější vzhled místo převážně šedé sazby. Technologie, AI a základní znalosti spoj do jedné sekce „Technické znalosti“. Rozvrhni ji do textových řádků: vlevo název oblasti, vpravo seznam technologií. AI je jednou z oblastí vedle backendu, frontendu, databází či cloudu. Základní úroveň označ přímo u konkrétní technologie nebo společně hodnocené skupiny; nevytvářej samostatnou sekci základních znalostí. Technologické ikony a svislé oddělovače uživatel odmítl jako nepřehledné. Text musí jít z PDF kopírovat. Nepřidávej neověřená procenta znalostí ani hodnoticí pruhy.

Do výchozího profesního CV nezařazuj fitness, posilovnu ani obecné sportovní zájmy. Uživatel je 2026-11-16 označil za zbytečné pro tento výstup; historický údaj může zůstat v podkladech. Zájmy přidávej, pokud je uživatel znovu požaduje nebo mají konkrétní vztah k přihlášce.

Uživatelem dodaný portrét je v `assets/images/picture.png`. Hlavní CV používá větší obdélník na výšku vpravo v barevné hlavičce, s bílým rámečkem. Uživatel preferuje menší přiblížení s prostorem kolem hlavy a ramen a ořez zejména po stranách. Ořez je řešený viewportem v LaTeXu; nepřepisuje zdrojový obrázek ani nedeformuje proporce. Při odvozování verzí zachovej cestu, společné zarovnání a dostatek místa pro text hlavičky.

Osobní GitHub v kontaktech vede na profil uživatele. Odkaz v patičce vede na **repozitář v aktuální větvi**, například `https://github.com/HajekMartin/CV/tree/firma-2`. Nesmí vést přímo na PDF. Generuje jej build skript z Git větve a `origin`.

Po úpravě CV spusť `python3 scripts/cv.py build` nebo výchozí build úlohu ve VS Code. Prohlédni všechny stránky PDF v `output/`, ověř text, diakritiku, přetečení a oba GitHub odkazy. PDF patří do stejné verze jako zdroje a README; `.build/` je dočasná. Odevzdej odkaz na hotové PDF a stručně popiš změny a ověření.

Push prováděj až na konci dokončené a ověřené práce. Potom vždy commitni změny patřící k úloze a pushni aktuální větev na `origin`; pro novou větev použij `git push -u origin <větev>`. Zastavení kvůli duplicitě, nejistotě nebo chybějícím podkladům není dokončená přihláška a nepushuje se. Zahrň výsledné PDF a případný dopis spolu se zdroji, `application.json` s převzatým inzerátem a README, nikoli dočasné soubory nebo nesouvisející změny uživatele. Totéž platí pro dokončenou údržbu šablony a pravidel na `main`. Výslovný pokyn uživatele nepushovat má přednost. Nepoužívej force push, přihlášky neslučuj do `main` a ověř úspěch pushnutí; selhání výslovně oznam. Tento postup uživatel potvrdil v chatu 2026-12-01.

## Údržba podkladů

Nové výslovné údaje uživatele zapisuj do profilu s datem a původem. Odděluj hodnocení znalosti od konkrétního použití. Odvozené nové CV není nezávislým důkazem pro tvrzení v profilu; uchovávej původ historických podkladů. Nové údaje o projektu nepřepočítávají původních 50 technologických odpovědí, pokud uživatel výslovně nemění hodnocení.
