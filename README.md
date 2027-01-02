# doom

Chodzenie po mapie z Dooma w prawdziwym oknie: ściany z teksturami, drzwi, windy, przełączniki, niebieski klucz, sekrety i wyjście. Potworów i broni nie ma. Działa na macOS i na Linuksie.

![Okno gry: brama z niebieskimi krzyżami, trawa i mury, a na dole pasek z życiem, liczbą rzeczy, sekretami, kluczem i czasem](widok.png)

Rysowanie jest przepisane z [blooddoom](https://github.com/ilyasakin/blooddoom/tree/812402b08b3be67482c71e480f7e98488e7f8d77), silnika Dooma w języku Blood, na [Sowę](https://github.com/sowalang/sowa). Oba programy rysują te same klatki co do punktu, więc da się uczciwie porównać ich szybkość: [docs/porownanie.md](docs/porownanie.md).

Ten projekt pokazuje:

- program, w którym liczy się szybkość: każda klatka to 53 760 punktów policzonych od nowa ([impl/view.impl.sowa](impl/view.impl.sowa)),
- czytanie pliku binarnego: mapa, tekstury i obrazki są w pliku WAD, wbudowanym w program ([impl/wad.impl.sowa](impl/wad.impl.sowa), [impl/art.impl.sowa](impl/art.impl.sowa)),
- grę jako czystą funkcję `step`: stan i klawisze na wejściu, nowy stan na wyjściu. Dzięki temu test przechodzi całą mapę od startu do wyjścia, bez okna ([tests/main.test.sowa](tests/main.test.sowa)),
- zasady gry w dokumencie ([docs/zasady.md](docs/zasady.md)).

## Uruchomienie

Potrzebny jest [kompilator Sowy](https://github.com/sowalang/sowa/blob/main/compiler/README.md), a na Linuksie w wersji nowszej niż 0.3.4. Okno na Linuksie działa przez X11, a na Waylandzie przez XWayland.

```sh
sowa build
.sowa/app_rs
```

`sowa run` też działa, ale program bez kompilacji rysuje dużo wolniej.

Strzałki albo W i S chodzą, strzałki w bok obracają, A i D idą w bok, Shift biegnie, a spacja albo E otwiera drzwi. Esc zamyka okno.

Sprawdzenie:

```sh
sowa check
sowa test
```

## Dane

`impl/data/e1m1.wad` to jedna mapa z [Freedoom](https://freedoom.github.io) 0.13.0, wolnego zestawu danych do Dooma, razem z teksturami, których używa. Wycina ją [dane/wytnij.py](dane/wytnij.py):

```sh
python3 -I dane/wytnij.py freedoom1.wad E1M1 e1m1.wad
```

## Czego nie ma

- Potworów, broni i strzelania.
- Dźwięku.
- Innych map i zapisu gry.

## Licencja

Gra jest na licencji [MIT](LICENSE). W tym samym pliku są licencje silnika blooddoom, z którego przepisane jest rysowanie, i danych z Freedoom.
