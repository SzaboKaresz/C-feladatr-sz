# Projektfájlok leírása – Labirintus Játék (C feladat)

Ez a dokumentum részletesen bemutatja a C feladathoz tartozó összes fájlt:
- `Methods.cs` – a megadott metódusok implementációja
- `style.css` – a weboldal stíluslapja
- `index.html` – magyar nyelvű weboldal
- `indexEn.html` – angol nyelvű weboldal

---

## 1. Methods.cs

### Általános felépítés

A fájl egy C# konzolalkalmazás (`ConsoleApp23` névtér, `Program` osztály). Az osztályban statikus metódusok vannak, amelyek a labirintus térképével dolgoznak. A térkép minden esetben egy `char[,]` típusú kétdimenziós tömb, ahol minden elem a térkép egy mezőjét jelöli.

---

### Engedélyezett karakterek tömbje

```csharp
static readonly char[] validChars = new char[]
{
    '.', '█', '╬', '═', '╦', '╩', '║', '╣', '╠', '╗', '╝', '╚', '╔'
};
```

Ez a tömb tartalmazza az összes olyan karaktert, ami szerepelhet a labirintus térképén. A `readonly` kulcsszó azt jelenti, hogy ez a tömb az inicializálás után nem módosítható. Az `IsInvalidElement` metódus ebből a tömbből ellenőrzi, hogy egy karakter szabályos-e vagy sem.

---

### Iránymeghatározó segédfüggvények

```csharp
static bool OpensNorth(char c) { ... }
static bool OpensSouth(char c) { ... }
static bool OpensWest(char c) { ... }
static bool OpensEast(char c) { ... }
```

Ez a négy függvény azt mondja meg, hogy egy adott karakter nyitott-e egy adott irányba. Például az `═` karakter nyugat és kelet felé nyitott, de észak és dél felé nem. A `╬` kereszteződés karakter mind a négy irányba nyitott.

Ezeket a függvényeket a `GetUnavailableElements` metódus használja, amikor azt vizsgálja, hogy egy járatkarakter elérhető-e a szomszédaitól.

Például `OpensNorth`:

```csharp
static bool OpensNorth(char c)
{
    return c == '║' || c == '╬' || c == '╣' || c == '╠' || c == '╩' || c == '╝' || c == '╚';
}
```

Ez felsorolja az összes karaktert, amelynek van észak felé nyíló vége. Ha a kapott karakter bármelyik ezek közül, akkor `true`-t ad vissza.

---

### IsPassage – segédfüggvény

```csharp
static bool IsPassage(char c)
{
    return c != '.' && c != '█';
}
```

Ez egy egyszerű segédfüggvény. Visszaadja, hogy egy karakter járatkarakter-e. Egy karakter akkor járat, ha nem `.` (kitöltő fal) és nem `█` (terem). Ezt több metódus is használja, hogy ne kelljen minden helyen ugyanezt az ellenőrzést megismételni.

---

### GetRoomNumber

```csharp
static int GetRoomNumber(char[,] map)
{
    int count = 0;
    for (int i = 0; i < map.GetLength(0); i++)
    {
        for (int j = 0; j < map.GetLength(1); j++)
        {
            if (map[i, j] == '█')
                count++;
        }
    }
    return count;
}
```

**Mit csinál:** Megszámolja, hány kincses terem (`█`) van a térképen.

**Hogyan működik:** Két egymásba ágyazott `for` ciklus végigmegy a kétdimenziós tömb minden elemén. A külső ciklus a sorokat járja be (`i`), a belső ciklus az oszlopokat (`j`). Ha az adott mező értéke `█`, növeli a számlálót. A végén visszaadja a számlálót.

`map.GetLength(0)` a sorok számát adja vissza, `map.GetLength(1)` az oszlopok számát.

---

### GetSuitableEntrance

```csharp
static int GetSuitableEntrance(char[,] map)
{
    int rows = map.GetLength(0);
    int cols = map.GetLength(1);
    int count = 0;

    for (int j = 0; j < cols; j++)
    {
        if (IsPassage(map[0, j])) count++;
        if (IsPassage(map[rows - 1, j])) count++;
    }

    for (int i = 1; i < rows - 1; i++)
    {
        if (IsPassage(map[i, 0])) count++;
        if (IsPassage(map[i, cols - 1])) count++;
    }

    return count;
}
```

**Mit csinál:** Megszámolja, hány kijárat van a labirintusból. Kijárat csak a térkép szélén lehet – ahol a szélen járatkarakter van, ott ki lehet jutni.

**Hogyan működik:** Két külön ciklussal vizsgálja a széleket.

Az első ciklus az első sort (`map[0, j]`) és az utolsó sort (`map[rows - 1, j]`) vizsgálja végig oszloponként.

A második ciklus az első oszlopot (`map[i, 0]`) és az utolsó oszlopot (`map[i, cols - 1]`) vizsgálja soronként. Ez `i = 1`-től `rows - 2`-ig megy, hogy a sarkokat ne számoljuk kétszer (azokat már az első ciklus vizsgálta).

Ha az adott szélső mező járatkarakter, az egy kijárat, tehát növeljük a számlálót.

---

### IsInvalidElement

```csharp
static bool IsInvalidElement(char[,] map)
{
    for (int i = 0; i < map.GetLength(0); i++)
    {
        for (int j = 0; j < map.GetLength(1); j++)
        {
            bool found = false;
            foreach (char valid in validChars)
            {
                if (map[i, j] == valid)
                {
                    found = true;
                    break;
                }
            }
            if (!found) return true;
        }
    }
    return false;
}
```

**Mit csinál:** Megnézi, hogy van-e a térképen olyan karakter, ami nem engedélyezett. Ha igen, `true`-t ad vissza, ha minden rendben, `false`-t.

**Hogyan működik:** Végigmegy a térkép minden mezőjén. Minden mezőnél megvizsgálja, hogy a `validChars` tömbben szerepel-e az adott karakter. Ha nem szerepel benne (`found` értéke `false` marad), akkor rögtön visszaad `true`-t, azaz talált szabálytalan karaktert. Ha minden mezőn végigment és mindenütt érvényes karaktert talált, akkor `false`-t ad vissza.

A `break` azért van ott, hogy ha már megtalálta az egyezést a `validChars` tömbben, ne folytassa feleslegesen a keresést.

---

### GetUnavailableElements

```csharp
static List<string> GetUnavailableElements(char[,] map)
{
    List<string> unavailables = new List<string>();
    int rows = map.GetLength(0);
    int cols = map.GetLength(1);

    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            if (!IsPassage(map[i, j])) continue;

            char c = map[i, j];
            bool reachable = false;

            if (i > 0 && IsPassage(map[i - 1, j]) && OpensSouth(map[i - 1, j]) && OpensNorth(c))
                reachable = true;

            if (i < rows - 1 && IsPassage(map[i + 1, j]) && OpensNorth(map[i + 1, j]) && OpensSouth(c))
                reachable = true;

            if (j > 0 && IsPassage(map[i, j - 1]) && OpensEast(map[i, j - 1]) && OpensWest(c))
                reachable = true;

            if (j < cols - 1 && IsPassage(map[i, j + 1]) && OpensWest(map[i, j + 1]) && OpensEast(c))
                reachable = true;

            if (i == 0 || i == rows - 1 || j == 0 || j == cols - 1)
                reachable = true;

            if (!reachable)
            {
                unavailables.Add(i + ":" + j);
            }
        }
    }

    return unavailables;
}
```

**Mit csinál:** Visszaadja azoknak a járatmezőknek a pozícióját, amelyekhez egyetlen szomszédos mezőről sem lehet eljutni. Tehát olyan járatkaraktereket keres, amelyek „lebegnek" – nincs mellettük semmi, ami csatlakozna hozzájuk.

**Hogyan működik:** Végigmegy minden mezőn. Ha az adott mező nem járatkarakter, átugorja (`continue`). Ha járat, akkor megnézi a négy szomszédját:

- **Észak szomszéd** (`i - 1`): Csak akkor számít, ha létezik (`i > 0`), járat, és dél felé nyitott (`OpensSouth`). Emellett a vizsgált karakternek is nyitottnak kell lennie észak felé (`OpensNorth(c)`). Ha mindkét feltétel teljesül, akkor ez a két mező ténylegesen csatlakozik egymáshoz.
- **Dél, Nyugat, Kelet szomszéd**: ugyanez a logika, megfelelő irányokkal.

Ha a mező a térkép szélén van, azt automatikusan elérhetőnek tekintjük, mivel az a kijárat.

Ha egyik szomszéd sem csatlakozik, a pozíciót `"sor:oszlop"` formátumban hozzáadjuk a listához.

---

### GenerateLabyrinth

```csharp
static char[,] GenerateLabyrinth(List<string> positionsList)
{
    if (positionsList == null || positionsList.Count == 0)
        return null;

    int minRow = int.MaxValue, maxRow = int.MinValue;
    int minCol = int.MaxValue, maxCol = int.MinValue;

    foreach (string pos in positionsList)
    {
        string[] parts = pos.Split(':');
        int row = int.Parse(parts[0]);
        int col = int.Parse(parts[1]);

        if (row < minRow) minRow = row;
        if (row > maxRow) maxRow = row;
        if (col < minCol) minCol = col;
        if (col > maxCol) maxCol = col;
    }

    int rows = maxRow - minRow + 1;
    int cols = maxCol - minCol + 1;

    char[,] map = new char[rows, cols];
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++)
            map[i, j] = '.';

    foreach (string pos in positionsList)
    {
        string[] parts = pos.Split(':');
        int row = int.Parse(parts[0]) - minRow;
        int col = int.Parse(parts[1]) - minCol;
        map[row, col] = '═';
    }

    return map;
}
```

**Mit csinál:** Egy pozíciólistából létrehoz egy labirintus térképet. A lista elemei `"sor:oszlop"` formátumú stringek, amelyek egymáshoz kapcsolódó járatok pozícióit jelölik.

**Hogyan működik lépésről lépésre:**

1. **Null/üres ellenőrzés:** Ha a lista üres vagy null, visszaad `null`-t, mert nem lehet belőle térképet csinálni.

2. **Méretmeghatározás:** Végigmegy a listán, és megkeresi a legkisebb és legnagyobb sor- és oszlopindexet. Ezekből számítja ki a térkép szükséges méretét. Az `int.MaxValue` és `int.MinValue` azért jó kiindulópont, mert az első valódi érték mindenképpen felülírja őket.

3. **Térkép létrehozása:** Létrehoz egy `rows × cols` méretű tömböt, és minden mezőt `.` karakterrel tölt fel.

4. **Járatok elhelyezése:** Újra végigmegy a listán, és a megadott pozíciókra `═` karaktert helyez. A pozíciókból kivonja a minimális sor- és oszlopindexet (`- minRow`, `- minCol`), hogy a térkép bal felső sarkától indexelje a pozíciókat.

---

## 2. style.css

### Alapbeállítások

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

A `*` szelektor minden HTML elemre vonatkozik. A `margin: 0` és `padding: 0` eltávolítja a böngésző alapértelmezett külső és belső margóit, mert különböző böngészők különböző alapértelmezett értékeket használnak. A `box-sizing: border-box` azt jelenti, hogy az elem szélességébe és magasságába beleszámít a padding és a border is – ez megkönnyíti a méretek kiszámítását.

---

### Body

```css
body {
    font-family: Georgia, serif;
    background-color: #1a1a1a;
    color: #d4d4d4;
    line-height: 1.7;
}
```

Az egész oldal alap stílusa. A `Georgia` egy klasszikus talpas betűtípus, amelyet szinte minden eszközön megtalálható, ezért nem kell külső betűtípust betölteni. A `#1a1a1a` egy sötét szürke háttérszín. A `#d4d4d4` egy világos szürke szövegszín, amely sötét háttéren jól olvasható, de nem olyan éles, mint a tiszta fehér. A `line-height: 1.7` a sorok közötti távolságot állítja be – ez 1,7-szeres sormagasságot jelent, ami kellemes olvasási élményt nyújt.

---

### Header

```css
header {
    background-color: #111;
    border-bottom: 2px solid #444;
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

A fejléc sötétebb, mint az oldal többi része (`#111`), egy vékony vonal választja el az oldal tartalmától (`border-bottom`). A `display: flex` rugalmas elrendezést tesz lehetővé – a `justify-content: space-between` a fejléc elemeit a két végére tolja (bal oldalra a cím, jobb oldalra a navigáció), az `align-items: center` pedig függőlegesen középre igazítja őket.

```css
header h1 {
    font-size: 1.4rem;
    color: #eee;
    letter-spacing: 1px;
}
```

A fejléc címe kissé nagyobb betűméretű és szinte fehér. A `letter-spacing: 1px` egy kicsit széthúzza a betűket, ami elegánsabb megjelenést ad.

---

### Navigáció

```css
nav a {
    color: #aaa;
    text-decoration: none;
    margin-left: 24px;
    font-size: 0.95rem;
    font-family: monospace;
}

nav a:hover {
    color: #fff;
}
```

A navigációs linkek szürke színűek és nincs aláhúzásuk (`text-decoration: none`). A `font-family: monospace` azt jelenti, hogy egyenlő szélességű betűket használ, ami technikai jelleget ad a navigációnak. Hover állapotban (egérrel rámutatáskor) fehérré változnak.

```css
.lang-switch {
    margin-left: 32px;
    padding: 4px 12px;
    border: 1px solid #555;
    border-radius: 3px;
    color: #aaa;
    text-decoration: none;
    font-size: 0.85rem;
    font-family: monospace;
}

.lang-switch:hover {
    background-color: #333;
    color: #fff;
}
```

A nyelvváltó gomb kiemelkedik a többi navigációs linktől: van kerete (`border`) és lekerekített sarka (`border-radius`). Hover állapotban a háttere besötétedik.

---

### Hero szekció

```css
.hero {
    text-align: center;
    padding: 70px 40px 50px;
    border-bottom: 1px solid #333;
}

.hero h2 {
    font-size: 2.4rem;
    color: #fff;
    margin-bottom: 16px;
}

.hero p {
    font-size: 1.05rem;
    color: #999;
    max-width: 620px;
    margin: 0 auto;
}
```

A hero szekció az oldal tetején lévő üdvözlő rész. Középre igazított, nagy páddingal. A cím (`h2`) fehér és nagy. A leíró szöveg szürke és `max-width: 620px`-re korlátozott, hogy ne legyen túl széles sorokba tördelve. A `margin: 0 auto` vízszintesen középre igazítja az elemet.

---

### Tartalom szekciók

```css
.section {
    max-width: 860px;
    margin: 0 auto;
    padding: 50px 24px;
    border-bottom: 1px solid #2a2a2a;
}
```

A fő tartalomszekciók maximális szélessége 860px, hogy ne nyúljanak túl szélesre nagy képernyőn. A `margin: 0 auto` középre igazítja. Az elválasztó vonal (`border-bottom`) alig látható, mert közel van a háttérhez (`#2a2a2a` vs `#1a1a1a`).

```css
.section h3 {
    font-size: 1.4rem;
    color: #ddd;
    margin-bottom: 18px;
    padding-bottom: 8px;
    border-bottom: 1px solid #3a3a3a;
}
```

A szekciókon belüli alcímek (`h3`) alatt is van egy vékony elválasztó vonal, ami vizuálisan elválasztja a címet a tartalomtól.

```css
.section p {
    margin-bottom: 14px;
    color: #bbb;
}
```

A bekezdések között 14px az alsó margó, a szövegszín egy kicsit sötétebb szürke, mint az alap.

```css
.section img {
    width: 100%;
    max-width: 700px;
    display: block;
    margin: 20px auto;
    border: 1px solid #444;
}
```

A képek reszponzívak (`width: 100%`), de legfeljebb 700px szélesek. A `display: block` és `margin: 0 auto` középre igazítja őket. A vékony keret (`border`) elválasztja a képet a háttértől.

---

### Billentyű elemek

```css
.keys {
    display: flex;
    gap: 12px;
    margin: 18px 0;
    flex-wrap: wrap;
}

.key-item {
    background-color: #222;
    border: 1px solid #555;
    border-radius: 4px;
    padding: 10px 16px;
    font-family: monospace;
    font-size: 0.95rem;
    color: #ccc;
}

.key-item span {
    color: #fff;
    font-weight: bold;
}
```

A billentyűk megjelenítésére szolgáló elemek flexboxban jelennek meg egymás mellett, 12px réssel közöttük. A `flex-wrap: wrap` gondoskodik arról, hogy kis képernyőn is szépen törjenek következő sorba. Minden egyes billentyű-elem sötét hátterű, keretelt doboz. A billentyű betűje (`span`) fehér és félkövér, hogy kiemelkedjen.

---

### Karaktertáblázat

```css
.char-table {
    width: 100%;
    border-collapse: collapse;
    margin: 18px 0;
    font-family: monospace;
}

.char-table th {
    background-color: #222;
    color: #ddd;
    padding: 10px 14px;
    text-align: left;
    border: 1px solid #444;
}

.char-table td {
    padding: 9px 14px;
    border: 1px solid #333;
    color: #bbb;
    font-size: 1rem;
}

.char-table tr:nth-child(even) td {
    background-color: #1e1e1e;
}
```

A táblázat `border-collapse: collapse` értékkel rendelkezik, ami azt jelenti, hogy a szomszédos cellák határai egybeolvadnak, nem kettőzik meg a vonalat. A fejlécsorok (`th`) sötétebb háttérrel és világosabb szöveggel emelkednek ki. A `tr:nth-child(even)` szabály a páros sorszámú sorokat kicsit sötétebbre színezi – ez az úgynevezett zebra-csíkozás, ami megkönnyíti a táblázat olvasását.

---

### Tipp és figyelmeztetés dobozok

```css
.tip-box {
    background-color: #1f2a1f;
    border-left: 3px solid #5a8a5a;
    padding: 14px 18px;
    margin: 18px 0;
    color: #aecfae;
    font-size: 0.95rem;
}

.warning-box {
    background-color: #2a1f1f;
    border-left: 3px solid #8a5a5a;
    padding: 14px 18px;
    margin: 18px 0;
    color: #cfaeae;
    font-size: 0.95rem;
}
```

A tipp dobozok zöldes árnyalatúak (háttér, bal keret, szöveg), a figyelmeztetés dobozok pirosak/barnásak. A bal oldali vastag keret (`border-left: 3px solid`) az egyetlen díszes elem – ez egy egyszerű, de hatásos módja annak, hogy egy tartalmat vizuálisan elkülönítsünk.

---

### Placeholder kép

```css
.placeholder-img {
    width: 100%;
    max-width: 700px;
    height: 200px;
    background-color: #222;
    border: 1px dashed #555;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #555;
    font-family: monospace;
    margin: 20px auto;
    font-size: 0.9rem;
}
```

Ez egy szürke, szaggatott keretű doboz, amely azon a helyen jelenik meg, ahova majd a csapattárs képernyőképét be kell illeszteni. A `display: flex` + `align-items: center` + `justify-content: center` kombináció középre igazítja a benne lévő szöveget vízszintesen és függőlegesen is.

---

### Footer

```css
footer {
    text-align: center;
    padding: 30px;
    color: #555;
    font-size: 0.85rem;
    font-family: monospace;
}
```

A lábléc középre igazított, kis méretű és sötétszürke szöveg – szándékosan visszafogott, hogy ne vonja el a figyelmet a tartalomtól.

---

## 3. index.html (magyar oldal)

### Alapstruktúra

```html
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Labirintus Játék - Dokumentáció</title>
    <link rel="stylesheet" href="style.css">
</head>
```

- `<!DOCTYPE html>` – megmondja a böngészőnek, hogy ez egy HTML5 dokumentum.
- `lang="hu"` – jelzi, hogy az oldal magyar nyelvű (segít a képernyőolvasóknak és a keresőknek).
- `charset="UTF-8"` – UTF-8 karakterkódolás, erre szükség van, mert a labirintus karakterek (`╬`, `═` stb.) és az ékezetes betűk csak így jelennek meg helyesen.
- `viewport` meta tag – mobilon is megfelelően jelenik meg az oldal, nem zoomol be alapból.
- `link rel="stylesheet"` – belinkelő a külső CSS fájlt.

---

### Header

```html
<header>
    <h1>⬛ Labirintus Játék</h1>
    <nav>
        <a href="#jatek">Játék</a>
        <a href="#szerkeszto">Szerkesztő</a>
        <a href="#karakterek">Karakterek</a>
        <a href="indexEn.html" class="lang-switch">🌐 English</a>
    </nav>
</header>
```

A fejlécben a cím bal oldalon, a navigáció jobb oldalon van (a CSS flex miatt). A navigációs linkek `#jatek`, `#szerkeszto`, `#karakterek` horgonyokra mutatnak – ezek az oldalon belüli szekciók azonosítói (`id` attribútumok). A `lang-switch` osztályú link az angol oldalra visz.

---

### Hero szekció

```html
<div class="hero">
    <h2>Labirintus Játék</h2>
    <p>Fedezd fel a labirintus rejtett termeinek titkait! ...</p>
</div>
```

Egyszerű bevezető blokk, középre igazítva. Csak egy cím és egy rövid leíró mondat.

---

### Játék szekció

```html
<div class="section" id="jatek">
    <h3>A játékról</h3>
    ...
    <img src="Játékos_a_labirintusban.jpg" alt="Játékos a labirintusban">
    ...
    <div class="keys">
        <div class="key-item"><span>W</span> – Észak (fel)</div>
        ...
    </div>
    ...
    <div class="warning-box">⚠️ Figyelj! ...</div>
    <div class="tip-box">💡 Tipp: ...</div>
</div>
```

Az `id="jatek"` teszi lehetővé, hogy a navigációs link (`href="#jatek"`) ide ugorjon. A szekción belül képek, billentyűk listája, figyelmeztető és tipp dobozok találhatók.

Az `alt` attribútum a képeknél kötelező – ha a kép nem tölt be, ez a szöveg jelenik meg helyette. Képernyőolvasók is ezt olvassák fel.

---

### Karakterek szekció

```html
<div class="section" id="karakterek">
    <h3>Térkép karakterek</h3>
    <table class="char-table">
        <thead>
            <tr>
                <th>Karakter</th>
                <th>Jelentés</th>
                <th>Irányok</th>
            </tr>
        </thead>
        <tbody>
            <tr><td>.</td><td>Kitöltő rész (fal)</td><td>–</td></tr>
            ...
        </tbody>
    </table>
</div>
```

A `thead` tartalmazza a fejlécsort, a `tbody` a tényleges adatokat. Ez szemantikailag helyes felépítés, és a CSS zebra-csíkozás (`nth-child`) is a `tbody`-n belüli sorokra vonatkozik.

---

### Szerkesztő szekció

```html
<div class="section" id="szerkeszto">
    <h3>Térképszerkesztő</h3>
    <p>...</p>
    <div class="placeholder-img">[ Szerkesztő képernyőkép – hamarosan ]</div>
    <p>A szerkesztő részletes leírása hamarosan elérhető lesz.</p>
    <div class="tip-box">...</div>
</div>
```

Ez a szekció egyelőre placeholder tartalommal van feltöltve. A képet és a leírást a csapattárs tölti majd ki, amikor a szerkesztő program elkészül. A placeholder doboz helyére egy `<img>` tag kerül majd.

---

### Footer

```html
<footer>
    <p>Labirintus Játék – Projektfeladat | Mechwart András Gépipari és Informatika Technikum | 2022</p>
</footer>
```

Egyszerű lábléc az iskola nevével és az évszámmal.

---

## 4. indexEn.html (angol oldal)

Az angol oldal szerkezete és felépítése **teljesen megegyezik** a magyar oldallal. Ugyanazok az osztályok, ugyanolyan szekciók, ugyanolyan struktúra. Az egyetlen különbség:

- Minden szöveg angolra van fordítva.
- A `<html lang="hu">` helyett `<html lang="en">` szerepel.
- A `<title>` angolra változott.
- A nyelvváltó link (`index.html`) visszamutat a magyar oldalra.
- A navigációs linkek angolul vannak: `Game`, `Editor`, `Characters`.
- A képek `alt` attribútumai angolul vannak.

A tartalom strukturálisan azonos, így ha valamit módosítani kell (pl. új szekció, kép csere), mindkét fájlban ugyanazon a helyen kell elvégezni a változtatást.
