# Notatki projektu (dla następnego czatu z Claude)

- Repo `iflafyi/otchlan` = kanał aktualizacji gry Otchłań. Launcher (`ua.dima.otchlan.launcher`) czyta
  `https://raw.githubusercontent.com/iflafyi/otchlan/main/version.json` i pobiera APK z `releases/`.
- Gra: pakiet `ua.dima.otchlan`, aktualnie 3.5 (versionCode 12). Każda nowa wersja: versionCode +1
  i podpis tym samym kluczem co wcześniej (klucz trzymany prywatnie w archiwum źródeł gry, NIE w tym repo).
- Wydanie: `python3 tools/publish.py game <apk> <wersja> <versionCode> "zmiany..."`, opcjonalnie
  `tools/publish.py news "Tytuł" "Tekst"`, potem commit + push na `main`.
- Launcher: kod w `launcher-src/` (UI `assets/launcher.html` po polsku + Java: PackageInstaller, most JS `Launcher`).
  Build: `launcher-src/build_apk.sh <wersja> <code>` (SDK build-tools 35, platform 34),
  potem `tools/publish.py launcher build/OtchlanLauncher.apk <wersja> <code>` — launcher sam zaproponuje aktualizację.
- Pierwsza instalacja: Android prosi o „Zezwalaj z tego źródła” dla launchera (jednorazowo).
- Od v2.2 wszystkie modele 3D i tekstury robimy w Blenderze (skrypty: `tools/blender/` w archiwum źródeł gry).
- v3.0 (01.12.2026) „Kroniki Ostoi”: 19 nowych lochów (strefy 15–33, wejścia `side`), większe strefy, poziom 100,
  cechy (3 pkt/poziom), drzewo talentów (3 gałęzie × 5 kręgów), 13 nowych NPC + 50 zadań pobocznych (`src/quests.js`),
  zapis v3 z migracją z v2. Źródła: archiwum `Otchlan-source_v3.0_*.zip`.
- v3.1 (02.12.2026) „Nowi Bohaterowie”: klasy Nekromanta i Czarodziej (`src/classes.js`), wybór postaci, osobne zapisy
  (`otchlan_save_v1` barbarzyńca, `otchlan_save_nekro`, `otchlan_save_czar`), sługi i zwłoki, modele z Blendera
  (`tools/blender/hero_parts.py` → `src/bparts.js`). Źródła: archiwum `Otchlan-source_v3.1_*.zip`.
- v3.2 (04.12.2026): wydajność (grafika „Minimalna” = `quality: -1`: Lambert zamiast PBR, bez pochodni, render 0.8×; limit FPS 30/45/60;
  licznik FPS), ekwipunek 3D (postać + ikony renderowane z modeli 3D przez render target, `itemIcon`/`heroPreview` w `game.js`),
  walka wręcz Nekromanty/Czarodzieja (`s.melee`, `doCasterMelee`, przycisk `#bMode`), mapa zapamiętana na stałe (`s.maps[zone]`,
  bitmapa base64, ważna przy tym samym ziarnie; `setDiff` nie losuje już nowych układów), pełna mapa po dotknięciu minimapy.
  Źródła: archiwum `Otchlan-source_v3.2_*.zip`.
- v3.3 (04.12.2026) „Ruiny i Ossuaria”: naprawione czarne mignięcie (zmiana rozdzielczości odłożona przed `renderer.render`, `pendingRes`),
  wystrój katakumb (`decorCatacomb` w `level.js`: ossuaria, nisze z całunami, świece `L.glows`, pajęczyny, urny, ołtarze), ruiny w strefach 1/6/11
  (`placeRuins`), mini-boss Strażnik Ruin (`RUIN_GUARD`) + Relikwiarz (`type: 'relic'`), modele z Blendera `tools/blender/world_props.py` → `src/bprops.js`.
  Źródła: archiwum `Otchlan-source_v3.3_*.zip`.
- v3.4 „Kamienie i Kości”: gniazda w przedmiotach (Kowal, zakładka Gniazda), 8 kamieni umiejętności (klawisze 6–8) + kamienie wsparcia
  (do poz. 20), boss Ossarion, Król Kości (Tron Ossariona, zadanie u Mnicha), unikat Kościany Pancerz Ossariona, kapliczki (60 s błogosławieństw).
  Nie była wydana w launcherze osobno — weszła razem z 3.5.
- v3.5 (17.12.2026) „Jubiler”: NPC Jubiler Oskar (`gemmer`), sklep z kamieniami (poziom kamieni rośnie co 5 poziomów bohatera).
  Wydana w launcherze 18.12.2026 (versionCode 12). Źródła: archiwum `Otchlan-source_v3.5_*.zip`.
- v3.6 (22.12.2026) „Nowy silnik”: gra przepisana z JS/WebView na natywny Rust (glow/GLES3 + egui, workspace `crates/`), versionCode 13,
  minSdk 26 (Android 8+). Autor sprawdził grę: silnik bardzo mu się podoba, wszystko działa — dalej rozwijamy tę wersję, nie JS.
  Zapisy z 3.5 przenosi `SaveMigration.java` + `storage.rs`. **Jeszcze nie wydana w launcherze** (`version.json` nadal 3.5).
  Najpierw przeczytaj `STATUS.md` (stan, budowanie, co niesprawdzone) i `CONTRACT.md` w archiwum `Otchlan-source_v3.6-Rust_*.zip`;
  kodu Rust nie ma w tym repo. Klucz podpisu: w archiwum źródeł v3.3, NIE w archiwum 3.6 — do nowego czatu wgraj oba.
  Następny krok: wydanie (`tools/publish.py game <apk> 3.6 13 "zmiany..."` + news, push na `main` po zgodzie autora).
