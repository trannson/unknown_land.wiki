# Technická dokumentace

**Package**

**entities**

Jedná se o složku, kde se nachází všechny bytosti hry. Každá bytost rozšiřuje třídu **Entity**.

CLASSES

**ENTITY**
Stará se o uchovávání x, y pozice bytosti na mapě.
Obsahuje metody na vytvoření 3 hitboxů: 
- hitbox - hitbox na kolize s prostředím
- dmgHitbox - hitbox na poškození
- weaponHitbox - hitbox na zbraně/útok

Dětské třídy: **Player, Enemy, Merchant**

**ENEMY**

Abstraktní třída pro příšery. Každá příšera má svoje životy, sílu, rychlost, hitboxy a animace. Animace se mění podle toho co právě dělá. Jestliže je v blízkostí weaponHitboxu hráč, animace se přepne na útok a příšera se přestane na chvíli hýbat. Jestliže dostane poškození od hráče, budou se lišit předchozí životy od aktuální, animace se přepne na animace probliknutí a přeruší svoji minulou akci a animaci. 

Vykreslování - podle ticků, nastaví se rychlost animace a podle ticků se nastaví část obrázku animace s tím, že se kontroluje, kolik má animace obrázků - GetAniAmount, GetAttackAmount.

Příšery pronásledují hráče pokud je v blízkosti. Vypočítají se x, y vzdálenosti a také nejbližší vzdálenost pomocí Pythagorovy věty. Nejbližší vzdálenost se pak normalizuje, aby vyšel výsledek v rozmezí -1 až 1, abychom mohli pouze nastavit směr. Příšery se hýbou podle jejich rychlosti. Jestliže hráč není v blízkosti příšer, příšera se hýbe náhodně tím, že se vybere číslo 1 až 4 a každé číslo bude jeden směr.

S příšerou nejde pohnout, jelikož se nastavuje x, y pozice na tempX, tempY, což je předchozí pozice příšery, když se ještě hýbal. Tímto zamezíme, že hráč by posunul příšeru do nějaké pozice, kde by se nemohl hýbat.

Dětské třídy: **EyeBall, Necromancer, Skeleton, Zombie**

**ENEMYMANAGER**

Třída hlavně na to, aby se spawnovali náhodně příšery v dungeonu. Příšera se bude moct spawnout pokud je hodnota tilu v collision txt map **8**. Pro každou příšeru se nastaví spawnRate. Vygenerujeme si náhodné číslo do 100 a podle spawnRatu se spawne určitá příšera. Příšery se přidávají do Arraylistu, aby to bylo přehledné. Ve vykreslování - renderu se pouze iteruje přes celý Arraylist, takže se vykreslí všechny příšery. Musíme mít druhý Arraylist na příšery, které chceme odstranít například kvůli tomu, že jejich životy jsou menší jak 0. Nelze odstranit ihned z Arraylistu, jelikož se neustále v každém snímku iteruje. Mohlo by to vyvolat error. Počkáme až skončí celá iterace a pak ji odstraním z Enemy Arraylistu. Příšery se spawnují náhodně podle času. Vybírá se totiž vždycky hodina, kdy se spawne. V noci se spawnují častěji, jelikož se rozmezí hodin, ze kterého se vybírá spawnovací hodina, se zmenší. Počet příšer je omezený na 8 na dungeon.

**PLAYER**

Vykreslování hráče funguje stejně jako u **ENEMY*, pomocí ticků. Hráč se však pohybuje podle key inputu, které dostavá od **PLAYSTATE**. Mouse input taky dostává od **PLAYSTATE**. Kontroluje se opět hráčova akce a animace. Aby se animace nepřekrývali tak, když probíhá jedná akce, ostatní akce se nastaví na FALSE takže se zakážou. Když hráč však obdrží poškození - hit, animace probliknutí se stává aktuálním automaticky ihned. S hráčem opět nejdou hnout jinak než s pomocí **W A S D**, při stání se totiž aktualizuje pozice na tempX, tempY, což je poslední pozice, kdy se hráč hýbal. Hráčovi se mění weaponHitboxy podle toho, jak právě stojí. Nemůže mít totiž weaponHitbox napravo, když právě utočí doleva například. Hráčovi se nastaví obrázek - sprite podle toho, jaký meč drží v inventáři - jestli je _activeSlotIdx_ na meči.¨

**Package**

**features**

CLASSES

Jedná se o složku, kde se nacházejí prvky hry - mince, health bar, inventář, quests - úkoly, obchod a raketa. Tyto prvky hry interagují s průběhem hry.

**COINMANAGER**

Uchovává aktuální stav hráčových mincí. Zároveň se stará o vykreslení obrázku mince a počet mincí na levý horní roh obrazovky. Za zabití nepřítele dostává hráč náhodný počet mincí od 5 do 25. Vykresluje se v závislosti na souřadnice kamery. Hráčovi mince nemohou jít do záporu.

**HEALTHBAR**

Uchovává aktuální počet životů hráče. Hráčovi životy jsou Rectangle. Když se hráčovi uberou životy, rectangle šířka se aktualizuje - bude menší, takže to vypadá, jak kdyby ztratil životy. Vykresluje se nad počtem mincí a zároveňv závislosti na souřadnice kamery.

**INVENTORY**

Stará se o vykreslování inventáře, částečně o dropování a sběru itemů. Inventář je vykreslen jako rectangle. Itemy se přidávají při sběru do inventory array listu. Vykreslování funguje díky iterování tohoto listu. Máme array list i na placeholdery. Kdybychom neměli, tak bychom při dropování itemů měli problém s tím, že se nám array list posune, dělá to automaticky. Abychom tomu zamezili, přidáme neviditelný item. Kvůli tomuhle je upravena funkce pro přidání itemů do inventáře. Kontroluje, jestli není placeholder array list prázdný. Jestli není, nahradíme neviditelný item za item, co jsme teď posbírali. Na inventář rectangle vykresluju samozřejmě malé rectangly, které fungují jako sloty. Kreslíme také active slot, což je položka v inventáři, kterou hráč drží. To je taktéž rectangle, ale s červenou barvou.

**INVENTORYMANAGER**

Stará se hlavně o key inputy a taky trochu o vykreslení inventáře. Díky tomu, že se stará o key inputy, můžeme měnit active slot inventáře - položka, kterou hráč drží, můžeme vyhazovat a sbírat itemy a také vyměňovat si pořadí itemů v inventáři. Zároveň se stará, aby se popis itemu vyzobrazoval v levém dolním rohu obrazovky.

- **Sbíraní itemů** - pomocí tlačítka **F**. Kontroluje se velikost inventáře + velikost placeholder array listu, nemůžeme přidávat, jestliže v placeholder array listu nic není a velikost inventáře je maximální - 8. Zároveň se kontroluje, jestli je hráčův solid hitbox na hitboxu(rectanglu) itemu. V **ITEMMANAGERU** se pak kontroluje, jestli je to jídlo atd... Vše vysvětleno dole v **ITEMMANAGER**.

- **Dropování itemů** - pomocí tlačítka **Q**. Kontroluje se, jestli je velikost inventáře větší jak 0. Kontroluju se také active slot - to, co hráč drží a také to, co chce vyhodit. Jestliže je item INVIS - neviditelný, tak se nic nevyhazuje. Jestliže je item FOOD, kontroluje se, jestli je kvantita větší jak 1, jestli ano, vytvoříme stejný nový item a nastavíme jeho souřadnice na místo, kde hráč stojí, a přidáme ho do array listu itemů pro danou planetu. Jestli je kvantita menší jak 1, nahradíme item v inventáři neviditelným itemem, itemu nastavíme souřadnice, kde hráč stojí, a nakonec ho přidáme do array listu itemů pro danou planetu. Dropování nefunguje, když zrovna probíhá akce vyměňovaní pořadí itemů v inventáři.

- **Vyměňování pořadí itemu v inventáři** - položka, kde je active slot se označí pomocí **ENTER**, hráč pak může vybrat další položku, se kterou ji vymění a vymění ji opět **ENTEREM**. Na první položku se vykreslí bílý rectangle, aby hráč věděl, co označil. Výměna poté probíhá změnou pozicí v array listu inventáře. Nelze vyměňovat placeholder s placeholderem.

- **Pohyb v inventáři** - pohybuje se buď tlačítkami **1 - 9** nebo šipkami **LEFT/RIGHT**. Kontroluje se, jestli je index v rozmezí velikost inventáře. Pohyb funguje změnou souřadnic x, y active slotu. Ta se mění podle indexu.

**QUESTS**

Stará se o vykreslení textu úkolu. Udržuje v sobě číslo úkolu a podle toho aktualizuje switch case v metodě _drawQuest_. Podle čísla úkolu zobrazí určitý text úkolu.

**SHOP**

Stará se o vykreslení obchodu obchodníka. Obchod funguje na stejném principu jako inventář. Itemy se však generují již při inicializaci. Generují se náhodně podle jejich rate. Při nakupování od něho se opět item nahradí neviditelným itemem. Vykresluje se také nápověda v pravém dolním rohu, aby hráč věděl, co dělat. Používá opět souřadnice kamery s offsetem. Active slot se mění, když používáme šipky **UP/DOWN**. S šipkou UP se dostaneme do obchodu. Vymaže se červený rectangle v inventáři hráče a nakreslí se do obchodu. S šipkou DOWN to funguje naopak. Při kupování se odeberou hráčovi mince a při prodeji se mu přidají. Kontroluje se proto, jestli má hráč dostatek minci, aby item koupil.

**SPACESHIP**

Stará se o vykreslení rakety na správném místě, o vykreslení navigace a o vykreslení nápovědy. Souřadnice rakety se mění při změnu planety, a tak se musí aktualizovat. Navigace ze začátku má pouze jedinou planetu. Na každou planetu se kreslí kolečko, aby hráč věděl, jakou planetu označil. Ze začátku bude moct tedy označit pouze jednu a proto je index - _markIdx_ nastaven na 0. Jakmile hráč použije mapu, _markIdx_ se změní na 1 a bílou planetu s otazníkem nahradíme lávovou planetou. Pomocí metody _drawMark_ a switch case může hráč změnit pozici kolečka a název planety. Jestliže se nejedná o planetu, kde právě teď je, tak se mu objeví nápověda, aby zmačkl **ENTER**. Tím se pozice rakety a hráče změní a samozřejmě také obrázek planety - pozadí. Navigace se vykresluje, když je hráč v rectanglu rakety a zmáčkne **F**.

**Package**

**items**

CLASSES

**ITEM**

Abstraktní třída pro všechny věci - itemy. Udržuje informace o pozici, o názvu obrázku itemu, o výšce a šířce, o ceně, o typu itemu a o tom, kolik přidává životů, když se použije. Stará se o vykreslení itemu a jeho popisu a také obsahuje metodu pro použití itemu. 

- metoda _use_ - kontroluje, jestli je věc jídlo. Pokud ano, může se použít. Zde musíme kontrolovat, kolik má hráč životů. Když má hráč plný počet životů, jídlo se nesní. Když bude hodnota, která bude přidaná jídlem sečte s aktuálním počtem životů hráče, větší jak maximální počet životů hráče, tak se přidá počet životů, které hráčovi chybí. Tím zamezíme, aby měl hráč víc životů než je dovoleno. 
- metoda _render_ - kontroluje, jestli daný item nebyl náhodou sebrán ze země. Jestli ano, nekreslíme ho už na zemi. My ho vymažeme z array listu itemů dané planety, takže ta podmínka je pouze, kdyby nastala nějaká chyba. 

Dětské třídy: Food, Sword, Ball, FlashLight, InvisItem, MapItem, Pan, Radio, TeddyBear

**FOOD**

Dětská třída třídy ITEM. Na rozdíl od ITEM má jídlo kvantitu, které se zobrazí na jídle. 

- abstraktní metoda _clone_ - vytvoří identický item, ale s jinými souřadnicemi. Je potřeba pro dropování itemů, jelikož se musí vytvořit nový item s novými souřadnicemi.

**SWORD**

Dětská třída třídy ITEM. Na rozdíl od ITEM má metodu - getter pro barvu meče. Šlo to dát do konstruktoru, ale takhle to vypadá přehledněji.

**Package**

**map**

CLASSES

**MAP**

Stará se o vykreslení části obrázku, kde zrovna hráč je. Proto potřebuju aktuální souřadnice hráče. Tu získáme od třídy **CAMERA** Abychom zamezili vykreslování celé mapy neustále, tak probíhá _gc.drawImage_ pouze tehdy, když je dlaždice - tile v oblasti obrazovky/kamery.

**LOADMAPS**

Uložiště pro načtené mapy. Zamezí neustálé načítání map. V metodách nám vrací určitý PNG nebo TXT soubor na základě toho, jaký je aktuální level v **LEVEL** enum.

**Package**

**utils**

CLASSES

**COLLISION**

Načitá se nejdřív textový soubor s čísly. Tyto čísla reprezentují dlaždice - tiles mapy. Nastavil jsem si, aby 1 byl solid tile a 0 byl non-solid tile, respektive dlaždice, kterou půjde projít. 

- metoda _isSolid_ - kontroluje textový soubor a na základě pozice x, y hráče se kontroluje, kde právě v tom textovém souboru nachází. Jestliže je pozice x,y hráče na PNG mapě stěna například, tak v textovém souboru bude dlaždice nastavena na číslo 1. Takhle to funguje pro všechny objekty a stěny. Zároveň se kontroluje, jestli číslo dlaždice není 2 nebo 3. 2 reprezentuje teleport do dungeonu a 3 reprezentuje teleport z dungeonu na planetu. 

- metoda _isMoveValid_ - kontroluje, jestli nejsou všechny rohy solid hitboxu hráče rovné číslu 1. Jestliže nejsou, hráč bude moct projít skrz.

- metoda _isSpawnAble_  - kontroluje, jestli se dlaždice rovná 8. Jestli ano, vrátí TRUE.
- metoda _isSpawnValid_ - kontroluje, jestli všechny rohy hitboxu enemy/itemu se rovnají číslu 8. Jestli ano, tak vrátí TRUE a bude se v tom místě moct spawnout.

**LOADFILES**

Třída pro načítání PNG, TXT souboru.

- metoda _LoadImage_ - načte celý PNG a uloží ho do Image datového typu.
- metoda _LoadSubImages_ - načte celý PNG a uloží ho do 2D pole Image datového typu. Používá se například, aby se rozdělil velký obrázek do jednotlivých malých obrázku - například u animací či mapy. U mapy se používá, aby se nevykresloval hned celý obrázek kvůli optimalizaci a u animací, aby se rozdělil sprite obrázek do jednotlivých animací.
- metoda _LoadTxt_ - načítá textový soubor a odstraňuje mezery. Používá se pro načtení textového souboru s čísly na kolize. Uloží se do 2D pole datového typu int.
- metoda _LoadFont_ - načte font do datového typu Font.

**PLAYERDIRECTION**

Enum na animace hráče. Určí se, kolik má počet obrázku pro daný směr a danou animaci.

**VECTOR2D**

Enum na uložení 2 čísel datového typu double. Například na souřadnice.

**Package**

**gamestates**

CLASSES

**MENUSTATE**, **DEATHSTATE**, **PAUSESTATE**, **WINSTATE**, **SETTINGSSTATE**

Vytvářejí novou scénu s tlačítky, které jdou kliknout levým tlačítkem na myši. Stará se hlavně o vykreslení pozadí, implemetaci tlačítek a změnu stavu hry v enum **STATES**. Používá se VBOX na pozici tlačítek, BORDERPANE na pozici obrázku hráče a STACKPANE na vykreslení pozadí s tím, že BORDERPANE a VBOX překrývá STACKPANE. Při stisknutí tlačítka se změní enum **STATES**, která se používá v gameView. Také se rovnou nastaví scéna na jinou. Při stisknutí tlačítka MENU se vypne game loop. Nepotřebujeme ji totiž pro detekci stisknutí díky JAVAFX. V **MENUSTATE** se při stisknutí tlačítka **NEW GAME** či **LOAD GAME**(jestliže existuje save) zapíná hlavní game loop - _ANIMATIONTIMER_.

**PLAYSTATE**

Stará se o vykreslení hry a o key inputy. Jedná se o mozek té hry. Key inputy se vkládají do HashSetu a po uvolnění klávesy se z HashSetu odstraní.

- metoda _render_ - vykreslí všechny potřebné věci z jiných tříd - **PLAYER**, **INVENTORYMANAGER** atd. Zároveň se kontroluje v jakém **PLAYINGSTATES** jsme. **PLAYINGSTATES** enum uchovává informaci o tom, na jaké planetě/dungeonu se právě nacházíme. Volá _render_ ostatních tříd

- metoda _update_ - funguje jak render, akorát se nic nekreslí. Aktualizuje stav hry - souřadnice hráče, kamery, key inputy, atd. Volá _update_ ostatních tříd.

- metoda _nextLevel_ - kontroluje aktuální level hry. Podle toho nastaví **PLAYINGSTATES** enum a resetuje hráčovi souřadnice, PNG mapu, TXT kolizi, pozici rakety a pozici kamery.



- metoda _enterDungeon_ - nastaví **PLAYINGSTATES** na **DUNGEON1** a resetuje hráčovi souřadnice, PNG mapu, TXT kolizi, pozici rakety a pozici kamery. Hodnoty, na které se nastaví, se načítají z třídy **LEVELMANAGER** a **LOADMAPS**. Zároveň se spawnou itemy, jestliže nebyli už spawnuté.

- metoda _exitDungeon_ - nastaví **PLAYINGSTATES** na **DUNGEON1** a resetuje hráčovi souřadnice, PNG mapu, TXT kolizi, pozici rakety a pozici kamery. Hodnoty, na které se nastaví, se načítají z třídy **LEVELMANAGER** a **LOADMAPS**.

**Package**

**time**

CLASSES

**GAMETIME**

Jedná se o herní čas. Implementoval jsem si vlastní čas, který se odvíjí trochu od reálného času. Obsahuje nový thread, který každých 200ms spí a poté přidá k proměnné _minutes_ jednu minutu. Takže 200ms reálného času je 1 minuta herního času. Taktéž se stará o vykreslení času na obrazovce. K tomu používá pozici kamery.

**MAPBRIGHTNESS**

Kreslíme 4 velké rectangly černé. Jejich průhlednost se odvíjí od herního času. Jestliže je noc k opacity se přičítá, a tak udělá na displeji efekt tmy. U dne to funguje naopak. 4 Rectangly představují 4 části obrazovky, jelikož prostředek, kde je hráč, musí zůstat část, která bude viditelná. Jinak by hráč nic neviděl.

**Package**

**gamesave**

CLASSES

**GAMEDATA**

Jedná se o uložiště herních dat. Potřebná herní data - itemy, souřadnice, inventář, obchod, enemy, čas se ukládají ve třídě **GAMESAVE**. Implementuje třídu _Serializable_, aby se data mohly uložit.

**GAMESAVE**

Inicializuje a volá metody z tříd: **ENEMYSAVE**, **INVENTORYSAVE**, **ITEMSAVE**, **MAPSAVE**, **SHOPSAVE**.

Díky knihovnám _FileInputStream_, _ObjectInputStream_, _FileOutputStream_ a _ObjectOutputStream_ dokážeme uložit a načítat data do souboru .ser. 

Když ukládáme data, volá se metoda _initGameData_, která volá třídu playState a bere z ní data. Tyto data pak ukládá do **GAMEDATA**, která se pak uloží díky knihovnám do .ser souboru.

Když načítáme data, načítá se z .ser souboru do **GAMEDATA** a zavolá se metoda _extractGameData_, která vytáhne data z **GAMEDATA** a uloží je do určitých tříd pomocí getterů v playstate a setterů v jednotlivých třídách.

Ukládání a načítání dat však nefunguje pro některé datové typy, které jsem si vytvořil, například pro ITEMY a ENEMY. U itemů se ukládají souřadnice a jména itému a pak při načítání se tyto itemy opět vytvoří na základě jména a souřadnic. U příšer to funguje stejně, akorát potřebujeme uložit i životy příšer. 

**Package**

**view**

CLASSES

**CAMERA**

Stará se, aby byl hráč vždy vyzobrazen uprostřed obrazovky. To uděláme tím, že posouváme celý canvas pomocí _gc.translate_. Posouváme však v opačném směru, jak se posouvá hráč. Zároveň kontroluje, jestli jsme se dostali s kamerou už na konec mapy. Jestli ano, neposouváme kameru. - metoda _checkOutOfBounds_.

**GAMEVIEW**

Mozek toho, co se zobrazí. Zde se mění scény a inicializuje stage, canvas a pane. 

- metoda **render** - na základě **STATES** enum mění scény a nebo v případě **STATES.PLAY** volá _playState.render_, aby se začala zobrazovat hra jako taková. Při **STATES.WIN** a **STATES.DEATH** se ukončuje game loop, jelikož ji JAVAFX nepotřebuje na stisk tlačítek.

**Main Package**

CLASSES

**MAIN**

Zde inicializuje gameView. Rozšiřuje třídu **APPLICATION**

- metoda _startGameLoop_ - inicializuje **ANIMATIONTIMER** tím zapíná thread - vlákno a zapíná game loopu. V přepsané metodě **ANIMATIONTIMERU** volá _gameView.render_. Volá se 80x za vteřinu, což jsme si nastavili.

- metoda _stopGameLoop_ - zavolá metodu _stop_, která přepisuje **ANIMATIONTIMER** stop. Ta zastaví game loop thread a zároveň thread na herní čas. Metoda _stop_ se zavolá také, když zavřeme pomocí _gameView.close_ a nebo když klikneme na křížek v pravém horním rohu obrazovky hry.


[zpět na Home](https://github.com/trannson/unknown_land/wiki)

