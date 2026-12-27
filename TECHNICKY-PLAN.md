# Malíři Ondroušek & Klas · technický plán pro maliriok.cz

**27. 12. 2026 · návrh k realizaci · výchozí commit [01e3096](https://github.com/corriz/maliriok-astro-project/tree/01e3096)**

Cílem je posílit bezpečnost, změřit a zlepšit výkon a uklidit projekt při zachování obsahu, vzhledu a telefonického kontaktu. Tento dokument popisuje budoucí práci. Produkční nastavení Cloudflare, HTTP odpovědi a výkon dosud nebyly ověřeny. Ze samotného zdrojového kódu nelze vyvodit, které ochrany v produkci chybí.

## Výchozí stav a důkazy

| Oblast | Zjištění ve výchozím commitu |
| --- | --- |
| Framework | `package-lock.json` uvádí Astro 5.18.1. `astro.config.mjs` nastavuje statický výstup, Tailwind a sitemap. |
| Rozsah | Devět stránek v `src/pages/`. Úvod, kontakt, o nás, ochrana osobních údajů, přehled služeb a čtyři detaily. Bez databáze. |
| Hosting | `wrangler.jsonc` má název `maliriok-astro-project` a adresář Workers Static Assets `./dist`. V účtu ověřit skutečné napojení domény a nasazování. |
| Kontakt | `src/pages/kontakt.astro:22–27` nabízí telefon. Komponenta `src/components/forms/ContactForm.astro` existuje, ale stránky ji nepoužívají. |
| Skripty | `src/components/ui/RevealContact.astro:41` obsahuje inline skript. `src/layouts/BaseLayout.astro:43` odkazuje na druhou implementaci v `src/scripts/reveal-contact.ts`. |
| Analytika | `src/data/site.ts:21` má zástupné ID `G-XXXXXXXXXX`. `src/lib/analytics.ts:4` pro něj vrací prázdný řetězec, takže layout GA4 nenačte. |
| Přenos | V `public/` jsou favicon.svg (374 B), og-image.svg (524 B), robots.txt (71 B) a site.webmanifest (294 B), dohromady 1 263 B. Celková velikost načítané stránky je zatím neznámá. |
| Vzhled | Úvod tvoří text a CSS. Zdrojový global.css má 773 B před zpracováním Tailwindem. Fonty Manrope, Inter a systémové náhrady jsou v CSS bez stažení webfontů. Bez fotografií, videa a hydratovaných komponent. |
| Konfigurace | Chybí `public/_headers`. Git sleduje soubory v `.astro/`. V `.gitignore` je pouze `node_modules`. |

## Pořadí práce a odhad

| Krok | Práce | Aktivní čas |
| --- | --- | ---: |
| 1 | Výchozí měření, záznam nastavení Cloudflare a verze pro návrat | 30–45 min |
| 2 | Test kontaktu, sjednocení JavaScriptu a ověření chování | 45–75 min |
| 3 | Technický úklid a závislosti | 30–60 min |
| 4 | Hlavičky a CSP na náhledu | 60–120 min |
| 5 | HTTPS a konfigurace Cloudflare | 30–45 min |
| 6 | Cache, přenos a vykreslování | 30–60 min |
| 7 | Dokumentace, závěrečné testy a porovnání | 45–75 min |
| **Celkem** | **Bez čekání na pozorování CSP a postupné zavedení HSTS** | **270–480 min (4,5–8 h)** |

Pracovat v samostatné větvi. V Cloudflare otevřít Workers & Pages, vybrat projekt podle domény, ověřit typ služby, produkční větev, příkazy sestavení a nasazení, výstupní adresář a možnost náhledu. Zaznamenat ID funkční verze, aktuální nastavení zóny a přesměrování. Citlivé údaje neukládat do Gitu. Pro Workers Builds ověřit Settings → Build a náhled z vedlejší větve podle [dokumentace Cloudflare](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/).

## 1. Bezpečnost

### 1.1 Hlavičky HTTP · vysoká priorita

1. V prohlížeči v panelu Network uložit stav finálních HTML odpovědí po přesměrování. Zkontrolovat pravidla úprav hlaviček v Cloudflare a určit jedno místo správy každé hlavičky.
2. Pro potvrzené Workers Static Assets vytvořit `public/_headers`. Po sestavení ověřit soubor v `dist/_headers`. Pravidla se vztahují na statické odpovědi. Odpovědi generované kódem Workeru by vyžadovaly samostatné nastavení.
3. Na náhledu začít tímto návrhem pro web, který se nemá vkládat do rámců a nepoužívá kameru, mikrofon ani polohu.

```text
/*
  X-Content-Type-Options: nosniff
  X-Frame-Options: DENY
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Ověřit správné typy souborů při `nosniff`, zákaz rámců, omezené předávání adres a vypnutí nepotřebných oprávnění. Všech devět stránek musí mít očekávané hodnoty bez konfliktů. [Cloudflare popisuje přepis i slučování hlaviček](https://developers.cloudflare.com/workers/static-assets/headers/).

### 1.2 Content Security Policy · vysoká priorita

Nejdřív dokončit bod 2.2. Astro může i malý zpracovaný skript vložit přímo do HTML. Projít výsledné HTML všech stránek, CSS, síťové požadavky, JSON-LD ze SeoHead a případné doplňky vložené Cloudflare. Neodvozovat konečnou politiku pouze ze zdrojů.

| Direktiva | Výchozí návrh k ověření |
| --- | --- |
| `default-src` | `'self'` |
| `script-src`, `style-src` | `'self'` a jen nezbytné hashe skutečného vloženého obsahu |
| `img-src`, `font-src` | `'self'` |
| `connect-src` | Jen potřebná spojení, jinak `'none'` |
| `object-src`, `frame-ancestors` | `'none'` |
| `base-uri` | `'none'`, pokud web nevyžaduje jinou základní adresu |
| `form-action` | `'none'`, dokud web nemá aktivní formulář |

1. Vyhnout se plošnému `unsafe-inline` a `unsafe-eval`. Nutné hashe přepočítávat nad konečným obsahem při každém sestavení. Při aktivaci analytiky pravidla znovu posoudit.
2. Na náhledu použít `Content-Security-Policy-Report-Only`. Pro vzdálený sběr určit schválený přijímač, nastavit `Reporting-Endpoints` a odpovídající `report-to`. Ověřit příjem. Bez přijímače provést ruční kontrolu konzole a nespoléhat na vzdálená hlášení.
3. Správce nasazení projde konzoli a dostupná hlášení pro všechny stránky, mobil, desktop a interakce s telefonem. Zapsat příčinu každého relevantního hlášení. Opravit zdroj nebo povolit jen doloženou výjimku.
4. Na náhledu přepnout na `Content-Security-Policy`, zopakovat funkční a vizuální testy. Do produkce až po ověření, že web funguje bez blokování potřebných zdrojů.

[MDN o hlášení CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy-Report-Only) · [Astro o zpracování skriptů](https://docs.astro.build/en/guides/client-side-scripts/)

### 1.3 HTTPS a HSTS na Cloudflare · vysoká priorita

V zóně maliriok.cz otevřít SSL/TLS → Edge Certificates. Nejdřív zjistit dopad změn na ostatní hostitele v zóně.

- Ověřit platnost certifikátu pro všechny používané názvy a funkčnost HTTPS bez smíšeného obsahu.
- Ověřit přesměrování HTTP na správné HTTPS adresy bez smyček. Podle stávajících pravidel zapnout Always Use HTTPS, pokud je vhodné pro celou zónu.
- Po ověření kompatibility nastavit minimum TLS 1.2 a povolit TLS 1.3. Režim Full (strict) řešit při samostatném origin serveru s platným certifikátem.
- HSTS spravovat na jednom místě v Cloudflare. Ověřit závislosti a subdomény, začít nejkratší vhodnou dostupnou dobou. Include Subdomains a Preload ponechat zpočátku vypnuté. Po stabilním provozu postupně prodloužit platnost.
- Při již aktivním HSTS nejdřív zaznamenat původní hodnoty. Prohlížeče si politiku pamatují. Návrat k předchozímu sestavení ji neodstraní. Zachovat dostupné HTTPS i během případného vypínání.

[Cloudflare – zavedení a vypnutí HSTS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/http-strict-transport-security/)

### 1.4 Účet a provoz Cloudflare · střední priorita

Ověřit dvoufázové přihlašování administrátorů a rozsah oprávnění k nasazení. Projít dostupnou spravovanou ochranu podle tarifu a překryvy pravidel. Případná omezení automatizovaného provozu podložit skutečným provozem a ověřit dopad na běžné návštěvníky. Plošné CAPTCHA a agresivní blokování zatím vynechat.

## 2. Výkon

### 2.1 Výchozí měření · vysoká priorita

Před úpravami změřit produkční web pomocí Lighthouse a PageSpeed Insights. Zopakovat po úpravách za stejných podmínek. Zahrnout mobil i desktop, alespoň úvod, kontakt a detail služby. Na všech devíti URL ověřit načtení a funkčnost.

1. Zaznamenat čas, URL, commit, zařízení, verzi nástroje, nastavení sítě, stav cache a prostředí. Každý laboratorní scénář spustit nejméně třikrát a porovnat mediány.
2. V Network zapsat přenesené bajty HTML, CSS a JavaScriptu po kompresi, počet požadavků a chyb. Porovnat první a opakované načtení.
3. Oddělit laboratorní výsledky od dat skutečných návštěvníků. Pokud je dost dat, hodnotit Core Web Vitals na 75. percentilu zvlášť pro mobil a desktop. Chybějící údaje označit jako nedostupné. INP nedopočítávat ze skóre Lighthouse.

| Metrika | Cíl |
| --- | ---: |
| Lighthouse Performance pro mobil i desktop | ≥ 95 na každém, interní cíl |
| LCP, načtení hlavního obsahu | ≤ 2,5 s |
| INP, odezva na interakci | ≤ 200 ms |
| CLS, stabilita rozložení | ≤ 0,1 |
| Chyby JavaScriptu a chybějící statické soubory | 0 |

[Google – Core Web Vitals](https://web.dev/articles/vitals)

| URL a zařízení | Verze | Medián skóre | HTML / CSS / JS po kompresi | Požadavky | LCP / INP / CLS a zdroj | Chyby |
| --- | --- | --- | --- | --- | --- | --- |
| Doplnit pro každý scénář | Před | | | | | |
| Stejný scénář | Po | | | | | |

### 2.2 Telefonní kontakt · vysoká priorita

Na úvodní stránce je sedm instancí RevealContact. Dvě jsou v Header, dvě v HeroPainter a po jedné v index.astro, ContactCta a Footer. Každá obsahuje asi 1,5 kB stejného inline skriptu s globální deklarací `const formatPhone`. Opakování může vyvolat chybu redeklarace. Druhá obsluha v BaseLayout odkazuje na `/src/scripts/reveal-contact.ts` s atributem `type="module"`, který vyřazuje skript ze standardního zpracování Astrem. Ověřit výslednou URL a možné 404 v sestaveném webu. Tyto dopady zatím nejsou změřené.

1. Nejdřív zaznamenat původní chování na telefonu a desktopu včetně kompaktní varianty, hlavičky, mobilního menu, patičky a více kontaktů na jedné stránce.
2. Ponechat jednu implementaci zpracovanou Astrem. Odstranit opakovaný inline kód a druhou registraci obsluhy. Zachovat formátování, původní vzhled, popisky a chování.
3. Po aktivaci nahradit tlačítko jediným odkazem s odpovídajícím `tel:`. Použít DOM API a textContent místo skládání HTML přes innerHTML. Zkontrolovat ovládání klávesnicí a fokus.
4. V sestavené verzi postupně odkrýt všech sedm instancí v příslušných rozloženích. Ověřit, že se mění jen zvolený kontakt a druhá aktivace nabídne správné číslo k volání. Zkontrolovat síť, konzoli a šířku hlavičky po odkrytí.
5. Ověřit totéž po vynucení CSP. Výsledkem má být jedna společná obsluha bez duplicit, chyb konzole a chybějících souborů.

### 2.3 Cache na Cloudflare · střední priorita

Workers Static Assets standardně používá revalidaci a ETag. Ověřit skutečnou odpověď, obsah `dist/` a případná Cache Rules. Rozlišit cache prohlížeče od cache Cloudflare.

| Obsah | Návrh pro prohlížeč |
| --- | --- |
| HTML | `public, max-age=0, must-revalidate` |
| CSS, JavaScript a obrázky s obsahovým hashem v názvu | `public, max-age=31536000, immutable` |
| favicon.svg a site.webmanifest | 1 den, `max-age=86400` |
| robots.txt a sitemap | Krátká platnost nebo revalidace |

V `_headers` dlouhou platnost nastavit jen pro ověřené cesty, kde změna obsahu vždy změní název. Nepřekrývat konfliktní pravidla. V Network porovnat Cache-Control, ETag a odpověď při opakovaném načtení. U dalšího náhledu ověřit, že běžné obnovení načte nové HTML a nové verzované soubory bez ručního vymazání cache. [Pravidla Cloudflare](https://developers.cloudflare.com/workers/static-assets/headers/)

### 2.4 Přenos a vykreslování · střední priorita

Ověřit Content-Encoding (Brotli nebo gzip u vhodných odpovědí), vyjednaný protokol HTTP/2 a dostupnost HTTP/3. Změřit výsledné Tailwind CSS a zkontrolovat nadbytečné požadavky. Na pomalém mobilním připojení prověřit hlavní obsah a posuny hlavičky po odkrytí telefonu.

V současném rozsahu vynechat AVIF/WebP, externí optimalizaci obrázků, přednačítání fontů, další optimalizační knihovny, Service Worker i Rocket Loader. Přehodnotit při přidání médií nebo po měření, které doloží přínos.

## 3. Technický úklid

### 3.1 Kód · střední priorita

| Cesta | Úprava po ověření použití |
| --- | --- |
| `src/components/forms/ContactForm.astro` | Dohledat všechny importy a potvrdit nepoužívání. Poté odstranit. |
| `src/scripts/reveal-contact.ts` | Sjednotit obsluhu podle bodu 2.2. |
| `src/components/ui/RevealContact.astro` | Odstranit opakovaný skript, zachovat přístupné ovládání. |
| `src/layouts/BaseLayout.astro` | Opravit načtení společného skriptu a ověřit výstup. |
| `src/lib/analytics.ts`, `src/data/site.ts` | Potvrdit záměr s GA4. Pokud zůstane nepoužívaná, odstranit integraci včetně odkazu z layoutu a zástupného ID. Případné zapnutí řešit samostatně. |
| `README.md` | Popsat skutečný web a telefonický kontakt. |

### 3.2 Git · střední priorita

Ověřit reprodukovatelnost sledovaných souborů v `.astro/`. Po potvrzení odebrat generované soubory z indexu Gitu, zachovat package-lock.json a doplnit pravidla. Pokud projekt používá vzorové konfigurační soubory, ponechat jejich bezpečné šablony sledované.

```gitignore
# Dependencies
node_modules/

# Generated files
dist/
.astro/
.wrangler/

# Local environment
.env
.env.*
!.env.example
.dev.vars
.dev.vars.*

# Logs
*.log

# Operating system
.DS_Store
Thumbs.db
```

Z čistého klonu po instalaci a sestavení ověřit prázdný výstup `git status --porcelain`.

### 3.3 Závislosti a TypeScript · střední priorita

V package.json existuje příkaz check, ale chybí deklarace vývojové závislosti `@astrojs/check`. Doplnit kompatibilní verzi, aktualizovat lockfile a ověřit soulad Astro, Tailwind a TypeScriptu. Stanovit podporovanou verzi Node.js pro lokální práci a Cloudflare. Odstranit jen doloženě nepoužívané závislosti. Velké migrace posoudit samostatně.

Po těchto úpravách spustit v čistém klonu následující příkazy. Lokální preview ověří sestavený web. Hlavičky Cloudflare ověřit zvlášť na nasazeném náhledu.

```sh
npm ci
npm run check
npm run build
test -f dist/_headers
git status --porcelain
npm run preview
```

### 3.4 README · nižší priorita

Nahradit popis skeletonu a neaktuální zmínku o formuláři. Popsat účel webu, Node.js, instalaci, lokální spuštění, kontrolu, sestavení, nasazení na Cloudflare, konfiguraci kontaktů, HTTP hlavičky, cache a postup návratu na předchozí verzi.

## 4. Nezávislé oponentury

Oba oponenti četli zdrojový kód bez produkčních testů. Shodli se na prioritě sjednocení telefonního kontaktu.

| Oblast | Bezpečnost a úklid | Výkon |
| --- | --- | --- |
| Telefon | Zachovat jedinou obsluhu a otestovat více tlačítek včetně kompaktních | Ověřit opakovanou deklaraci, načtení skriptu a posuny hlavičky |
| CSP a hlavičky | Potvrdit způsob nasazení, výstup sestavení, příjem hlášení a náhled | Zohlednit výsledné HTML a konflikty cache |
| Cache | — | Dlouhá platnost pouze pro verzované soubory |
| Fotografie a fonty | — | Další optimalizace zatím nemá podklad |
| Výkon | — | Změřit před změnami i po nich |
| Typová kontrola | Doplnit chybějící nástroj | — |

Závěry mění pořadí realizace. CSP přijde po sjednocení skriptů, cache se odvodí z výstupu sestavení a optimalizace médií se odkládají do doby, kdy budou potřeba.

## 5. Schválení a návrat k funkční verzi

Na náhledu projít následující adresy a po nasazení zopakovat kontrolu na produkci.

- [ ] `/`
- [ ] `/kontakt`
- [ ] `/o-nas`
- [ ] `/ochrana-osobnich-udaju`
- [ ] `/sluzby`
- [ ] `/sluzby/fasadni-prace`
- [ ] `/sluzby/malirske-prace`
- [ ] `/sluzby/nateracske-prace`
- [ ] `/sluzby/zednicke-prace`

### Podmínky přijetí

- [ ] Všech devět stránek funguje a srovnání na mobilu a desktopu potvrzuje zachovaný design i obsah.
- [ ] Všechny kontakty lze odkrýt a volat. Konzole je bez chyb aplikace a nechybějí statické soubory.
- [ ] Čistá instalace, typová kontrola a produkční sestavení projdou. Git zůstane čistý.
- [ ] Hlavičky odpovídají návrhu, CSP neblokuje potřebné zdroje, HTTPS a přesměrování fungují.
- [ ] Nová verze se zobrazí bez ručního vymazání cache.
- [ ] Výsledky před a po jsou zapsané, případné odchylky mají vysvětlení a další postup.
- [ ] Je ověřena dostupnost předchozí verze a zaznamenáno původní nastavení Cloudflare.
- [ ] README odpovídá výslednému stavu.

### Pokud se po nasazení objeví problém

Při nefunkčním kontaktu, nedostupnosti stránky nebo blokování klíčových zdrojů obnovit poslední ověřenou verzi. U Workers otevřít projekt → Deployments, vybrat zaznamenanou verzi a provést návrat. Prověřit dostupnost souborů pro stránky otevřené před návratem. Pravidla zóny, HTTPS a cache obnovit samostatně podle původního záznamu. Zachovat HTTPS s ohledem na HSTS. Znovu projít kontrolní seznam a opravu promítnout do Gitu před dalším automatickým nasazením. [Cloudflare – návrat k předchozí verzi](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
