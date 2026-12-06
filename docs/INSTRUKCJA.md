# StyleLab — instrukcja obsługi

*English version: [USER_GUIDE.md](USER_GUIDE.md)*

StyleLab to zestaw trzech programów do styli Yamaha Genos:

| Program | Do czego służy |
|---|---|
| **StyleLab Pads** | Dwa decki ze stylami, przeciąganie padów i sekcji między nimi, odsłuch na żywo przez MIDI. |
| **StyleLab Editor** | Jeden styl: odsłuch sekcji, edycja nut, zmiana programów, wysyłka na pendrive. |
| **StyleLab Remixer** | Kopiowanie całych kanałów lub sekcji ze stylu B (źródło) do stylu A (cel) w siatce. |

> **Oryginały nigdy nie są nadpisywane.** Każdy zapis pyta o nową nazwę pliku.

## 1. Pierwsze uruchomienie

1. Podłącz Genos przez USB i włącz go (port MIDI OUT jest potrzebny tylko do odsłuchu).
2. Uruchom program. Jeśli Genos włączyłeś później, kliknij **⟳** obok listy portów.
3. Wybierz port **MIDI OUT** Genosa. Wybór jest zapamiętywany.
4. Opcjonalnie: wskaż folder ze stylami przyciskiem **Folder…** w oknie *Style* (folder z listą brzmień w oknie *Brzmienia*, folder `.pad` w oknie *Multi Pad*).
5. Przycisk 🌐 (prawy górny róg) przełącza **EN ⇄ PL**; zmiana działa po ponownym uruchomieniu.

Zamknij **Genos LIVE** i inne programy, które zajmują port MIDI — korzystać z niego może jeden program naraz.

### Pliki z Genosa

StyleLab nie czyta wewnętrznej pamięci Genosa — pracuje na **plikach na komputerze**. Zanim zaczniesz:

Instalator tworzy foldery `Dokumenty\StyleLab\Styles`, `Pads` i `Voices` i ustawia je w programach przy pierwszym uruchomieniu — wystarczy wrzucić tam swoje pliki (inne foldery nadal wskażesz przyciskiem **Folder…**).

1. Skopiuj **style** (pliki `.sty`, `.prs`, `.T…`) z Genosa na pendrive (*Style → USB* albo menedżer plików Genosa), a stamtąd do folderu na komputerze.
2. To samo zrób z **Multi Padami** (pliki `.pad`) i z **listą brzmień** używaną w oknie *Voices*.
3. Wskaż te foldery przyciskiem **Folder…** w oknach *Styles*, *Voices* i *Multi Pad*. Wybór jest zapamiętywany.
4. Po pracy zapisz jako **nowy** plik i przenieś go z powrotem przyciskiem **USB→Genos** (rozdział 6).

Odsłuch na żywo przez MIDI wymaga Genosa podłączonego USB, ale edycja, zapis i kopiowanie plików działają bez niego.

## 2. StyleLab Pads

### Układ

![Dwa decki](img/decks.png)

![StyleLab Pads](img/pads.png)

- **DECK A / DECK B** — każdy deck trzyma jeden styl. Wiersze to osiem kanałów stylu (Rhythm 1/2, Bass, Chord 1/2, Pad, Phrase 1/2), kolumny to sekcje (Intro, Main A–D, Fill, Ending). Każda komórka to **pad**.
- **Panele boczne** — *STYLE* (biblioteka), *BRZMIENIA*, *★ ULUBIONE*, *PAD* (Multi Pad). Otwierasz je przyciskami u góry po prawej.
- **Pasek górny** — wybór portu z **⟳**, **▶ A + B** (odsłuch zaznaczenia z obu decków), **■ STOP** oraz przełączniki *co wklejać*.

### Wczytanie stylu
Przeciągnij styl z listy *Style* na deck albo zaznacz go i kliknij **→ DECK A / → DECK B** (działa też dwuklik).

### Wklejanie fragmentu między deckami
1. Zaznacz pad (klik). **Ctrl+klik** zaznacza pady jako warstwy; możesz też kliknąć przycisk sekcji.
2. Przeciągnij zaznaczenie na pad drugiego decka (pad, na który upuszczasz, wybiera kanał docelowy) albo na przycisk sekcji.
3. Wcześniej ustaw przełączniki *co wklejać*:

| Przełącznik | Znaczenie |
|---|---|
| **NUTY** | Kopiuje nuty. |
| **BRZMIENIE** | Kopiuje brzmienie i całe ustawienie kanału: głośność, pan, wysyłki reverb/chorus/variation, cutoff/rezonans, EQ, efekt wstawkowy. |
| **CASM** | Kopiuje reguły akordów (na jakich akordach gra kanał). |
| **ZAPĘTL FRAZĘ** | Gdy wklejana fraza jest krótsza niż sekcja docelowa, powtarza ją do końca sekcji. |
| **WSZYSTKIE AKORDY** | Po wklejeniu włącza kanał dla wszystkich typów akordów (przydatne, gdy bas lub akordy milczały np. na molowych). |
| **NAGŁÓWEK** | Zapisuje ustawienie brzmienia i efektów także w nagłówku stylu, żeby Genos faktycznie je zastosował. Zostaw włączone. |
| **CZYŚĆ KANAŁ** | Czyści kanał docelowy przed wklejeniem, żeby nic ze starego ustawienia nie zostało. |
| **PĘTLA** | Odsłuch w pętli. |
| **AUTO ▶** | Odtwarza automatycznie po upuszczeniu lub zaznaczeniu. |

Po wklejeniu krótki komunikat mówi, czy kanał jest teraz identyczny ze źródłem (*1:1 ✔*), albo wymienia różnice.

4. Przycisk **Zapisz jako…** na decku zapisuje nowy plik stylu. Skopiuj go na Genos (zob. *Wysyłanie na Genos*).

### Menu pada (prawy klik)
Odsłuch solo · Edytuj nuty (piano roll) · Wstaw fragment z pliku MIDI · MIDI na siatce piano · Brzmienia · Zmień brzmienie · Skopiuj wszystkie ustawienia (brzmienie, miks, CASM) z kanału · Do ulubionych · Wyczyść pad.

### Brzmienia
Otwórz okno *Brzmienia* i kliknij brzmienie, żeby je usłyszeć (przy włączonym *PRÓBA PO KLIKNIĘCIU*), potem **przeciągnij je na pad**. *TYLKO TA SEKCJA* ogranicza zmianę do bieżącej sekcji. **Shift + kółko myszy** nad padem przełącza na sąsiednie brzmienia.

### Multi Pad (pliki `.pad`)
Okno *Multi Pad* pokazuje banki Multi Pad Genosa na stronach (P1, P2, …). Kliknij pad, żeby go usłyszeć, potem przeciągnij go (uchwyt ⠿) na pad decka. **Open .pad…**, **New** i **Save as…** zarządzają plikami; *miks jak w stylu* stosuje głośność, pogłos, EQ i efekty kanału w odsłuchu; *zapętlaj do końca sekcji* powtarza pad.

### Ulubione
Zaznacz komórki i kliknij **★ Do ulubionych**, żeby zapisać fragment w banku. Fragment z *Ulubionych* możesz później przeciągnąć na pad lub sekcję. Banki zmienisz, przeniesiesz lub usuniesz z menu listy.

### Skróty
**Spacja** stop · **Ctrl+Z** cofnięcie ostatniej zmiany na aktywnym decku · **Esc** anulowanie przeciągania.

## 3. Edytor nut (piano roll)

![Piano roll](img/piano-roll.png)


Otwierasz go z menu pada (**Edytuj nuty**) w Pads albo zaznaczając jeden kanał w Editorze (działa też dwuklik).

- **Dodanie nuty**: dwuklik w siatce. **Usunięcie**: prawy klik na nucie albo zaznaczenie i **Delete**.
- **Przesuwanie / zmiana długości / zaznaczanie**: przeciąganie; ramką zaznaczasz wiele nut, **Shift** dodaje do zaznaczenia.
- **Klawiatura (po lewej)**: kliknij klawisz, żeby usłyszeć dźwięk przez Genos z brzmieniem kanału.
- **Pasek narzędzi**: siatka, velocity, **Kwantyzuj**, **Duplikuj**, **Cofnij / Ponów**, **Zoom**.
- **Pasek odsłuchu**: port, kanał, BPM, **Pętla**, **▶ Odtwórz**. Gdy pętla gra, zmiany dołączają od następnego przejścia — bez ponownego startu.
- **Zastosuj do stylu** zapisuje nuty w stylu (styl nadal trzeba zapisać).

| Klawisz | Działanie |
|---|---|
| Spacja | Odtwarzanie / stop |
| ↑ / ↓ | Przesunięcie zaznaczenia o półton (**Shift** = oktawa) |
| ← / → | Przesunięcie zaznaczenia w czasie |
| Ctrl+A / Ctrl+D | Zaznacz wszystko / duplikuj |
| Ctrl+Z / Ctrl+Y | Cofnij / ponów |
| Delete | Usuń zaznaczone nuty |

### Nagrywanie z klawiatury MIDI
1. Wybierz **Wejście** (MIDI IN klawiatury) i kanał wejściowy (0 = dowolny).
2. Ustaw **odliczanie** (takty) i **Metronom**.
3. Tryb **dokładaj** dodaje do istniejących nut, **zastąp wszystko** zaczyna od pustej partii. **Kwantyzuj do siatki** wyrównuje wynik. **Echo na OUT** pozwala słyszeć grane dźwięki przez Genos.
4. Kliknij **● Nagrywaj**. Nuty nagrane w poprzednich przejściach słychać w kolejnych. **■ Zakończ nagranie** dodaje nuty (Ctrl+Z cofa) i uruchamia pętlę.

## 4. StyleLab Remixer

![Remixer](img/remixer.png)


1. Wczytaj **ŹRÓDŁO** (styl B) i **CEL** (styl A) z biblioteki: dwuklik = źródło, przycisk = cel.
2. W siatce źródła (kanał × sekcja) zaznacz komórki — albo cały wiersz/kolumnę klikając nagłówek.
3. Wybierz *co kopiować* (nuty / brzmienie / CASM), *gdzie wkleić* (do tej samej sekcji lub do sekcji zaznaczonej w celu) i kliknij **⬇ KOPIUJ zaznaczone komórki do celu**. **mapuj kanały…** pozwala skierować każdy kanał źródła na inny kanał celu.
4. **⬇ Zastąp CAŁE sekcje** podmienia całe sekcje; **Wyczyść zaznaczone w CELU** opróżnia komórki.
5. **▶ Odsłuch zaznaczenia** / **▶ Graj razem (źródło + cel)** do odsłuchu. **Zapisz CEL jako…** zapisuje nowy plik.

## 5. StyleLab Editor

Wczytaj styl, zaznacz sekcję i kliknij **▶ Odsłuch sekcji**. Przyciski służą do *kopiowania kanałów B → A*, *zastępowania sekcji*, *edycji nut kanału*, *zmiany programu kanału*, *przypisania kanałów*, *czyszczenia* i *transpozycji* kanałów, *importu fragmentu MIDI* oraz otwarcia Remixera. **Zapisz styl A** zapisuje nowy plik.

## 6. Wysyłanie na Genos

Użyj **⇪ USB→Genos**: wybierz pendrive i folder, kliknij *Wyślij na pendrive* (opcjonalnie bezpieczne wysunięcie). Włóż pendrive do gniazda **USB TO DEVICE** i wczytaj styl z menu Genosa *Style → USB*.

### Eksperymentalne: sterowanie przez AI (MCP)

StyleLab można sterować z asystenta AI (np. Claude) przez protokół MCP: asystent otwiera style, czyta i edytuje nuty, zmienia brzmienia i odsłuchuje sekcje, a Ty widzisz efekt w programie. To funkcja **eksperymentalna** i **nie jest częścią instalatora** — wymaga Pythona i ręcznej konfiguracji po stronie klienta AI, dlatego na razie jest dostępna na życzenie. Oryginalne style nigdy nie są nadpisywane; każdy zapis pyta o nową nazwę pliku.

### Odinstalowanie

Użyj skrótu **Uninstall StyleLab** w menu Start albo uruchom `uninstall.cmd` ze strony wydania. Ręcznie: usuń folder `%LOCALAPPDATA%\StyleLab` i folder *StyleLab* w menu Start. Twoje pliki w `Dokumenty\StyleLab` (style, pady, brzmienia) **nie** są ruszane.

## 7. Rozwiązywanie problemów

| Problem | Co zrobić |
|---|---|
| Brak portu / port zajęty | Zamknij Genos LIVE i inne programy MIDI, włącz Genos, kliknij **⟳**. |
| Nic nie słychać | Sprawdź wybrany port oraz czy Genos jest włączony i ma podgłośnione. |
| Wklejony bas lub akordy milczą na niektórych akordach | Włącz **WSZYSTKIE AKORDY** i wklej ponownie. |
| Wklejona partia brzmi inaczej niż oryginał | Włącz **NAGŁÓWEK** i **CZYŚĆ KANAŁ**, wklej ponownie i przeczytaj komunikat *1:1 / różnice*. |
| Zły język | Kliknij 🌐 i uruchom program ponownie. |

Nie pomaga? Zgłoś [problem](../../../issues/new/choose), podając nazwę stylu, sekcję i kanały oraz co miałeś usłyszeć.

## 8. Plany na przyszłość

Jeszcze niedostępne, bez obiecanych terminów:

- **Udostępnianie online między użytkownikami** — publikowanie własnych styli, zestawów padów (`.pad`) i fragmentów, przeglądanie tego, co wrzucili inni, i pobieranie prosto do StyleLab.
- **MCP w instalatorze** — sterowanie przez AI bez potrzeby instalowania Pythona.
- Oceny, tagi i wyszukiwanie (gatunek, tempo, model Genos).
- Wysyłanie będzie dobrowolne i obejmie tylko to, co sam wybierzesz; autor zachowuje prawa do swojej pracy. Materiały komercyjne i należące do Yamahy nie będą przyjmowane.

Pomysły zgłaszaj w [issues](../../issues/new/choose).
