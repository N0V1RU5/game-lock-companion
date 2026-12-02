# Herní zámek (Game Lock Companion)

**Nejdřív učení, pak hry.** Malá appka pro Windows, macOS a Linux, která tě nepustí hrát, dokud se neučíš.
Každá minuta učení ti vydělá čas na hraní. Maskot (Miku, nebo kočka sphynx Plešoun) ti dělá společnost, fandí ti a zavře hru,
když čas dojde.

> **[English](README.md)** · Nápad a návrh: **[N0V1RU5](https://github.com/N0V1RU5)** · Open source (MIT)

<p>
  <img src="docs/screenshots/main_cs_dark.png" width="300" alt="Hlavní okno, tmavý vzhled">
  <img src="docs/screenshots/main_cs_light.png" width="300" alt="Hlavní okno, světlý vzhled">
</p>

Udělal jsem ji, protože hraju víc, než chci. Je to **brzda, ne vězení**: přes Správce úloh ji
vypneš vždycky. Ale přidá přesně tolik tření, abys šel nejdřív dělat to důležité.

## Co umí

- **Čas na hraní za učení.** Výchozí: prvních 30 min učení za den 1:1, potom 2 min učení = 1 min hraní.
- **Projekty** (vlastní programování, kreslení, hudba…) jsou mezi učením a hraním: taky vydělávají čas, ale méně (3 min = 1 min hraní), aby nenahradily učení.
- **Zavře hru**, když ti došel čas, a ve **večerku** (23:00–6:00). Když při učení spustíš hru, appka tě jen přepne na Hraní (pokud máš vydělaný čas), hru nezavře.
- **„Jsi tu?“** každých 20 min při učení, aby časovač neběžel, když jsi pryč.
- **Neruší tě ve hře.** Když běží hra, upozornění je jen malá lišta v rohu, sama zmizí a nikdy hře nevezme myš ani klávesnici (na Windows ji ani kliknutí neaktivuje).
- **Dohrání zápasu.** Když čas dojde uprostřed hry, máš 90 s: ve hře zmáčkni **Ctrl+Shift+D** (Windows) nebo klikni *Dohrát* v liště v rohu. Max 20 min, 1× denně, minuty navíc se odečtou zítra.
- **„Nový zápas už nezačínej“** 30 min před večerkou, potom varování 15 min před večerkou.
- **Výjimka** s napsaným důvodem a 10min čekáním (1× denně).
- **Hry ze Steamu a známé hry najde sama** (League of Legends, Valorant, Fortnite, Roblox, Minecraft, osu!,
  Hearthstone, Genshin a další). Jakoukoliv jinou hru přidáš výběrem `.exe` nebo složky.
- **Čeština / angličtina**, **tmavý / světlý** vzhled (nebo podle systému).
- Ikona u hodin se zbývajícími minutami, varování 10 a 2 min před koncem, statistiky po dnech v Excelu (`stats.xlsx`).
- **Aktualizace jedním kliknutím.** Appka se 1× denně podívá na GitHub a umí se sama aktualizovat; nastavení, data, statistiky i obrázky zůstanou.
- **Nenáročná:** ~22 MB RAM, 9 MB ke stažení na Windows (12 MB macOS, 29 MB Linux), hry kontroluje každé 2 s skoro bez zátěže procesoru. Na disk zapisuje, jen když se něco změní.

<p>
  <img src="docs/screenshots/finish_en_dark.png" width="380" alt="Okno Dohrát zápas">
  <img src="docs/screenshots/settings_en_light.png" width="300" alt="Nastavení">
</p>

## Instalace

### Windows 10/11

1. Stáhni **`GameLockCompanion-windows.zip`** z [Releases](https://github.com/N0V1RU5/game-lock-companion/releases/latest).
2. Rozbal celou složku někam natrvalo, třeba do `Dokumenty\GameLockCompanion` (ne do Stažených). Složka `_internal` musí zůstat vedle exe.
3. Spusť **`GameLockCompanion.exe`**. Windows SmartScreen může varovat, protože appka není podepsaná: *Další informace → Přesto spustit*. Některé antiviry nemají rády appky, co zavírají jiné procesy; je to falešný poplach.
4. Vyber jazyk. Appka se sama přidá do spouštění s Windows (vypneš v menu ikony u hodin).
5. Známé hry se hlídají samy. V **Nastavení** přidej jakoukoliv další hru (**+ Hra (.exe)** nebo **+ Složka s hrami**).

### Aktualizace

Od verze 1.2.0 ti appka sama řekne, že je venku nová verze (1× denně, jde vypnout v Nastavení), a tlačítko
**Aktualizovat** udělá zbytek: stáhne novou verzi, na chvilku se zavře a znovu spustí. `config.json`,
`data.json` i statistiky zůstanou. Nic se neodinstalovává.

Z verze 1.0 nebo 1.1: zavři appku (Správce úloh), rozbal novou verzi **přes starou složku** a spusť ji.
Nastavení i data zůstanou, protože v zipu nejsou.

### macOS a Linux

Stáhni `GameLockCompanion-macos.zip` nebo `GameLockCompanion-linux.zip` z
[Releases](https://github.com/N0V1RU5/game-lock-companion/releases/latest), rozbal a spusť `GameLockCompanion`,
nebo appku spusť ze zdrojáků (níž). V **Nastavení** zapni **Spouštět po přihlášení do systému**.

- **macOS:** ikona v horní liště není, appka je v Docku a zavřením okna se minimalizuje.
  Napoprvé ji může zablokovat Gatekeeper: pravý klik na appku → *Otevřít*.
- **Linux:** ikona u hodin potřebuje systémovou lištu (KDE, Xfce, Cinnamon; v GNOME rozšíření *AppIndicator*).
  Bez ní se appka minimalizuje na hlavní panel.

### Spuštění ze zdrojáků (všechny systémy)

Python 3.10+ s Tk.

```bash
python -m pip install psutil            # Windows a macOS
python -m pip install psutil pystray pillow   # Linux (ikona u hodin)
python herni_zamek.pyw
```

Na Linuxu může být potřeba doinstalovat Tk: `sudo apt install python3-tk`. Na Windows spouštěj přes `pythonw`
(bez okna konzole) a pro spouštění s Windows dej zástupce na `herni_zamek.pyw` do `shell:startup`.

## Jak to funguje

| Režim | Co se děje |
|---|---|
| Učit se | Běží časovač učení. Každých 20 min „Jsi tu?“ Spuštění hry přepne na Hraní (učení se přestane počítat). |
| Hrát | Hry můžou běžet, dokud máš čas. Odečítá se jen, když hra opravdu běží. |
| Projekty | Jako Učit se, ale 3 min projektu = 1 min hraní. Tvoje vlastní buildy (třeba hra, kterou děláš) se za hru nepočítají, pokud neleží v hlídané složce. |
| Něco jiného | Nic se nepočítá. |

- Čas na hraní platí jen ten den, o půlnoci se vynuluje (žádné šetření na víkend).
- Appka kontroluje hry každé 2 s. Po vypnutí hry se sama přepne z *Hraju* na *Něco jiného*.
- Hry s anti-cheatem (Rainbow Six / BattlEye, EAC) na Windows nejdou zabít natvrdo, appka je zavře jako Alt+F4.

### Co se bere jako hra

- Všechno ve Steam knihovnách (`steamapps/common`), když je zapnuté *Automaticky hlídat všechny hry ze Steamu*.
  Steam se najde sám na Windows, macOS i Linuxu (i Flatpak a Snap), na Linuxu i Windows hry přes Proton.
- Známé hry, i mimo Steam (vlastní launchery, Epic, Battle.net, EA app…): League of Legends, Valorant,
  Legends of Runeterra, Fortnite, Rocket League, Fall Guys, Roblox, Minecraft (Bedrock i Java, i Prism, TLauncher
  a Lunar), osu!, Overwatch, WoW, Hearthstone, Diablo IV, StarCraft II, Call of Duty, Apex, EA FC, The Sims 4,
  Rainbow Six, GTA V, RDR2, Genshin, Honkai: Star Rail, Zenless Zone Zero, Warframe, Path of Exile, Tarkov,
  World of Tanks, Marvel Rivals, Geometry Dash a další. Celý seznam: [`assets/known_games.json`](assets/known_games.json).
  Launchery a lobby klienti (Riot Client, klient LoL, Epic, Battle.net) se nepočítají: čekání v lobby
  nebo stahování aktualizace není hraní.
- Každá hra a složka, které přidáš v **Nastavení** (`.exe` na Windows, aplikace nebo program na macOS a Linuxu).
- **Nikdy se nezavře:** programy v *Není hra*, cokoliv se slovem `server` v názvu, nástroje ze Steamu jako Wallpaper Engine.

## Nastavení

Jazyk, vzhled a hry jsou v **Nastavení**. Pravidla jsou v `config.json`
(vytvoří se vedle appky při prvním spuštění, výchozí hodnoty jsou v `assets/config.default.json`):

| Klíč | Výchozí | Význam |
|---|---|---|
| `play_per_study` | `0.5` | min hraní za 1 min učení (po rozjezdu) |
| `play_per_project` | `0.333` | min hraní za 1 min projektu (3:1) |
| `kickstart_min` / `kickstart_multiplier` | `30` / `1.0` | prvních N min učení za den má tenhle poměr |
| `curfew_start` / `curfew_end` | `"23:00"` / `"06:00"` | večerka, hry se zavřou vždycky |
| `curfew_warning_min` | `15` | varování před večerkou |
| `match_warning_min` | `30` | „nový zápas už nezačínej“ (0 = vypnuto) |
| `toast_corner` | `"top-right"` | kde se ukazují upozornění během hry (`top-left`, `bottom-right`), i v Nastavení |
| `check_updates` | `true` | 1× denně hledat novou verzi na GitHubu |
| `presence_check_every_min` / `presence_answer_within_min` | `20` / `2` | „Jsi tu?“ |
| `override_wait_min` / `override_bonus_min` / `override_max_per_day` | `10` / `30` / `1` | výjimka |
| `finish_match_min` / `finish_match_per_day` / `finish_prompt_sec` | `20` / `1` / `90` | dohrání zápasu |
| `warn_before_end_min` | `[10, 2]` | varování před koncem hraní |
| `game_exe`, `game_roots`, `java_keywords`, `steam_auto` | | co je hra (navíc k vestavěnému seznamu) |
| `whitelist_exe`, `whitelist_name_contains`, `whitelist_dirs` | | co se nikdy nezavře |

Po úpravě `config.json` appku restartuj (Správce úloh → ukončit → spustit znovu).

## Maskoti

Jsou dva maskoti: Miku a kočka sphynx Plešoun (anglicky Baldie). V **Nastavení** si vybereš oblíbené;
když jich zapneš víc, střídají se náhodně a každý mluví svými hláškami a má své obrázky. Barvu appky volíš
zvlášť: tyrkysová (Miku) nebo růžová (Plešoun). Při každém otevření okna tě maskot přivítá novou hláškou podle
toho, co zrovna děláš.

<p>
  <img src="docs/screenshots/main_plesoun_cs_dark.png" width="300" alt="Plešoun, tmavý vzhled">
  <img src="docs/screenshots/main_plesoun_en_light.png" width="300" alt="Baldie, světlý vzhled, anglicky">
</p>

### Vlastní postava

Každý maskot v `assets/personas.json` má jméno, barvu (`accent`: `teal` nebo `pink`), složku s obrázky a
hlášky (`cs` a `en`, `{min}` = počet minut). Obrázky jsou v `assets/mascots/<jméno>/`:
`happy`, `study`, `angry`, `sleepy`, `alert` jako `.gif` (může být animovaný) nebo `.png`, kolem 100×100 px.
`tools/import_obrazky.py` převede soubor z Aseprite, sprite sheet nebo složku obrázků do tohohle formátu.

## Vývoj

```bash
python tests/test_rules.py          # testy pravidel
python herni_zamek.pyw --selftest   # jednou otevře okna a skončí (0 = v pořádku)
python tools/screenshots.py         # screenshoty do README (Windows)
python tools/build_exe.py           # appka + zip do dist/ pro aktuální systém (potřebuje pyinstaller)
```

```text
herni_zamek.pyw      spouštěcí soubor
gamelock/
  core.py            pravidla: čas, zůstatek, večerka, výjimky, hledání her (bez GUI)
  app.py             okno, nastavení, upozornění, ikona u hodin
  i18n.py            české a anglické texty
  updater.py         aktualizace jedním kliknutím z GitHub Releases
  win_tray.py        ikona u hodin na Windows (čisté Win32 API, bez dalších knihoven)
assets/              výchozí nastavení, hlášky maskotů (personas.json), obrázky maskotů, ikona
tests/               testy pravidel
tools/               build, screenshoty, import obrázků
docs/screenshots/    obrázky do README
```

GitHub Actions spouští testy na Windows, macOS i Linuxu a tag `v*` sestaví do releasu všechny tři zipy.

## Licence

Kód a kočka Plešoun: [MIT](LICENSE) © N0V1RU5. Obrázky Miku: nekomerční fan art, viz [NOTICE](NOTICE.md).

Když máš pocit, že ti hraní přerůstá přes hlavu, řekni to někomu, komu věříš, nebo zavolej
na Linku první psychické pomoci **116 123** (zdarma, nonstop). Appka je pomocník, ne léčba.

---

<sub>Při programování pomáhal Claude (Anthropic) jako asistent.</sub>
