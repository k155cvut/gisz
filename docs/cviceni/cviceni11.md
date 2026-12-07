---
icon: custom/vc-numeric-11-box
title: Cvičení 11
---

# Kartografická vizualizace dat

Prostorová data, která jsme v GIS získali nebo vytvořili, je potřeba vhodně prezentovat. Při tvorbě mapy volíme způsob grafického vyjádření jednotlivých datových vrstev s ohledem na charakter dat, účel mapy, její měřítko a cílovou skupinu uživatelů.


V tomto cvičení se zaměříme na kartografickou vizualizaci prostorových dat. Vytvoříme jednoduchou topografickou mapu, v níž bude podkladem digitální model reliéfu, který bude doplněn vybranými polohopisnými prvky (sídla, silnice, železnice). Pro jednotlivé vrstvy nastavíme vhodnou symbologii, popisky a vytvoříme mapovou kompozici.

Ve cvičení se naučíte
{: align=center style="font-size: 1.25rem; font-weight: bold; margin-bottom: 10px;"}

<style>
    .smaller_padding li {padding:.4rem .8rem !important;}
    .primary_color {color:var(--md-primary-fg-color);}
</style>

<div class="grid cards smaller_padding" markdown>

-   :material-palette:{ .xxxl .middle }
    {.middle style="display:table-cell;min-width:40px;padding-right:.8rem;"}

    nastavit vhodnou symbologii rastrových a vektorových dat
    {.middle style="display:table-cell;line-height:normal;"}

-   :material-format-letter-case:{ .xxxl .middle }
    {.middle style="display:table-cell;min-width:40px;padding-right:.8rem;"}
    
    pracovat s popisky geografických objektů
    {.middle style="display:table-cell;line-height:normal;"}

-   :material-map:{ .xxxl .middle }
    {.middle style="display:table-cell;min-width:40px;padding-right:.8rem;"}
    
    vytvořit mapovou kompozici a exportovat mapový výstup
    {.middle style="display:table-cell;line-height:normal;"}

</div>

<hr class="level-1">

## Symbologie rastrových dat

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


## Symbologie vektorových dat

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


### Příprava nové mapy

Na záložce *Insert* vytvořte novou mapu (*New Map*).

Do mapy přidejte následující datové vrstvy:

- digitální model reliéfu,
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


### Vizualizace výškopisu

Pro vrstvu `DMR` nastavte vhodnou symbologii.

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


### Vizualizace polohopisných prvků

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


### Popisky geografických objektů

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


### Vytvoření mapového listu

Na záložce *Insert* vytvořte novou mapovou kompozici (*New Layout*).

Zvolte formát papíru dle tvaru zobrazovaného území a požadovaného měřítka, např. **A4 – Landscape**.

Pomocí funkce *Insert → Map Frame* vložte do mapové kompozice vytvořenou mapu.

Nastavte měřítko mapy.

V případě potřeby aktivujte mapové pole (*Activate*) a upravte polohu zobrazovaného území.


### Doplnění kompozičních prvků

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


### Export mapy

Výslednou mapovou kompozici exportujte pomocí nástroje *Share → Export Layout*.

| Parametr | Hodnota |
| --- | --- |
| File Type | PDF |
| Resolution | 300 dpi |

Před exportem zkontrolujte čitelnost mapy, správnost legendy a přítomnost všech požadovaných kompozičních prvků.




<!-- ### Tvorba hydrologicky korektního rastrového modelu terénu
???+ note "&nbsp;<span style="color:#448aff">Pozn.</span>"
     Pro některé úlohy potřebujeme hydrologicky korektní model terénu, ve kterém budou respektovány spádnice a voda tedy teoreticky "nepoteče do kopce". Pro takové analýzy není vhodný klasický DMT, protože kvůli výpočetnímu procesu nesplňuje podmínky hydrologické korektnosti.

     Téma využití GIS pro hydrologické analýzy je jednou z náplní volitelného předmětu [GIS v krajinném inženýrství](https://storm.fsv.cvut.cz/pro-studenty/predmety/magisterske-studijni-programy/geodezie-a-kartografie-mgr/gis-v-krajinnem-inzenyrstvi/?lang=cz).

**1.** Hydrologicky korektní model se vypočte funkcí [*Topo To Raster*](https://pro.arcgis.com/en/pro-app/latest/tool-reference/3d-analyst/topo-to-raster.htm), kterou najdeme v rozšíření *3D Analyst*.

**2.** Do této funkce je možné přidat více vstupních dat než v případě *Create TIN*. Veškerá vstupní data je potřeba oříznout dle okresu, jinak by byla počítána nadbytečná data, což by mohlo výrazně zvýšit čas výpočtu. Základní vrstvou bude opět *Vrstevnice zdůrazněná* s typem *Contour*. 

**3.** Dále přidáme tři pomocné vrstvy (ty nemusejí být nutnou součástí funkce, slouží ke zpřesnění výsledku). První z nich budou tvořit vodní toky ze ZABAGED. Pro výpočet je zásadní, aby byla vrstva vodních toků správně orientovaná, tedy po proudu. Vizuální kontrolu lze provést změnou symbologie vrstvy, přičemž nahradíme obyčejnou linii za linii se šipkou na konci. Důležité je pro výpočet vyfiltrovat pouze nadzemní toky. Nastavíme typ *Stream*.

<figure markdown>
  ![Vodni toky](../assets/cviceni10/vt.png){width="900"}
  <figcaption>Ukázka správného směru vodních toků</figcaption>
</figure>

**4.** Druhou pomocnou vrstvu budou tvořit vodní plochy opět ze ZABAGED. Té přiřadíme typ *Lake*. Jako třetí přidáme polygon okresu, čímž docílíme oříznutí výstupního rastru. Pro okres nastavíme typ *Boundary*.

**5.** Opět je potřeba nastavit velikost buňky, tedy *Output cell size*, která se zvolí obdobně jako v předchozích případech.

**6.** Další parametry funkce ponecháme ve výchozím nastavení. Jedná se o pokročilé parametry, jejichž úprava souvisí s následným dalším využitím rastru. Pokud bychom je v budoucnu potřebovali, získáme více informací v dokumentaci.

<figure markdown>
  ![Topo To Raster](../assets/cviceni10/topotor.png)
  <figcaption>Hodnoty funkce Topo To Raster</figcaption>
</figure>

???+ note "&nbsp;<span style="color:#448aff">Úprava symbologie rastru</span>"
     Po vybrání rastrové vrstvy můžeme v horní liště *Raster Layer* měnit její symbologii, viditelnost či způsob převzorkování (*Resampling Type*). Díky úpravě těchto parametrů lze z rastrových digitálních modelů terénu vyčíst informace, které nejsou na první pohled zřejmé. Například změna *Resapling Type* z *Nearest Neighbor* na *Bilinear* naprosto vizuálně odstraní pixelování rastru. 

     V horní liště *Data* je možné pro některé rastry vybrat předpřipravené *Processing Templates*, díky čemuž lze změnit hodnoty rastru. Ku příkladu při importu služby DMR 5G ze ZABAGED se zobrazují hodnoty rastru od 0 do 255. Pro zjištění přesných výšek je potřeba nastavit *Processing Template* na *None*.

     Díky těmto úpravám můžeme DMT používat jako podkladovou vrstvu pro řadu vizualizací.

<figure markdown>
  ![DMT symbologie](../assets/cviceni10/dmt_sym.png)
  <figcaption>Ukázky různých možností symbologie totožného rastru</figcaption>
</figure>
-->