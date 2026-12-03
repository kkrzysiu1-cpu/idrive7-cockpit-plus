<img src="apps/id7_cockpit_plus/icon.png" width="76" align="right" alt="Cockpit+">

# Cockpit+ dla BMW iDrive 7 (`id7_cockpit_plus`)

**Pakiet nawigacji pełnoekranowej i cyfrowego kokpitu dla BMW iDrive 7 (MGU / KOMBI4 + HUD)**<br>
[Polski](#polski)

---

<a id="polski"></a>

## Polski

> [!NOTE]
> **Weryfikacja w rzeczywistym pojeździe**: Podstawowe funkcje — pełnoekranowe wyświetlanie mapy FullView przez CarPlay (AMAP i Apple Maps z trasą na całej długości oraz poprawką wyświetlania samej mapy), karta manewru, kapsuła ETA, prawy widżet multimediów i interfejs `zh-CN` — zostały sprawdzone w **BMW G20 (iDrive 7 `MGU P18_23w44.2-1-3`, zestaw wskaźników KOMBI4, CarPlay)**. Wersja `v0.9.14` (`cluster-render 2.9.5`) dodaje trzy tryby mapy (**FullView**, wyśrodkowaną małą mapę `0x203` oraz tryb fabryczny `0x100` + `0x200`), symetryczne położenie małej mapy (`y=120..600`), symetryczną półprzezroczystą poświatę nad `340` i `7` w trybie FullView, regulowaną szerokość wygaszania obramowania `28..160 px`, płynne przełączanie widżetu przyciskiem BC oraz czytelniejsze nazwy w menu `zh-CN`. Przed instalacją lub konfiguracją w samochodzie wykonaj kopię ustawień. Nie odinstalowuj podstawowych komponentów, takich jak `mgu-store` i `mgu-deploy`.

![Schemat kokpitu Cockpit+](docs/cockpit-overview.png)

**Cockpit+** to otwarty pakiet rozszerzeń kokpitu BMW iDrive 7, wykorzystujący wyłącznie odczyt przez UDS. Po dodaniu źródła **Releases** `Hyperionism/idrive7-cockpit-plus` w sklepie **MGU Store** można zainstalować komponenty do projekcji CarPlay / Android Auto w rozdzielczości `1632px` oraz widżety danych pojazdu na zestawie wskaźników i HUD.

### Najważniejsze funkcje

- **Trzy tryby mapy na zestawie wskaźników KOMBI4** (ustawienia `68 / 96 / 130 px` lub własna szerokość wygaszania `28..160 px`):
  1. **`Mapa FullView (fullview_dials)`, domyślna**: Rozciąga mapę na obszar `y=0..668`. `cluster-render 2.9.5` wyznacza ciągły profil SDF na podstawie obrysu pierścienia KOMBI4 i dodaje symetryczną, półprzezroczystą poświatę nad oznaczeniami `340` i `7`. Zachowuje dane na obwodzie zestawu wskaźników, kartę manewru 5AU, kapsułę ETA, prędkość bez obramowania i prawy widżet BC. Wskazanie temperatury kabiny omija elementy skali: `x=1712` w samochodach spalinowych i `x=1170` w hybrydach plug-in.
  2. **`Wyśrodkowana mała mapa (center_panel)`**: Mapa pozostaje na panelu `0x203` zarówno podczas jazdy (`mask_mode=2`, z wycięciem obszaru `0 km/h`), jak i przy wyłączonym silniku (`mask_mode=3`). Jej położenie jest symetryczne (`y=120..600`), a dane obwodowe, karty nawigacyjne i widżet BC pozostają aktywne.
  3. **`Tryb fabryczny (native)`**: Panel `0x203` zostaje zwolniony, a mapa wraca do fabrycznego slotu `0x100`. Fabryczna mapa BMW `0x100` i karta BC `0x200` działają bez zmian, a HUD (`0x323`) nadal wyświetla rozszerzone dane.
- **Zachowanie wskazań na obwodzie**: Tryb `Outer Vitals Only (map_only)` pozostawia na oryginalnych pozycjach temperaturę płynu chłodzącego i oleju, stan akumulatorów 12 V i HV, wskaźnik hamowania, bieg `D1–D8`, temperaturę kabiny i dane pod prędkościomierzem. Ukrywa prawy widżet i pełnoekranową mapę.
- **Poprawka trasy Apple Maps w trybie samej mapy**: Ustawienia `--safe 840x570+396+40` (`280×190 pt @3x`) i `maps:/car/instrumentcluster/map` (`itemType 1`) pozwalają wyświetlać aktywną trasę bez powielonej szarej karty manewru Apple.
- **Widżety panelu KOMBI4 (`0x203`) i HUD (`0x323`)**:
  - **Nawigacja**: Karta manewru iOS pośrodku u góry w obszarze 5AU (`760, 18, 400x96`), z nazwą drogi i oznaczeniem zjazdu z autostrady; próg wyświetlania można ustawić na `200m–800m` lub tryb stały. Kapsuła ETA u dołu (`760, 628, 400x46`) nie zasłania wskazania `Total km`.
  - **Napęd, multimedia i alerty**: Prędkość bez ramki oraz osobno konfigurowane wskazania zużycia energii, obrotów i doładowania. Prawy widżet przełączany przyciskiem BC pokazuje okładkę albumu, dane podróży i napędu, ciśnienie i temperaturę czterech opon z alertami oraz szacowany czas zakończenia ładowania hybrydy plug-in. Biegi `D1–D8` omijają strefę `GEAR_WIN (1380..1460)`. Dostępne są też temperatura kabiny zmieniająca kolor zależnie od klimatyzacji, wskaźnik siły hamowania DSC oraz stan akumulatorów 12 V i HV.
  - **HUD i edytor położenia**: Nazwa ulicy w znakach CJK, zielone oznaczenie zjazdu z autostrady, odległość i prędkość względna poprzedzającego pojazdu, trzy wiersze danych oraz wektorowe wskazówki nawigacyjne. Widżety ustępują miejsca fabrycznemu powiększeniu skrzyżowania. Wbudowany edytor pozwala zmieniać współrzędne X/Y z krokiem `2 / 10 / 30 px`.
- **Apple Maps**: Karta ETA pokazuje przewidywaną godzinę przyjazdu, pozostały czas i dystans, a poza nawigacją jest ukrywana.

![Tryby mapy Cockpit+ i układ HUD](docs/map-modes-hud.png)

### Komponenty pakietu

| Komponent | Typ | Wersja | Opis |
| :--- | :--- | :--- | :--- |
| **`cluster-render`** | Narzędzie | `2.9.5` | Kompozytor zestawu wskaźników i HUD dla RAMSES 19 + Dcsm2; obsługuje `1632x720`, `host_layers`, skalibrowany obrys KOMBI4, poświatę `340/7` oraz symetryczne maski `mask_mode=1/2/3` |
| **`waze-on-cluster`** | Narzędzie | `2.9.2` | Dekoder map FullView CarPlay / AA (`1632x720`, `--safe 840x570+396+40`, podtrzymanie po wyłączeniu silnika `idle_ms=600000`) oraz projekcja HUD |
| **`robertn_waze_cluster`** | Aplikacja | `0.6.17` | Interfejs iDrive *Maps on Cluster*, rozpoznający poprawkę FullView `1632x720` |
| **`mgu-render`** | Narzędzie *(opcjonalne)* | `0.6.26` | Usługa renderowania GPU OpenGL ES 2 (projekt `robertnisipeanu/mgu-store`) |
| **`cockpit-fullview`** | Narzędzie | `1.0.0` | Odwracalnie naprawia konfliktujące ustawienia `cluster-render.local.conf` i wyłącza nakładające się natywne okna C++ |
| **`id7_cockpit_plus`** | Aplikacja | `0.9.14` | **Główna aplikacja Cockpit+**: trzy tryby mapy, regulowana poświata `28..160px`, płynne przełączanie BC, karta manewru 5AU, ETA, widżety HUD i edytor położenia |

### Instalacja przez MGU Store (źródło Releases)

1. Połącz system samochodu z hotspotem telefonu lub siecią Wi-Fi i otwórz **MGU Store → Sources (Źródła)**.
2. Dodaj źródło typu **Releases**:
   ```text
   Hyperionism/idrive7-cockpit-plus
   ```
3. Zainstaluj **`Cockpit+` (`id7_cockpit_plus`)**. Sklep automatycznie dobierze zależności `cluster-render`, `waze-on-cluster` i `cockpit-fullview`.
4. Zainstaluj także **`Maps on cluster` (`robertn_waze_cluster`)**, aby zarządzać poprawką projekcji CarPlay / Android Auto.
5. Przytrzymaj pokrętło głośności przez około 30 sekund, aby ponownie uruchomić iDrive.

> [!IMPORTANT]
> - Nie odinstalowuj **`mgu-store`** ani **`mgu-deploy`**.
> - Jeśli `cluster-render` był wcześniej instalowany z innego źródła, przed aktualizacją pozostaw tymczasowo w **Sources** tylko źródło `Hyperionism/idrive7-cockpit-plus` zawierające ten komponent. Następnie zainstaluj lub zaktualizuj pakiet do wersji `2.9.5`.

### Budowanie, testy i symulator lokalny

```sh
# 1. Zbuduj pakiet instalacyjny zh-CN przy użyciu stub-SDK
python3 vendor/cauliflowermossgrape-idrive7-apps/kit/tools/build.py --app-root . --language zh-CN --stub-sdk id7_cockpit_plus

# 2. Uruchom testy jednostkowe
REQUIRE_DIST=1 node test/run_tests.js
node test/fullview_companion_test.js

# 3. Uruchom lokalny symulator podglądu
npm run bench
```

---

## Podziękowania i licencje

- Projekt bazuje na [`chyiz/idrive7-cluster-plus`](https://github.com/chyiz/idrive7-cluster-plus), [`cauliflowermossgrape/idrive7-apps`](https://github.com/cauliflowermossgrape/idrive7-apps), [`robertnisipeanu/idrive-apps`](https://github.com/robertnisipeanu/idrive-apps) oraz [`robertnisipeanu/mgu-store`](https://github.com/robertnisipeanu/mgu-store).
- `id7_cockpit_plus`, `waze-on-cluster`, `robertn_waze_cluster`: **GPL-3.0-only / GPL-3.0-or-later**
- Klient/protokół/zestaw `cluster-render`: **MPL-2.0**; usługa: **GPL-3.0-or-later**
- `mgu-render`: **GPL-3.0 / MIT**
