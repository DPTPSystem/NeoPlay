# NeoPlay
* DPTP System - NeoPlay - Neo Geo music player
* title:		main program, VGM Player (Neo Geo)
* autor:		DPTP System - Tóth Péter
* pcb created:	2020.07.07.
* date:			2024.02.01.
* new date:		2026.12.26.
* email:		don_peter[kukac]freemail[pont]hu
* device:		Special adapter and develop device
* platform:		STM32CubeMX 6.4, STM32CubeIDE 1.14.1, C Code
* mcu:			STM32F407ZET6 RAM：192K FLASH：512K FREQ：168MHz
* spec. ICs:	YM2610, YM3016D, RC4558D, LM4880D, JRC2066D or NJM2066D
* AI:           GitHub Copilot (VS Code)

![DPTP System](https://github.com/DPTPSystem/NeoPlay/blob/main/images/ngvgmplayer.PNG "DPTP System")

# Leírás
Egy már évek óta dédelgetett álom, amelynek már többedjére fogok neki, de sajnos az időhiány és más projektek priorítása késlelteti a kivitelezést. Az eszköz illetve egy prototíps PCB már 2020-ban elkészült, amely arra vár, hogy a fejlesztőpanel segítségével feléledjen. Az eszköz, ha elkészül és nem becsültem alá az erőforásokat, akkor a 90'-es évekből amolyan retro játékzenéket lejátszó eszköz lesz, amelyhez hasonlót már korábban bemutattam, annyi külömbséggel, hogy a mostani hardver a Neo Geo eredeti hangproceszorát foglya megszólaltatni. Nem kis feladat lesz a megfelelő fejlesztés, de remélem a korábbi tapasztalatok, amelyeket a hasonló SEGA-s projekteknél hazsnáltam segítenek, hogy sikerrel járjak. Tehát hasngsúlyozom, hogy a kapcsolás és áramköri tervek egy olyan prototípus adapterének tervei, amely még erősen hibás lehet illetve nem tartalmazza az MCU-t és egyébb speciális perifériákat. A fejlesztő panel egy [STM32F407ZET6 Development Board](https://github.com/DPTPSystem/NeoPlay/blob/main/images/stm32f407zet6_development_board.JPG). Az adapter úgy van tervezve, hogy a fejlesztő alaplapra felülről rá kell nyomni. 

# Prototipus
A prototípus tartalmaz hibákat, amely egyből szembe tűnik és felfedezett hiba és még nincs javítva az az, hogy az adapter és a fejlesztő lap szélső csatlakozósor 1 raszterrel keskenyebb 
lett, így azt majd a következő tervmódosításnál korrigálni szükséges.

# Folyamat
A projekt lassan halladva fog felépülni, elsőnek csak egy alap programot készítek el, amely hibamentesen fordúl és készen álnak a szükséges perifériák felkonfigurálva.
Ezt követően készítem el a szükséges drivereket, amelyek már majd a speciális IC-ket kezelik, majd ezek után írom meg a VGM zene lejátszáshoz szükséges feldolgozó struktúrát.
Reményeim szerint talán még ebben az évben megszólalhat az eszköz.

# Projekt haladás
* 2024.02.01. - alap dokumentációk összekészítése (újra)
* 2024.02.02. - alap program az összes szükséges alap periféria beállítással és 1uS-os timer megszakítással a főciklusban kész. Projekt fórdul.
* 2024.02.03. - néhány fontos dokumentáció csatolva, CubeMX-ben javítva az egyes ki és bemenetek, dio driver hozzáadva a projekthez, LED-ek kezelése megírva, tesztelésre vár
* 2024.02.09. - io driver javítva, LED villlogás tesztelve
* 2026.12.26. - dio drivert eltávolítottam, mert a korábbi tapasztalatok azt mutatják, hogy nagy az erőforrás igénye, tiszta munkaterülettel indulunk, AI segítségével. 

# Cél
Neo Geo arcade vagy másként játéktermi játék zenéinek eredeti, de speciális egyedi hardveren történő lejátszása.
További célok, hogy a következő komponesek, perifériák elérhetőek legyenk: USB, SPI memória, SD kártya, I2C, OLED kijelzés

# Prototípus

![DPTP System](https://github.com/DPTPSystem/NeoPlay/blob/main/images/neoplay_pcb_2.jpg "DPTP System")
