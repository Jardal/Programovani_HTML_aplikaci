# Jednoduché programování HTML aplikací pro každého

- Klikněte sem: https://gemini.google.com/customize/skills/d/1aMbiE1qwyNw3xfAgsGEhz1Th8BJc1Wjl
- Vpravo nahoře: Přidat dovednost
- Nový chat, napište @html a vyberte html-js-programátor
- Napište co potřebujete, ono se vás to zeptá. Nepište jak to má udělat.

# Příklad

https://share.gemini.google/OuHyDJtsObsg

## Zadání

@html-js-programátor potřebuji JSON prohlížeč

## Odpověď

Zadání „potřebuji JSON prohlížeč“ je příliš obecné. Aby vznikl přesný a úsporný jeden offline HTML soubor bez balastu, upřesni následující křižovatky:

1. **Standard JavaScriptu:**
   * **ES2024** (moderní, kratší zápis, vyžaduje aktuální prohlížeč)
   * **ES5** (maximální kompatibilita i se starými prohlížeči/embedded systémy)

2. **Způsob načítání a perzistence dat:**
   * Pouze vložení textu (copy-paste) / přetažení souboru (drag & drop / `<input type="file">`)
   * Ukládat poslední stav/soubor do **localStorage** (pro malá data) nebo **IndexedDB** (pro velké JSONy) s možností exportu?
   * Přímé čtení/zápis na lokální disk přes File System Access API?

3. **Úroveň interakce a funkcí:**
   * **Minimální prohlížeč:** pouze formátování (pretty-print / minifikace), sbalování/rozbalování uzlů (stromové zobrazení) a zvýraznění syntaxe.
   * **Pokročilý nástroj:** přidat vyhledávání v klíčích/hodnotách, filtrování (např. JSONPath-like), kopírování cesty k uzlu (např. `data.items[0].id`), validaci s označením řádku chyby nebo přímou editaci hodnot.

4. **Očekávaná velikost JSON souborů:**
   * Malé/střední (do pár MB) – stačí přímé vykreslení do DOM.
   * Velké (desítky MB+) – nutná virtualizace stromu / stránkování uzlů, aby nezamrzl prohlížeč.

5. **Nápověda `[?]` a rozhraní:**
   * Chceš rovnou přidat tlačítko `[?]` s modálním oknem (nápověda, nastavení, správa dat) a předepsaným licenčním ujednáním?

Jakmile mi dáš konkrétní parametry (stačí např. *„ES2024, drag&drop + localStorage, strom + vyhledávání + kopírování cest, do 5 MB, s [?]“*), vygeneruji rovnou kompletní, úsporný kód.

## Upřesnění

1. ES2024
2. pouze vložení/přetažení, nic neukládat
3. pokročilý nástroj bez editace
4. malé a střední
5. ano

## Odpověď - kód

Tady už udělá přímo kód funkční HTML stránky ke stažení. Uložíte (šipka dolů v kolečku v tom černém poli s kódem), Ctrl-J a přímo z toho výpisu ho spustíte. 

Pokud při upřesnění něčemu nerozumíte, zepejte se ho. 5 jsem odpověděl že ano, protože "podle čuchu" by tohle měl zvládnout bez chyby. Jinak je lepší přidat Nápovědu až po odladění.
