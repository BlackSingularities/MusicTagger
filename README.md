<!-- header:start -->
<h1 align="center">OpenMusicTagger</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/musictagger"><img src="docs/readme/icon.png" alt="OpenMusicTagger" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Wskazujesz folder z muzyką, a aplikacja uzupełnia tagi, okładki i teksty z czasami. Ty tylko akceptujesz zmiany.</strong><br>
  <em>Point it at a music folder and it fills in tags, artwork and timed lyrics. You just approve the changes.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/musictagger"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/MusicTagger?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Biblioteka z oceną kompletności tagów" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="Edycja tagów utworu" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenMusicTagger – Biblioteka (Android)" width="260">
</p>
<!-- header:end -->

Aplikacja na **Windows** i **Androida** (Rust + Tauri 2), która skanuje folder z muzyką i automatycznie uzupełnia:

- **brakujące tagi**: tytuł, wykonawca, album, wykonawca albumu, rok, numer utworu i płyty, gatunek, wytwórnia, ISRC, BPM, identyfikatory MusicBrainz,
- **okładki w wysokiej rozdzielczości** (do 1400 px; podgląd, wybór spośród kilku źródeł, zamiana zbyt małych),
- **teksty utworów z czasami** (LRC, karaoke): zapisywane w tagu i/lub w pliku `.lrc` obok utworu.

## Jak działa rozpoznawanie

1. **Istniejące tagi**: jeśli są sensowne, służą do wyszukiwania. Tytuły w stylu „Track 07” czy wykonawca „Unknown Artist” są pomijane.
2. **Nazwa pliku i folderów**: rozpoznaje m.in. `01 - Tytuł`, `Wykonawca - Tytuł`, `Wykonawca/Album (1999)/CD2/03. Tytuł` i pliki z YouTube (`(Official Video) [4K]`, identyfikatory filmów, `feat.`).
3. **Odcisk dźwięku (AcoustID / Chromaprint)**: rozpoznaje utwór po samym dźwięku, gdy nie ma ani tagów, ani sensownej nazwy. Wymaga darmowego klucza z <https://acoustid.org/new-application>, który wpisuje się w Ustawieniach.
4. **Kilka źródeł naraz i ich łączenie**: MusicBrainz + Cover Art Archive, Deezer i iTunes. Czego brakuje w wybranym źródle (okładka, gatunek, rok, numer utworu, ISRC), aplikacja uzupełnia z pozostałych – w razie potrzeby dopytuje Deezer/iTunes o konkretny album. Wyniki są oceniane według podobieństwa tytułu i wykonawcy, czasu trwania oraz wersji utworu (live, remix, acoustic…).
5. **Wybór właściwego wydania**: aplikacja preferuje oficjalny album studyjny i rok pierwszego wydania zamiast składanek, koncertówek, bootlegów i edycji „Deluxe”. Album podany w tagach ma pierwszeństwo.
6. **Pisownia z polskimi znakami**: gdy jedno ze źródeł ma pisownię z diakrytykami (np. „Podsiadło” zamiast „Podsiadlo”), aplikacja wybiera tę wersję.

## Funkcje

Interfejs w stylu **Material Design 3** z czterema widokami: **Biblioteka**, **Weryfikacja**, **Historia** i **Ustawienia**.

- **Biblioteka:**
  - podsumowanie kompletności (tagi, okładki, teksty z czasami);
  - szybkie filtry: brak tagów, brak okładki, brak tekstu, bez czasów, propozycje, duplikaty, problemy;
  - filtry zaawansowane: czego brakuje, status, format, folder, zakres kompletności;
  - wyszukiwarka, sortowanie, widok albumów.
- **Wczytywanie:**
  - folder z podfolderami albo bez nich (przełącznik „Uwzględniaj podfoldery”);
  - wybrane pliki;
  - dokładanie kolejnych folderów i plików do listy;
  - przeciąganie na okno.
- **Weryfikacja:**
  - lista propozycji z filtrami (pewne / do sprawdzenia, rodzaj zmian, rozpoznane po dźwięku) i porównanie „przed / po”;
  - w zmianach tagów widać tylko zmieniane pola: nowa wartość obok starej, przekreślonej na czerwono;
  - każde pole można odznaczyć albo poprawić ręcznie;
  - okładki z **rzeczywistą rozdzielczością** i wielkością pliku, porównane z obecną;
  - skróty: **A** akceptuj, **D** odrzuć, **S** pomiń, **←/→** poprzednia/następna; po każdej decyzji widok przechodzi do następnej propozycji;
  - „Akceptuj pewne” zbiorczo i lista pól, których nigdy nie zmieniać (np. gatunek).
- **Zapis w tle:** zaakceptowane zmiany trafiają do kolejki, która zapisuje kilka plików równolegle. Można w tym czasie dalej weryfikować.
- **Edycja utworu:** panel z kartami Tagi / Okładka / Tekst / Plik. „Zapisz i dalej” (Enter) przechodzi od razu do kolejnego utworu.
- **Teksty z wielu źródeł:** najpierw z czasami (LRCLIB, NetEase), potem zwykłe (Tekstowo.pl, Genius, lyrics.ovh). Każdy wynik jest sprawdzany: tytuł, wykonawca i zgodność czasów z długością utworu. Ręczne wyszukiwanie przeszukuje wszystkie źródła naraz.
- **Pliki .lrc:** wykryte pliki `.lrc` można jednym kliknięciem przenieść do środka plików muzycznych (także w analizie). Plik `.lrc` po przeniesieniu jest ukrywany, usuwany albo zostawiany. Jeśli aplikacja ma tworzyć `.lrc`, są one ukryte (Windows).
- **Szybkość:** pamięć podręczna tagów (ponowne wczytanie folderu jest prawie natychmiastowe), zapis wielu plików naraz bez czekania na najwolniejszy, jednokrotne pobieranie okładki dla całego albumu. Maksymalna równoległość jest domyślna.
- **Teksty z czasami w środku pliku:** MP3 (USLT + natywna ramka SYLT), FLAC/OGG/OPUS (LYRICS), M4A (©lyr). Pliki `.lrc` są opcjonalne.
- Podgląd karaoke z odtwarzaczem, korekta przesunięcia i ręczna synchronizacja.
- Zmiana nazw plików według wzorca, edycja zbiorcza, numeracja, okładka dla wielu plików.
- Historia z cofaniem (pojedyncze pliki lub całe operacje), raport CSV.
- Motyw ciemny, jasny lub systemowy, 5 kolorów, PL/EN.
- Sprawdzanie aktualizacji.

Obsługiwane formaty: MP3, FLAC, M4A/MP4/AAC/ALAC, OGG, OPUS, WAV, WavPack, APE, AIFF, MPC, Speex.

## Pobieranie

Aplikację buduje automatycznie wypchnięcie tagu wersji (np. `v1.2.3`). Pliki trafiają do **Releases**:

| Plik | Platforma |
|---|---|
| `OpenMusicTagger_x.y.z_x64-setup.exe` | Windows 10/11, instalator (dla bieżącego użytkownika lub – z uprawnieniami administratora – dla wszystkich) |
| `OpenMusicTagger_x.y.z.apk` | Android 8.0+ |

Strona aplikacji: <https://blacksingularities.github.io/MusicTagger/>

### Android: dostęp do plików

Przy pierwszym uruchomieniu aplikacja otwiera ekran uprawnienia **„Dostęp do wszystkich plików”**. Bez niego Android nie pozwala zapisywać tagów w plikach muzycznych. Foldery wybiera się wbudowaną przeglądarką: Muzyka, Pobrane, karta SD.

### Android: stały klucz podpisu (zalecane)

Bez stałego klucza każdy build jest podpisany innym, jednorazowym kluczem, więc przed aktualizacją trzeba odinstalować poprzednią wersję. Żeby aktualizacje instalowały się normalnie, utwórz klucz raz:

```bash
keytool -genkeypair -v -keystore musictagger.jks -alias musictagger -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 musictagger.jks   # na Windows: certutil -encode musictagger.jks out.txt
```

Następnie w GitHub → Settings → Secrets and variables → Actions dodaj:

- `ANDROID_KEYSTORE_BASE64`: wynik `base64`,
- `ANDROID_KEYSTORE_PASSWORD`: hasło,
- `ANDROID_KEY_ALIAS`: `musictagger`.

## Budowanie lokalne

Wymagania: Rust (stable), Node 20+, a na Linuksie dodatkowo `libwebkit2gtk-4.1-dev`.

```bash
npm install
npm run dev          # tryb deweloperski
npm run build        # instalator dla bieżącego systemu
cd src-tauri && cargo test   # testy (zapis/odczyt tagów wymaga ffmpeg)
```

Android (wymaga Android SDK i NDK oraz `NDK_HOME`):

```bash
npx tauri android init
python3 scripts/patch-android.py
npx tauri android build --apk
```

## Struktura

```
src-tauri/src/
  lib.rs          komendy dla interfejsu, stan, zadania w tle
  engine.rs       silnik dopasowywania (zapytania, ocena, wybór wydania, propozycje)
  hints.rs        heurystyki nazw plików, normalizacja, podobieństwo
  tags.rs         odczyt/zapis tagów (lofty), okładki, ocena kompletności
  ops.rs          zastosowanie zmian, teksty/.lrc, zmiana nazw
  history.rs      historia zmian z cofaniem
  fingerprint.rs  odcisk audio (Chromaprint w czystym Rust)
  sources/        MusicBrainz, Deezer, iTunes, LRCLIB, AcoustID
ui/               interfejs (HTML/CSS/JS, bez kroku budowania)
.github/workflows/build.yml   automatyczne budowanie i publikacja
```

---

**Pomysł i wykonanie: Adam Rędzikowski · [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenMusicTagger – Android" width="400">
  <img src="docs/posters/windows.png" alt="OpenMusicTagger – Windows" width="400">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/musictagger">redzikowski.com/portfolio/musictagger</a></p>
<!-- posters:end -->
