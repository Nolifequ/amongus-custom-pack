# Among Us Custom Pack

Zdalna paczka własnych skinów i zwierzaków (petów) dla wtyczki **CustomPackSync.dll** (BepInEx + CorsacCosmetics).

## Zawartość paczki

- **Miś Świąteczny** (`bundles/Custom.Nolifequ.ccb`, zakładka `Custom skins`): pełny strój misia (czapka z pełnym przebraniem, osobna czapeczka ze śmigiełkiem i pyszczek jako wizjer).
- **Mini oskar** (`pets/mini_oskar/sheet.png`): animowany zwierzak podążający za Crewmate'em (postój, chodzenie, głaskanie, żałoba po śmierci Crewmate'a oraz strach).

## Jak działa automatyczna synchronizacja

1. Każdy gracz instaluje raz wtyczkę `CustomPackSync.dll` do folderu `Among Us\BepInEx\plugins\` (obok `CorsacCosmetics.dll`).
2. Przy każdym uruchomieniu gry wtyczka pobiera plik `manifest.json` z tego repozytorium i ściąga wyłącznie nowe albo zmienione paczki do lokalnego katalogu `Among Us\CustomPackCache\`.
3. Wszystkie przedmioty rejestrują się automatycznie w Laptopie w lobby z identycznymi identyfikatorami u wszystkich graczy z paczką.
