# Build és debug beállítása VS Code-ban

## Feladat AI ügynöknek

Állítsd be a projektet úgy, hogy:

- A `Ctrl+Shift+B` menüben választható legyen a **Build Debug** és a
  **Build Release**.
- A `Ctrl+Shift+D` Run and Debug listában külön **Debug** és **Release**
  konfiguráció jelenjen meg. Az `F5` a kiválasztott változatot fordítsa
  és indítsa a megfelelő hibakeresővel.

## Teendők

1. Vizsgáld meg a projekt buildrendszerét, konfigurációit, indítási módját
   és a telepített eszközöket. A projekt saját beállításaiból állapítsd meg
   a fordítási parancsokat, útvonalakat, kimeneti fájlokat, valamint a
   szükséges hibakeresőt és paramétereit.
2. Készítsd el vagy egészítsd ki a `.vscode/tasks.json` fájlt két külön build
   feladattal. Egyik se legyen alapértelmezett, hogy a választólista
   megjelenjen.
3. Készítsd el vagy egészítsd ki a `.vscode/launch.json` fájlt két külön
   indítási konfigurációval. Mindkettő `preLaunchTask` értéke a megfelelő
   build feladatra mutasson, és a megfelelő kimeneti fájlt használja.
4. Ha a projekt igényli, állítsd be a `.vscode/settings.json` fájlban a
   szerkesztőhöz szükséges paramétereket is. Ezek nem helyettesítik a build
   tényleges beállításait.
5. Ha a buildrendszer generált fájlokat használ, szükség esetén generáld
   azokat újra a projekt saját eszközeivel. A Release valódi Release
   konfiguráció legyen, ne a Debug kimenetének másolata.

Ne írj be más projektből átvett eszközútvonalat vagy célparamétert. Őrizd meg
a meglévő felhasználói módosításokat; ütközés esetén kérj útmutatást.

## Mappa és fájlok létrehozása Windows PowerShellben

A terminált a projekt gyökérmappájában nyisd meg, és először ellenőrizd a
helyét a `Get-Location` paranccsal. Az alábbi parancs csak a hiányzó mappát
és fájlokat hozza létre; meglévő fájlt nem ír felül.

```powershell
$ErrorActionPreference = 'Stop'
$vscode = Join-Path (Get-Location).Path '.vscode'
if ((Test-Path -LiteralPath $vscode) -and
    -not (Test-Path -LiteralPath $vscode -PathType Container)) {
    throw 'A .vscode már létezik, de nem mappa. Ellenőrizd, mielőtt módosítod.'
}
if (-not (Test-Path -LiteralPath $vscode)) {
    New-Item -ItemType Directory -Path $vscode | Out-Null
}
foreach ($name in @('tasks.json', 'launch.json')) {
    $file = Join-Path $vscode $name
    if (-not (Test-Path -LiteralPath $file)) {
        New-Item -ItemType File -Path $file | Out-Null
    }
}
```

Ezután töltsd fel a fájlokat az alábbiak alapján. A `settings.json` csak
akkor szükséges, ha az adott projekthez indokolt. Meglévő fájlba a hiányzó
bejegyzéseket illeszd be, ne cseréld le a teljes tartalmát. Ha az ügynök nem
tudja futtatni a parancsot vagy nincs írási joga, jelezze a pontos hibát;
ne állítsa, hogy a fájl elkészült.

## Feladatsablon

Az alábbi `tasks.json` sablonban a `<...>` értékeket a projektből megállapított
valós parancsokra és argumentumokra kell cserélni. A `command` csak a
végrehajtható programot tartalmazza; az argumentumokat az `args` tömb külön
elemeiben add meg. Ha nincs argumentum, az `args` legyen `[]`. Szükség esetén
add meg az eszközök elérési útját az `options.env` alatt.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Debug",
      "type": "process",
      "command": "<build-eszkoz>",
      "args": ["<debug-argumentum>"],
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build",
      "problemMatcher": []
    },
    {
      "label": "Build Release",
      "type": "process",
      "command": "<build-eszkoz>",
      "args": ["<release-argumentum>"],
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build",
      "problemMatcher": []
    }
  ]
}
```

Az üres `problemMatcher` helyett a fordítóhoz illő matcher használható, ha
az elérhető. Mindkét task `group` értéke maradjon `build`, és egyik se kapjon
`isDefault: true` beállítást.

## Indítási sablon

Az alábbi `launch.json` **minta**, nem minden projektre azonnal használható.
A `<...>` értékeket cseréld le, majd egészítsd ki a kiválasztott debug
bővítmény által megkövetelt mezőkkel. A `program` mező például egyes natív
alkalmazásoknál használatos; más hibakereső vagy beágyazott cél esetén más
mezők szükségesek. A bővítmény típusát és sémáját ne találgasd: ellenőrizd a
telepített bővítmény dokumentációját vagy a projekt meglévő beállításait.

Beágyazott cél esetén ellenőrizd, hogy a hibakeresőhöz szükséges
eszközcsomag telepítve van-e. Az indítási konfiguráció eszköznevét a
hibakereső saját eszközadatbázisából válaszd: az eltérhet a projekt vagy az
IDE által használt névtől. Hiányzó csomagnál telepítsd a megfelelő csomagot,
majd ellenőrizd, hogy a bővítmény felismeri a kiválasztott eszközt.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug",
      "type": "<hibakereso-tipusa>",
      "request": "launch",
      "preLaunchTask": "Build Debug",
      "program": "${workspaceFolder}\\<debug-kimenet>"
    },
    {
      "name": "Release",
      "type": "<hibakereso-tipusa>",
      "request": "launch",
      "preLaunchTask": "Build Release",
      "program": "${workspaceFolder}\\<release-kimenet>"
    }
  ]
}
```

A `preLaunchTask` pontosan egyezzen a feladat `label` értékével. A
helyettesítő értékeket ne hagyd a kész beállításokban; a Windows-útvonalakban
JSON-on belül `\\` szükséges. A Release optimalizálás vagy hiányzó debug
információ miatt nem feltétlenül alkalmas részletes hibakeresésre.

## Ellenőrzés

- Ellenőrizd a VS Code-fájlok szintaxisát és a task–launch hivatkozásokat.
- Futtasd mindkét fordítást, és ellenőrizd a megfelelő kimeneti fájlokat.
- Az indítást csak megfelelő környezetben, külső eszközre történő feltöltést
  csak engedéllyel tesztelj. Jelezd a figyelmeztetéseket és azt is, ha az
  indítást nem tudtad ellenőrizni.
