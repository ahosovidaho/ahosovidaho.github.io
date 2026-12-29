# Gran Turismo 7 Championship

Web pro soukromý šampionát GT7. Stránky jsou statické a jsou publikované z repozitáře GitHub Pages. Výsledky a plán závodů jsou uloženy ve Firebase Firestore.

## Důležité soubory

| Soubor / složka | Účel |
| --- | --- |
| `sezona2026.html` | Archiv sezóny 2026 (`FORCE_SEASON = 2026`, odkaz na 2027). |
| `sezona2026_admin_test.html` | Testovací kopie pro ověření změn administrace a auditu. |
| `sezona2025.html` | Archiv sezóny 2025. |
| `archive/` | Starší kopie stránek sezóny 2026. Původní adresy se do archivu přesměrují. |
| `cars.json` | Seznam vozů pro našeptávač v administraci. |
| `tracks.json` | Seznam tratí pro našeptávač v administraci. |
| `layouts.json` | Varianty tratí GT7 ke každé trati z `tracks.json` (výběr „Varianta trati“, pole `varianta` u závodu). Zdroj: databáze gt7info. |
| `sezona2027.html` | **Aktuální sezóna 2027** (kopie stránky 2026): série Gr.4 / Formule SF23 / IMSA / Bazarovky / Shuffle, kalendář v `CALENDAR_2027`, záložka Termíny. Bodování podle roku závodu (`POINTS_BY_SEASON`: do 2026 10-8-6-4-2, od 2027 25-18-15-12-10). |
| `sezona2027-predstaveni.html` | Článek o sezóně 2027 (novinky, výzvy, na co se zaměřit) – odkaz z Novinek. |
| `novinky.html` | Stránka Novinky (i jako záložka v `sezona2027.html`). Vypisuje položky z `novinky.json`, nejnovější nahoře. |
| `novinky.json` | Seznam novinek. |
| `hlasovani-sezona3.html` | Hlasování o podobě 3. ročníku (série, formát, limit PP, tratě). Hlasy ve Firestore v kolekci `hlasovani_sezona3` (dokument = jezdec), bez přihlášení – hlasující si vybere své jméno. Ukázka bez databáze: `?demo=1`. |
| `hlasovani-sezona3-kolo2.html` | 2. kolo hlasování (rozstřel Gr.4 / Shuffle / Supersporty seřazením, body 2-1-0). Kolekce `hlasovani_sezona3_kolo2`. Ukázka: `?demo=1`. |
| `terminy.html` | Termíny závodů 2027: kdokoli z 5 jezdců navrhne termín, ostatní ✅/🤔/❌, při 5× ✅ „domluveno“. Přihlášení jménem + heslem (Firebase účty `jmeno@gt7.tamayo.cz`, zakládá Viki). Kolekce `terminy_2027`. Kalendář závodů je v konstantě `TRACKS`. Ukázka: `?demo=1`. |
| `zmeny171.html` | Poznámky k aktualizaci GT7 1.71. |
| `zmeny173.html` | Shrnutí aktualizace GT7 1.73. |
| `darky-svatky-2026.html` | Dárky za přihlášení přes svátky 2026/27. |

## Jak přidat novinku

1. Ulož článek jako samostatnou stránku do `GranTurismo/` (např. `zmeny174.html`).
2. Přidej do `novinky.json` položku:

   ```json
   {
     "datum": "2026-12-20",
     "titulek": "Krátký titulek",
     "perex": "Jedna až dvě věty, o co jde.",
     "stitek": "Update",
     "odkaz": "zmeny174.html",
     "zdroj": "https://www.gran-turismo.com/..."
   }
   ```

   Pořadí v souboru nevadí, stránka řadí podle `datum` (nejnovější nahoře). Štítky s vlastní barvou: `Update`, `Kampaň`, ostatní jsou modré. Položky mladší 7 dní dostanou značku „Nové“. Bez `odkaz` vede karta rovnou na `zdroj`.
3. Ověř JSON: `jq . GranTurismo/novinky.json`

## Adresy

- Produkce: `https://www.tamayo.cz/GranTurismo/sezona2027.html` (archiv 2026: `sezona2026.html`)
- Test: `https://www.tamayo.cz/GranTurismo/sezona2026_admin_test.html`

## Data a zabezpečení

- Firebase projekt používaný stránkou: `test-gt7`.
- Kolekce `zavody` je veřejně čitelná; zápis smí provádět jen účet správce definovaný ve Firestore Rules.
- Kolekce `audit_logs` je soukromý neměnný audit pro správce. Nové záznamy se sem ukládají i při smazání závodu.
- Konfigurace Firebase ve stránce je veřejná konfigurace klienta. Do repozitáře nikdy neukládej osobní přístupové tokeny GitHubu, privátní klíče ani hesla.

## Bezpečný postup úpravy

1. Běžné změny nejprve proveď v `sezona2026_admin_test.html`.
2. Otevři testovací adresu, přihlas se jako správce a ověř funkci na testovacím závodu.
3. Pokud je změna v pořádku, stejnou úpravu přenes do `sezona2026.html`.
4. Zkontroluj změny a nahraj je na GitHub:

   ```bash
   git status
   git add GranTurismo/
   git commit -m "Popis změny"
   git push origin main
   ```

5. Po nahrání počkej krátce na GitHub Pages a ověř produkční adresu v anonymním okně prohlížeče.

## Správa Firestore

- Pravidla měň ve Firebase Console → **Firestore Database** → **Rules**.
- Před zásahem do skutečných výsledků si vytvoř nebo exportuj zálohu dat.
- Při testování mazání vždy používej závod pojmenovaný například `TEST – smazat`, nikdy reálný závod.

## Administrace

Pouze účet správce může data upravovat. Zabezpečení vynucují Firestore Rules; skrytí formulářů v prohlížeči je jen doplněk uživatelského rozhraní.
