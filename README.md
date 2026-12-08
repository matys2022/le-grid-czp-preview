# Le Grid
Multiplatformní mobilní aplikace pro výuku a osvojení základů algoritmického a logického myšlení prostřednictvím soustavy dekorativních světelných desek pro děti předškolního a nízkého školního věku. Aplikace se zaměřuje na jednoduchost ovládání a především na výuku v lekcích, které jsou mírně přizpůsobitelné pro dané dítě. 
Hlavním cílem projektu je vytvořit aplikaci a pár ukázkových a testovacích lekcí, kterými děti budou moci procházet a testovat své znalosti. Milníkem v tvorbě projektu je buďto vytvořit novou knihovnu nebo přepsat existující, psanou v programovacím jazyce Python, do programovacího jazyka Kotlin, která bude schopna komunikovat se zmíněnými panely skrze lokální bezdrátovou síť.


## Proč projekt tohoto tématu?
Jelikož jsem nejstarší z mých sourozenců, vždy mne bavilo je učit něčemu novému, co ony ještě neznaly. Mé sestry se vždy věnovaly oborům humanitního rázu, což mne fascinovalo, ale nemohl jsem nikdy pochopit, proč je technika a matematické vědy tak odpuzovaly. Časem, po dlouhých debatách jsme došli k závěru, že vlastně neměli nic ani nikoho, kdo by jim ukázal tu zábavnou a zajímavou stranu těchto zdánlivě velice monotónních, ale jejich světu zastřených věd. Proto když moje paní učitelka, paní Hořeňovská, uvedla, že by teoreticky něco takového rázu bylo možné sestrojit, projekt mě celkem zaujal.

## IoT stránka projektu
Zmiňované panely, se kterými by aplikace fungovala, jsou vyráběny zahraniční firmou LSC Smart Connect, která vyrábí IoT zařízení pro obchodní řetězec s levným zbožím Action. IoT zařízení LSC Smart Connect nejčastěji využívají síťové SOC čínského výrobce Tuya, který tyto out-of-the-box řešení dodává celosvětově. Každý výrobce si proto u firmy Tuya zřizuje developer účty, díky kterým může vyvíjet aplikace přímo pro daný SOC, který do svého produktu implementuje. Toto je velice jednoduché a poměrně i levné řešení pro velké firmy. Bohužel je to devastující pro malé vývojáře, kteří si chtějí vytvořit vlastní aplikaci pro ovládání a komunikaci s těmito zařízeními.


Totiž za základní stupeň, který poskytuje úplně základní balíček nástrojů pro vývoj aplikace, která je schopna komunikovat s jejich SOC moduly, si výrobce účtuje bez rozdílu okolo 3000 dolarů ročně. To je absurdní částka pro kohokoliv, kdo by si takovou aplikaci chtěl sám pro sebe naprogramovat.
Naštěstí Tuya poskytuje také službu Tuya Developer, díky které mohou nezávislí vývojáři, jako jsem já, přistupovat ke svým vlastním zařízením, která využívají Tuya SOC modul. Tato služba dokonce umožňuje programátorům kontaktovat přidaná zařízení ze sítí, k nimž daná IoT zařízení nejsou připojena. To se zdá být jako řešení problému, jenže daná služba je omezená na počet dotazů a zároveň na počet přidaných zařízení. Takže jakmile programátor překročí jeden z těchto limitů, je opět odkázán na platbu 3000 dolarů ročně. Mimo to by samozřejmě byl problém odesílat potenciálně citlivá data ze škol na servery čínské firmy.
Kvůli tomu vzniklo několik projektů s otevřeným kódem, které potřebu čínské autority minimalizují nebo přímo eliminují. Jeden takový projekt je na platformě GitHub známý pod názvem TinyTuya. Právě ten pravděpodobně patří mezi ty nejpokročilejší a nejrozšířenější projekty takového typu. Tento projekt vznikl postupným rozklíčováním komunikace mezi zařízeními a zmíněnými aplikacemi výrobců těchto zařízení. Částečně i propůjčením logiky z placených vývojových nástrojů pro dešifrování zpráv.

Problémem je, že knihovna je psána v jazyce Python, pro který sice existují frameworky, které by umožňovaly komunikaci se zařízeními na lokální síti a zároveň nějakou formu sestavení pro více mobilních platforem, ale nikdy nebyly stoprocentní a mohlo by se stát, že by aplikace na starších zařízeních, která školy často využívají, mohla běžet velice pomalu. V důsledku toho jsem měl dvě možnosti, jak se řídit. První, na první pohled výrazně jednodušší, by bylo spouštět již existující knihovnu jako podslužbu k aplikaci. To by na platformě Android fungovalo celkem v pořádku. Problémem by byla platforma iOS a iPadOS, které spouštění takovýchto podslužeb výrazně omezují na systémové úrovni. Proto jsem se rozhodl pro tu zdánlivě těžší variantu, kdy bych přepsal potřebnou část již existující knihovny do jazyka Kotlin.


## Aplikační stránka projektu
Aplikace měla jen pár požadavků. Především aby fungovala na školních zařízeních a byla jednoduchá pro používání a srozumitelná i pro ty nejmenší děti. Aplikace bude mít tedy jednoduchý, barevný a atraktivní design, který se bude pokoušet dětem přiblížit a zatraktivnit svět informatiky, analytiky a tak trochu přírodních věd.
Úkol aplikace bude tedy dětem poskytnout sadu lekcí, kterými si budou moci volně procházet a učit se to, co by je mohlo zrovna zajímat. Samotné lekce pak budou pojaty jako minihry, kdy dítěti bude představeno ukázkové řešení problému, po kterém se mu zobrazí nový, podobný problém, který bude mít dítě za úkol splnit. Samotné zadání bude zadáváno formou piktogramů, které by v budoucnu mohl správce zařízení přepnout na textové zadání pro starší děti. Taková funkcionalita je v plánu, ale není předmětem tohoto projektu.


---

## Knihovna pro komunikaci s panely
Zmiňovanou knihovnu budu tedy psát v programovacím jazyce Kotlin. Knihovna bude navazovat spojení s panely prostřednictvím TCP spojení, které bude navázáno po vyvolání této akce uživatelem. TCP spojení nebude persistentní, tudíž se při každém požadavku naváže nové. Je to výrazně jednodušší z hlediska architektury, avšak mírně to spomaluje komunikaci. Toto by mohlo být případně předmětem dalšího vylepšení, ale momentálně to není klíčové a proto tímto způsobem ušetřím trochu času.
Při inicializaci zařízení (při registraci zařízení v Tuya Developer portálu), zařízení dostane klíč, kterým se pak veškeré požadavky autorizují. Proto se tento klíč musí odesílat s každým novým požadavkem. Většina implementovaných metod bude bez odpovědi, avšak například pro zjištění aktuálního stavu je nutné odpověď přijímat. Knihovna využívá nativní Kotlin knihovnu Ktor pro odesílání samotných paketů na lokální síť. Před odesláním je však nutné zařízení na síti ještě objevit. To zatím implementováno nebude, jelikož se to zdá jako poměrně časově náročný krok.

## Aplikace
Aplikace samotná bude v Kotlinu, především kvůli kompatibilitě se staršími verzemi operačních systémů, nízké výpočetní náročnosti a celkem slušné popularitě ve vývojářské komunitě. Budu využívat konkrétně verzi KMP, tedy Kotlin Multiplatform, která umožňuje kompilaci pro Web, MacOS, Windows, Linux, iOS, iPadOS i Android. Ač aplikace samotná bude především stavěná pro Android zařízení, bude ji možné spustit i na zařízeních značky Apple. Aplikace bude využívat tedy pouze lokální databázi a minimálně služby platformy Tuya Developer Platform, primárně pro získávání klíčů pro komunikaci se zařízeními. Kromě toho aplikace využívá komunitní knihovny pro asymetrickou kryptografii, dependency injection, permission management, networking a stylování v podobě setů ikon a předpřipravených komponentů. Databáze bude zprostředkována pravděpodobně pomocí SQLite nebo PostgreSQL. Ukládání konfigurací bude řešeno prostřednictvím Shared preferences.



---


## Shrnutí


Pro představu, přesně jak máte ve vaší ukázce, přikládám “diagram” fungování aplikace. Ta vrstva pro komunikaci s panely není v diagramu zmíněná, ale pro přibližnou představu věřím, že to bude stačit






## Samostatný projekt z předmětu Cvičení z programování.
- **Jméno a příjmení:** Mathias Samek
- **Školní rok:** 2026/2027
- **Třída:** 4.B
- **Téma práce:** Mobilní aplikace pro trénink logického myšlení pro děti předškolního věku

### Popis práce
Cílem projektu je postavit mobilní aplikaci, která bude schopna komunikovat s LED panely přes síť a využít je pro trénink základů informatiky, orientace, skládání barev, numeriky a dalších dovedností.
Aplikace bude vyžadovat od uživatele, aby své panely zaregistroval a importoval do aplikace. Po naimportování mu bude umožněno spustit dítěti výukové prostředí ve formě grafu/stromu, ve kterém se dítě může rozhodnout, jakou novou lekci si chce spustit nebo zopakovat.  Po dokončení lekce mu bude umožněno přejít na další, navazující lekci. Lekce budou interaktivní ve smyslu “přenášení digitálního prožitku do skutečného světa.” Což doufám, že bude mít za následek větší zájem dětí poznat, co všechno je vlastně možné, a při tom se něco nového naučit.
Aplikace momentálně nebude nabízet možnost uložení progressu více dětí. 

### Co udělám v rámci tohoto předmětu?
Zaměřím se na přizpůsobení aplikace i na tablety a menší obrazovky. Když mi zbyde čas tak se pustím i do možností přizpůsobení prostředí, podle uživatelova nastavení.

---

## Technologie
- Kotlin
- Ktor
- Preferences
- Tuya dev platform
- SQLite / PostgreSQL




