---
icon: custom/vc-numeric-11-box
title: Cvičení 11
---

# Hydrologicky korektní DMR a kartografická vizualizace dat

!!! abstract "Ve cvičení se naučíte"

    - :material-water: pochopit význam hydrologicky korektního digitálního modelu reliéfu

    - :material-chart-timeline-variant: vytvořit digitální model reliéfu interpolací vektorových výškových dat

    - :material-compare: porovnat vlastnosti digitálních modelů reliéfu vytvořených různými metodami

    - :material-palette: nastavit vhodnou symbologii rastrových a vektorových dat

    - :material-format-letter-case: pracovat s popisky geografických objektů

    - :material-map: vytvořit mapovou kompozici a exportovat mapový výstup


## Základní pojmy

- **DMR (digitální model reliéfu)** – digitální reprezentace reliéfu zemského povrchu bez vegetace a staveb
- **interpolace** – odhad neznámé hodnoty jevu v daném místě na základě známých hodnot v jeho okolí
- **bezodtoká sníženina (sink)** – místo v reliéfu, ze kterého nemůže voda volně povrchově odtékat
- **hydrologicky korektní DMR** – digitální model reliéfu upravený tak, aby umožňoval modelování povrchového odtoku vody bez nežádoucích překážek
- **symbologie (symbology)** – způsob grafického vyjádření prostorových dat v mapě
- **barevná hypsometrie** – vyjádření nadmořské výšky pomocí barevné stupnice
- **stínovaný reliéf (hillshade)** – vizualizace tvarů reliéfu simulující jeho osvětlení
- **mapová kompozice (layout)** – prostorové uspořádání mapového pole a dalších kompozičních prvků mapy


## Hydrologické analýzy

Digitální model reliéfu je jednou ze základních datových vrstev využívaných při modelování pohybu vody v krajině. Na základě nadmořských výšek jednotlivých pixelů můžeme určit například směr povrchového odtoku, místa koncentrace vody, průběh odtokové sítě nebo hranice povodí.

Hydrologické analýzy nacházejí uplatnění v řadě oblastí:

- modelování povrchového odtoku vody,
- hodnocení povodňového ohrožení,
- hodnocení rizika vodní eroze,
- vymezování povodí,
- návrh protierozních a protipovodňových opatření,
- krajinné a územní plánování.


### Hydrologicky korektní DMR

Ani velmi podrobný digitální model reliéfu nemusí být bez dalších úprav vhodný pro hydrologické analýzy.

V důsledku nepřesností vstupních dat, použité interpolační metody, prostorového rozlišení rastru nebo nezachycení některých objektů (např. propustků pod komunikacemi) mohou v DMR vznikat místa, ve kterých je modelovaný povrchový odtok přerušen.

Typickým příkladem jsou **bezodtoké sníženiny**, do kterých voda přitéká, ale nemůže z nich podle modelu reliéfu dále odtékat. Jejich přítomnost může ovlivnit správnost modelování odtokové sítě a vymezování povodí.

!!! warning "Bezodtoká sníženina nemusí být chybou DMR"

    Některé sníženiny představují skutečné terénní tvary, například přirozené deprese, lomy nebo terénní úpravy.

    Cílem hydrologické úpravy DMR proto není vytvořit obecně přesnější model reliéfu, ale model vhodný pro určitý typ hydrologických analýz.


### Tvorba hydrologicky korektního DMR

Existují dva základní přístupy k tvorbě hydrologicky korektního DMR.

<div class="grid cards" markdown>

-   :material-chart-timeline-variant: **__Interpolace vstupních výškových dat__**

    <hr class="regular_margin">

    Při interpolaci výškových dat jsou současně zohledňovány odtokové poměry v území. Kromě výškových bodů a vrstevnic lze jako vstup využít také informace o průběhu vodních toků a dalších terénních prvcích.

    Výsledkem je nový digitální model reliéfu.

    [<span>pro.arcgis.com</span><br>Topo to Raster](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/topo-to-raster.htm){ .md-button .md-button--primary }

-   :material-grid: **__Úprava existujícího DMR__**

    <hr class="regular_margin">

    V již existujícím digitálním modelu reliéfu jsou identifikovány a následně odstraněny nežádoucí bezodtoké sníženiny. Jednou z možností je jejich vyplnění, tj. zvýšení nadmořské výšky příslušných pixelů.

    Výsledkem je hydrologicky upravený původní DMR.

    [<span>pro.arcgis.com</span><br>Fill](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-fill-works.htm){ .md-button .md-button--primary }

</div>

V rámci tohoto cvičení využijeme první z uvedených přístupů – interpolaci vstupních dat pomocí nástroje *Topo to Raster*.


### Vybrané nástroje pro hydrologické analýzy

V prostředí ArcGIS Pro jsou nástroje pro hydrologické analýzy dostupné v sadě *Spatial Analyst Tools → Hydrology*.

<div class="grid cards" markdown>

-   :material-arrow-bottom-right: **__Flow Direction__**

    <hr class="regular_margin">

    Nástroj určuje směr odtoku vody z jednotlivých pixelů digitálního modelu reliéfu.

    Při použití metody D8 je pro každý pixel hodnoceno osm sousedních pixelů a určen směr nejstrmějšího poklesu terénu.

    Výsledkem je celočíselný rastr, jehož hodnoty vyjadřují směr odtoku.

    [<span>pro.arcgis.com</span><br>How Flow Direction works](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-flow-direction-works.htm){ .md-button .md-button--primary }

-   :material-water-alert: **__Sink__**

    <hr class="regular_margin">

    Nástroj identifikuje bezodtoké sníženiny, tj. místa, ve kterých je přerušen modelovaný povrchový odtok.

    Vstupem je rastr směru odtoku vypočtený metodou D8.

    Výsledkem je celočíselný rastr, ve kterém má každá identifikovaná sníženina vlastní unikátní hodnotu.

    [<span>pro.arcgis.com</span><br>How Sink works](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-sink-works.htm){ .md-button .md-button--primary }

-   :material-water-plus: **__Fill__**

    <hr class="regular_margin">

    Nástroj vyplňuje bezodtoké sníženiny v digitálním modelu reliéfu zvýšením nadmořské výšky příslušných pixelů.

    Parametrem *Z limit* lze omezit maximální hloubku vyplňovaných sníženin.

    [<span>pro.arcgis.com</span><br>How Fill works](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-fill-works.htm){ .md-button .md-button--primary }

-   :material-waves-arrow-right: **__Flow Accumulation__**

    <hr class="regular_margin">

    Nástroj umožňuje identifikovat místa koncentrace povrchového odtoku.

    Bez použití váhového rastru odpovídá výsledná hodnota počtu pixelů, ze kterých do daného pixelu přitéká voda.

    Vyšší hodnoty obvykle indikují místa, kde se soustřeďuje povrchový odtok, například údolnice nebo koryta vodních toků.

    [<span>pro.arcgis.com</span><br>How Flow Accumulation works](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-flow-accumulation-works.htm){ .md-button .md-button--primary }

</div>

!!! info "Další informace"

    Podrobnější informace o hydrologických analýzách naleznete například v následujících zdrojích:

    - [Esri – An overview of the Hydrology toolset](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/an-overview-of-the-hydrology-tools.htm)
    - [Jihočeská univerzita – Geografické informační systémy 2, kapitola Analýzy povrchů](https://home.ef.jcu.cz/~klufova/GIS/GIS2/_book/anal%C3%BDzy-povrch-.html)


## Náplň cvičení

Cvičení se skládá ze dvou částí.

V první části se zaměříme na tvorbu digitálního modelu reliéfu vhodného pro hydrologické analýzy. Vytvoříme DMR interpolací vektorových výškových dat a porovnáme jeho vlastnosti s DMR vytvořeným z dat leteckého laserového skenování (LiDAR).

Ve druhé části se zaměříme na kartografickou vizualizaci prostorových dat. Vytvořený DMR využijeme jako podklad jednoduché topografické mapy, do které doplníme vybrané polohopisné prvky. Nastavíme vhodnou symbologii jednotlivých vrstev, popisky a vytvoříme mapovou kompozici.


## Použité datové podklady

V rámci cvičení budeme pracovat s územím v okolí Zdic na Berounsku, v oblasti soutoku Litavky a Červeného potoka.

| Datová vrstva | Typ dat | Zdroj dat |
| --- | --- | --- |
| DMR 5G | rastr vytvořený z LAZ dat | ČÚZK |
| Vrstevnice | linie | ZABAGED – výškopis |
| Kótované body | body | ZABAGED |
| Vodní toky | linie | ZABAGED |
| Vodní plochy | polygony | ZABAGED |
| Silnice | linie | ZABAGED |
| Železnice | linie | ZABAGED |
| Sídla | body | RÚIAN |
| Zájmové území | polygon | vyučující |

Data jsou dostupná v předpřipravené souborové geodatabázi.

!!! note "Rozsah zájmového území"

    Pro potřeby tvorby mapy budeme pracovat s územím o přibližném rozsahu 4 × 4 km.

    Vstupní výšková data pokrývají také jeho bezprostřední okolí, abychom omezili vliv okrajových efektů při interpolaci a hydrologických analýzách.

    Pro komplexní hydrologické analýzy by bylo nutné zohlednit rozsah celého přispívajícího povodí.


---

## Příprava dat

### 1. Založení projektu v ArcGIS Pro

- založte nový projekt v ArcGIS Pro,
- nastavte souřadnicový systém mapy na *S-JTSK / Krovak East North (EPSG:5514)*,
- připojte složku se vstupními daty,
- přidejte do mapy všechny potřebné datové vrstvy.

Prohlédněte si jednotlivé datové vrstvy a jejich atributové tabulky.

U vrstev vrstevnic a kótovaných bodů identifikujte atribut obsahující informaci o nadmořské výšce.


### 2. Digitální model reliéfu

V předchozím cvičení jsme si ukázali postup tvorby digitálního modelu reliéfu z dat leteckého laserového skenování dostupných ve formátu LAZ.

Pro potřeby tohoto cvičení máme již takto vytvořený DMR k dispozici (vrstva `DMR_LAS`).

Prohlédněte si jeho vlastnosti (*Properties → Source → Raster Information*).

Zjistěte:

- velikost pixelu (*Cell Size*),
- počet řádků a sloupců (*Rows and Columns*),
- typ pixelu (*Pixel Type*),
- minimální a maximální nadmořskou výšku (*Statistics*).

Pro porovnání obou DMR budeme pracovat s velikostí pixelu **5 m**.


---

## Identifikace bezodtokých sníženin v DMR

### 3. Výpočet směru odtoku

Pomocí funkce **FLOW DIRECTION** vytvořte z vrstvy `DMR_LAS` rastr směru odtoku.

*Spatial Analyst Tools → Hydrology → Flow Direction*

| Parametr | Hodnota |
| --- | --- |
| Input surface raster | DMR_LAS |
| Output flow direction raster | FD_LAS |
| Flow direction type | D8 |

Ostatní parametry ponechte ve výchozím nastavení.

Prohlédněte si výsledný rastr.

!!! info "Metoda D8"

    Při použití metody D8 je pro každý pixel digitálního modelu reliéfu určen směr odtoku do jednoho z osmi sousedních pixelů.

    Jednotlivé směry odtoku jsou reprezentovány číselnými kódy.

    | SZ | S | SV |
    | :---: | :---: | :---: |
    | 32 | 64 | 128 |
    | 16 | – | 1 |
    | 8 | 4 | 2 |

    Například hodnota 1 reprezentuje odtok směrem na východ, hodnota 4 směrem na jih a hodnota 64 směrem na sever.

    V problematických místech mohou výsledné hodnoty odpovídat také součtu více směrových kódů.

    [Princip výpočtu směru odtoku](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-flow-direction-works.htm)


### 4. Identifikace bezodtokých sníženin

Pomocí funkce **SINK** identifikujte bezodtoké sníženiny v digitálním modelu reliéfu.

*Spatial Analyst Tools → Hydrology → Sink*

| Parametr | Hodnota |
| --- | --- |
| Input D8 flow direction raster | FD_LAS |
| Output raster | Sink_LAS |

Každá identifikovaná sníženina má ve výsledném rastru přiřazenu vlastní unikátní hodnotu. Ostatní pixely mají hodnotu *NoData*.

Otevřete atributovou tabulku výsledného rastru.

| Atribut | Význam |
| --- | --- |
| Value | identifikátor sníženiny |
| Count | počet pixelů tvořících danou sníženinu |

Pokud atributová tabulka není vytvořena, použijte funkci **BUILD RASTER ATTRIBUTE TABLE**.

!!! question "Zamyslete se"

    - Kolik bezodtokých sníženin bylo v DMR identifikováno?
    - Jsou sníženiny tvořeny pouze jedním pixelem, nebo více pixely?
    - V jakých částech území se sníženiny nacházejí?
    - Jaké mohou být příčiny jejich vzniku?

Zobrazte výslednou vrstvu nad ortofotem nebo stínovaným reliéfem a pokuste se identifikovat příčiny vzniku některých sníženin.


---

## Tvorba hydrologicky korektního DMR

### Topo to Raster

*Topo to Raster* je interpolační metoda navržená speciálně pro tvorbu hydrologicky korektních digitálních modelů reliéfu.

Na rozdíl od běžných interpolačních metod umožňuje vedle samotných výškových údajů využívat také informace o dalších terénních prvcích, zejména o průběhu vodních toků.

Při interpolaci se algoritmus snaží vytvořit spojitý výškový povrch, který respektuje odtokové poměry v území, a odstranit nežádoucí bezodtoké sníženiny.

Mezi podporované typy vstupních dat patří například:

| Typ vstupních dat | Popis |
| --- | --- |
| Point elevation | výškové body |
| Contour | vrstevnice |
| Stream | vodní toky |
| Sink | známé bezodtoké sníženiny |
| Boundary | hranice území |
| Lake | vodní plochy |

!!! info "Vodní toky jako vstupní data"

    Vodní toky nemusí obsahovat atribut nadmořské výšky.

    Jejich průběh poskytuje algoritmu informaci o poloze odtokové sítě. Linie vodních toků musí být orientovány ve směru toku, tedy od pramene směrem k ústí.

    Správnost a kvalita vstupní hydrografické sítě ovlivňuje kvalitu výsledného DMR.

[<span>pro.arcgis.com</span><br>How Topo to Raster works](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/how-topo-to-raster-works.htm){ .md-button .md-button--primary }


### 5. Interpolace výškových dat

Pomocí funkce **TOPO TO RASTER** vytvořte nový digitální model reliéfu.

*Spatial Analyst Tools → Interpolation → Topo to Raster*

V parametru *Input feature data* nastavte vstupní datové vrstvy:

| Feature layer | Field | Type |
| --- | --- | --- |
| Vrstevnice | atribut nadmořské výšky | Contour |
| Kótované body | atribut nadmořské výšky | Point elevation |
| Vodní toky | – | Stream |

Dále nastavte následující parametry:

| Parametr | Hodnota |
| --- | --- |
| Output surface raster | DMR_TTR |
| Output cell size | 5 |
| Output extent | rozsah vrstvy DMR_LAS |
| Drainage enforcement | Enforce |
| Primary type of input data | Contour |

V záložce *Environments* nastavte:

- *Output Coordinate System* – S-JTSK / Krovak East North,
- *Snap Raster* – DMR_LAS.

Ostatní parametry ponechte ve výchozím nastavení.

!!! note "Drainage enforcement"

    Parametr určuje, zda se bude algoritmus při interpolaci snažit odstraňovat bezodtoké sníženiny.

    - *Enforce* – algoritmus se snaží odstranit bezodtoké sníženiny.
    - *Do not enforce* – odstranění sníženin není vynucováno.
    - *Enforce with sink* – jsou zachovány sníženiny, jejichž poloha je explicitně zadána vstupní bodovou vrstvou.

    Ani při použití možnosti *Enforce* nemusí být odstraněny všechny nežádoucí sníženiny.


---

## Porovnání digitálních modelů reliéfu

### 6. Vizuální porovnání DMR

Vhodnou vizualizací pro porovnávání tvaru reliéfu je stínovaný reliéf.

Pro oba digitální modely reliéfu nastavte stejnou symbologii typu *Shaded Relief*, případně využijte rastrovou funkci *Hillshade*.

Při porovnávání použijte stejné parametry osvětlení a stejnou barevnou stupnici.

Pomocí nástroje *Swipe* nebo postupným zapínáním a vypínáním vrstev porovnejte oba digitální modely reliéfu.

!!! question "Zamyslete se"

    - Který model obsahuje více detailů?
    - Ve kterých částech území jsou rozdíly mezi modely nejvíce patrné?
    - Jakým způsobem se v interpolovaném DMR projevuje průběh vodních toků?
    - Jsou v obou modelech stejně dobře zachyceny dopravní náspy a další drobné terénní tvary?


### 7. Porovnání výskytu bezodtokých sníženin

Pro nově vytvořený digitální model reliéfu zopakujte postup z kroků 3 a 4.

| Funkce | Vstupní vrstva | Výstupní vrstva |
| --- | --- | --- |
| Flow Direction (D8) | DMR_TTR | FD_TTR |
| Sink | FD_TTR | Sink_TTR |

Porovnejte počet a prostorové rozmístění identifikovaných sníženin v obou digitálních modelech reliéfu.

Pro porovnání využijte atributové tabulky vrstev `Sink_LAS` a `Sink_TTR`.

| Charakteristika | DMR_LAS | DMR_TTR |
| --- | --- | --- |
| Počet identifikovaných sníženin | | |
| Celkový počet pixelů tvořících sníženiny | | |
| Celková výměra sníženin [m²] | | |

Celkovou výměru pixelů identifikovaných jako sníženiny vypočtěte vynásobením jejich počtu plochou jednoho pixelu.

Při velikosti pixelu 5 × 5 m odpovídá plocha jednoho pixelu 25 m².

Pokud nebyla identifikována žádná sníženina, zaznamenejte nulový počet.

!!! question "Zamyslete se"

    - Ve kterém DMR bylo identifikováno více bezodtokých sníženin?
    - Jak se změnilo jejich prostorové rozmístění?
    - Splnila použitá interpolační metoda očekávání?
    - Znamená menší počet sníženin automaticky vyšší výškovou přesnost DMR?

!!! important "Interpretace výsledků"

    Různé metody tvorby DMR mohou vést k rozdílným výsledkům.

    DMR vytvořený z dat leteckého laserového skenování obvykle lépe zachycuje drobné terénní tvary, zatímco DMR vytvořený metodou *Topo to Raster* je navržen s ohledem na modelování povrchového odtoku.

    Menší počet bezodtokých sníženin však sám o sobě nezaručuje správný průběh modelované odtokové sítě.

    Použité vrstevnice mohou být navíc odvozeny ze stejných zdrojových výškových dat jako DMR_LAS. Nejedná se tedy nutně o dva nezávislé zdroje dat, ale především o dva různé postupy tvorby výškového modelu.


### 8. Výpočet rozdílového rastru (rozšiřující úloha)

Pomocí funkce **RASTER CALCULATOR** vypočtěte rozdíl nadmořských výšek obou digitálních modelů reliéfu.

```python
"DMR_TTR" - "DMR_LAS"
```

Výsledný rastr pojmenujte `Rozdil_DMR`.

Pro jeho vizualizaci využijte divergentní barevnou stupnici se středem v hodnotě 0.

| Hodnota pixelu | Interpretace |
| --- | --- |
| záporná | interpolovaný DMR má nižší nadmořskou výšku |
| nulová | oba DMR mají stejnou nadmořskou výšku |
| kladná | interpolovaný DMR má vyšší nadmořskou výšku |

!!! note "Porovnávání rastrů"

    Pro vzájemné porovnání musí mít oba rastry shodný souřadnicový systém, velikost pixelu, prostorový rozsah a zarovnání rastrové mřížky.

    Výsledný rozdílový rastr vyjadřuje rozdíly mezi oběma modely, nikoliv pouze změny způsobené hydrologickou korekcí.


---

## Kartografická vizualizace dat

Prostorová data, která jsme v GIS získali nebo vytvořili, je potřeba vhodně prezentovat.

Při tvorbě mapy volíme způsob grafického vyjádření jednotlivých datových vrstev s ohledem na charakter dat, účel mapy, její měřítko a cílovou skupinu uživatelů.


### Symbologie rastrových dat

Rastrová data lze v prostředí ArcGIS Pro vizualizovat různými způsoby. Volba symbologie závisí zejména na tom, jakou informaci hodnoty pixelů reprezentují.

<div class="grid cards" markdown>

-   :material-gradient-horizontal: **__Stretch__**

    <hr class="regular_margin">

    Hodnoty pixelů jsou zobrazeny pomocí spojité barevné stupnice.

    Vhodné například pro vizualizaci nadmořské výšky, teploty, sklonitosti nebo koncentrace určité látky.

-   :material-chart-bar: **__Classify__**

    <hr class="regular_margin">

    Hodnoty pixelů jsou rozděleny do určitého počtu intervalů (tříd). Každé třídě je přiřazena konkrétní barva.

    Vhodné například pro vyjádření výškových stupňů nebo kategorií sklonitosti.

-   :material-palette-swatch: **__Unique Values__**

    <hr class="regular_margin">

    Každé unikátní hodnotě rastru je přiřazen samostatný symbol, zpravidla barva.

    Vhodné zejména pro rastrová data reprezentující kvalitativní kategorie, například využití půdy nebo půdní typy.

-   :material-terrain: **__Shaded Relief__**

    <hr class="regular_margin">

    Kombinace barevného vyjádření nadmořské výšky a stínování reliéfu.

    Umožňuje současně vyjádřit výškové poměry i tvary zemského povrchu.

</div>

[<span>pro.arcgis.com</span><br>Change the symbology of imagery](https://pro.arcgis.com/en/pro-app/latest/help/data/imagery/symbology-pane.htm){ .md-button .md-button--primary }


### Symbologie vektorových dat

Vektorová data lze vizualizovat pomocí bodových, liniových a plošných kartografických znaků.

Při tvorbě symbologie rozlišujeme, zda zobrazovaný atribut vyjadřuje kvalitativní nebo kvantitativní charakteristiku.

<div class="grid cards" markdown>

-   :material-shape: **__Single Symbol__**

    <hr class="regular_margin">

    Všechny prvky dané vrstvy jsou zobrazeny stejným kartografickým znakem.

    Například všechny vodní toky zobrazíme modrou linií.

-   :material-shape-outline: **__Unique Values__**

    <hr class="regular_margin">

    Jednotlivým kategoriím atributu jsou přiřazeny odlišné kartografické znaky.

    Například dálnice, silnice I., II. a III. třídy zobrazíme odlišnými liniovými znaky.

-   :material-chart-bar: **__Graduated Colors__**

    <hr class="regular_margin">

    Číselné hodnoty atributu jsou rozděleny do intervalů, kterým jsou přiřazeny barvy odpovídající velikosti hodnoty.

    Vhodné například pro vizualizaci hustoty zalidnění jednotlivých obcí.

-   :material-circle-multiple-outline: **__Graduated Symbols__**

    <hr class="regular_margin">

    Prvky jsou rozděleny do tříd podle hodnot číselného atributu. Jednotlivým třídám jsou přiřazeny kartografické znaky různé velikosti.

    Například sídla můžeme zobrazit pomocí kruhových znaků, jejichž velikost odpovídá třídě počtu obyvatel.

</div>

!!! tip "Volba kartografického znaku"

    Při vizualizaci kvalitativních charakteristik využíváme zejména rozdíly v barvě, tvaru nebo struktuře znaku.

    Při vizualizaci kvantitativních charakteristik využíváme zejména rozdíly ve velikosti znaku nebo světlosti barvy.


---

## Tvorba jednoduché topografické mapy

Cílem této části cvičení je vytvořit jednoduchou topografickou mapu zájmového území, ve které bude výškopis vyjádřen barevnou hypsometrií a stínovaným reliéfem.

Do mapy dále doplníme vybrané polohopisné prvky – vodní toky, vodní plochy, silnice, železnice a sídla.


### 9. Příprava nové mapy

Na záložce *Insert* vytvořte novou mapu (*New Map*).

Do mapy přidejte následující datové vrstvy:

- DMR_TTR,
- vodní toky,
- vodní plochy,
- silnice,
- železnice,
- sídla,
- zájmové území.

Odstraňte výchozí podkladovou mapu (*Basemap → None*).

Nastavte rozsah mapy na zájmové území.

V panelu *Contents* vhodně uspořádejte jednotlivé vrstvy. Rastrový DMR bude tvořit spodní vrstvu mapy.

!!! note "Pořadí vrstev"

    Pořadí vrstev v panelu Contents ovlivňuje pořadí jejich vykreslování v mapě.

    Bodové vrstvy obvykle umisťujeme nad liniové vrstvy, liniové vrstvy nad polygonové vrstvy a rastrová podkladová data.


### 10. Vizualizace výškopisu

Pro vrstvu `DMR_TTR` nastavte vhodnou symbologii.

V panelu *Symbology* si postupně vyzkoušejte:

- *Stretch*,
- *Classify*,
- *Shaded Relief*.

Pro výslednou mapu využijte symbologii *Shaded Relief*, která kombinuje barevnou hypsometrii a stínovaný reliéf.

Zvolte vhodnou barevnou stupnici. Barvy by měly být dostatečně světlé a nevýrazné, aby umožňovaly dobrou čitelnost dalších mapových prvků.

!!! tip "Barevná hypsometrie"

    Barevná hypsometrie umožňuje vyjádřit nadmořskou výšku prostřednictvím barevné stupnice.

    Tradičně bývají nižší nadmořské výšky zobrazovány zelenými odstíny, vyšší nadmořské výšky žlutými a hnědými odstíny.

    Zelená barva v tomto případě nevyjadřuje vegetaci, ale nadmořskou výšku.


### 11. Vizualizace polohopisných prvků

Nastavte vhodnou symbologii jednotlivých vektorových vrstev.

| Vrstva | Typ symbologie | Doporučený kartografický znak |
| --- | --- | --- |
| Vodní toky | Single Symbol | modrá linie |
| Vodní plochy | Single Symbol | světle modrá plocha |
| Silnice | Unique Values | liniové znaky odlišené podle kategorie komunikace |
| Železnice | Single Symbol | tmavý liniový znak |
| Sídla | Single Symbol | bodový znak |

U vrstvy silnic nastavte symbologii podle atributu obsahujícího informaci o kategorii komunikace.

Jednotlivé kategorie komunikací vhodně odlište barvou a tloušťkou liniového znaku.

!!! tip "Grafická hierarchie mapy"

    Významnější objekty by měly být v mapě graficky výraznější než objekty méně významné.

    Například dálnice zobrazíme výraznějším liniovým znakem než silnice III. třídy.

    Při nastavování symbologie vždy posuzujte výsledný vzhled mapy jako celku, nikoliv pouze vzhled jednotlivých vrstev.


### 12. Popisky geografických objektů

Do mapy doplňte názvy sídel.

- vyberte vrstvu sídel v panelu *Contents*,
- aktivujte záložku *Labeling*,
- zapněte zobrazování popisků (*Label*),
- v parametru *Field* vyberte atribut obsahující název sídla,
- nastavte vhodnou velikost, barvu a typ písma.

Pro zlepšení čitelnosti popisků nad barevným podkladem můžete využít světlý lem písma (*Halo*).

Obdobným způsobem můžete do mapy doplnit také názvy významnějších vodních toků.

!!! tip "Popisky v mapě"

    Popisky by měly být dobře čitelné a jednoznačně přiřaditelné k příslušným geografickým objektům.

    Neměly by se vzájemně překrývat ani zakrývat důležité mapové prvky.


---

## Tvorba mapové kompozice

Mapová kompozice představuje uspořádání mapového pole a dalších kompozičních prvků na mapovém listu.

V prostředí ArcGIS Pro vytváříme mapovou kompozici v samostatném zobrazení označovaném jako *Layout*.


### Základní kompoziční prvky mapy

<div class="grid cards" markdown>

-   :material-format-title: **__Název mapy__**

    <hr class="regular_margin">

    Informuje o obsahu mapy a zobrazovaném území.

-   :material-map-outline: **__Mapové pole__**

    <hr class="regular_margin">

    Hlavní část mapového listu, ve které jsou zobrazena prostorová data.

-   :material-format-list-bulleted: **__Legenda__**

    <hr class="regular_margin">

    Vysvětluje význam použitých kartografických znaků a barev.

-   :material-ruler: **__Měřítko__**

    <hr class="regular_margin">

    Vyjadřuje vztah mezi vzdáleností v mapě a odpovídající vzdáleností ve skutečnosti.

-   :material-compass-outline: **__Směrovka__**

    <hr class="regular_margin">

    Informuje o orientaci mapy, nejčastěji vyznačuje směr k severu.

-   :material-information-outline: **__Tiráž__**

    <hr class="regular_margin">

    Obsahuje doplňující informace o mapě, například jméno autora, rok vytvoření a zdroje použitých dat.

</div>


### 13. Vytvoření mapového listu

Na záložce *Insert* vytvořte novou mapovou kompozici (*New Layout*).

Zvolte formát papíru **A4 – Landscape**.

Pomocí funkce *Insert → Map Frame* vložte do mapové kompozice vytvořenou mapu.

Nastavte měřítko mapy na **1 : 25 000**.

V případě potřeby aktivujte mapové pole (*Activate*) a upravte polohu zobrazovaného území.


### 14. Doplnění kompozičních prvků

Pomocí nástrojů na záložce *Insert* doplňte do mapy jednotlivé kompoziční prvky.

| Kompoziční prvek | Nástroj v ArcGIS Pro |
| --- | --- |
| Název mapy | Text |
| Mapové pole | Map Frame |
| Legenda | Legend |
| Grafické měřítko | Scale Bar |
| Směrovka | North Arrow |
| Tiráž | Text |

Jako název mapy použijte například:

**TOPOGRAFICKÁ MAPA OKOLÍ ZDIC**

V legendě upravte názvy datových vrstev a jednotlivých kategorií tak, aby byly srozumitelné uživateli mapy.

Nezapomeňte uvést také informaci o nadmořské výšce, včetně jednotek. Pokud použitá symbologie Shaded Relief nezobrazuje vhodnou výškovou stupnici v legendě, doplňte ji samostatně nebo pro výslednou mapu použijte symbologii Stretch.

V tiráži uveďte autora mapy, rok vytvoření a zdroje dat.

!!! warning "Nejčastější chyby při tvorbě mapy"

    - Nesrozumitelné názvy vrstev v legendě (např. DMR_TTR).
    - Chybějící jednotky číselných hodnot.
    - Příliš výrazná podkladová vrstva.
    - Nevhodně zvolené barvy a velikosti kartografických znaků.
    - Překrývající se nebo špatně čitelné popisky.
    - Nevhodné prostorové uspořádání kompozičních prvků.
    - Chybějící informace o zdrojích dat.

!!! note "Výškový podklad mapy"

    V rámci tohoto cvičení využíváme jako podklad mapy DMR vytvořený metodou Topo to Raster, abychom prezentovali výsledek naší práce.

    Pro běžnou topografickou mapu však může být vhodnější původní DMR vytvořený z dat leteckého laserového skenování, který podrobněji zachycuje skutečné terénní tvary.


### 15. Export mapy

Výslednou mapovou kompozici exportujte pomocí nástroje *Share → Export Layout*.

| Parametr | Hodnota |
| --- | --- |
| File Type | PDF |
| Resolution | 300 dpi |

Před exportem zkontrolujte čitelnost mapy, správnost legendy a přítomnost všech požadovaných kompozičních prvků.


---

## Shrnutí

Po absolvování cvičení byste měli být schopni:

- vysvětlit význam hydrologicky korektního digitálního modelu reliéfu;
- popsat princip interpolační metody Topo to Raster;
- identifikovat bezodtoké sníženiny v digitálním modelu reliéfu;
- vysvětlit rozdíly mezi DMR vytvořeným z LiDAR dat a DMR vytvořeným interpolací vrstevnic a dalších vektorových dat;
- zvolit vhodnou symbologii rastrových a vektorových dat;
- nastavit popisky geografických objektů;
- vytvořit jednoduchou mapovou kompozici a exportovat ji do formátu PDF.