# 🦠 Gram-Survivor: Szalka Petriego

**Zręcznościowy survival 2,5D o bakterii, która próbuje przetrwać na szalce Petriego.**
Zbierasz glukozę, dzielisz się, przejmujesz plazmidy i walczysz antybiotykami z konkurencyjnymi mikrobami.
Przetrwaj kolejne pasaże: bakteriofagi, komórki odpornościowe, bossów, biofilmy, szok cieplny i barwienie metodą Grama.
Po drodze odblokowujesz encyklopedię mikrobiologiczną ze źródłami.

### ▶ [Zagraj w przeglądarce](https://nonahex-4.github.io/gram-surviror/)

<img width="1470" height="814" alt="image" src="https://github.com/user-attachments/assets/49f2dcc6-e38d-4bbe-bb33-e93b4554c3d6" />

> Jeden plik `index.html`, czysty HTML5 Canvas i JavaScript, bez bibliotek i bez budowania.
> Działa na komputerze i telefonie, po polsku i po angielsku.

---

## Spis treści

- [Uruchomienie](#-uruchomienie)
- [Sterowanie](#-sterowanie)
- [Szczepy](#-szczepy)
- [Mechaniki](#-mechaniki)
- [Nauka i progresja](#-nauka-i-progresja)
- [Ustawienia i dostępność](#-ustawienia-i-dostępność)
- [Wygląd](#-wygląd)
- [Technologie](#-technologie)
- [Zastrzeżenie](#-zastrzeżenie)
- [Licencja](#-licencja)

---

## ▶ Uruchomienie

**Online:** otwórz [nonahex-4.github.io/gram-surviror](https://nonahex-4.github.io/gram-surviror/).

**Lokalnie:**

1. Pobierz `index.html`.
2. Otwórz go w przeglądarce (Chrome, Firefox, Edge lub Safari).
3. Przy pierwszym uruchomieniu możesz przejść krótki samouczek (ok. 2 minuty). Potem wybierz podłoże i szczep, i graj.

Gra działa też offline. Bez internetu zamiast czcionek z Google Fonts użyje czcionek systemowych, a reszta działa bez zmian.

Postęp (punkty DNA, ulepszenia, osiągnięcia, encyklopedia, ustawienia) zapisuje się automatycznie w przeglądarce (`localStorage`).

## 🎮 Sterowanie

| Akcja | Komputer | Pad | Telefon |
|---|---|---|---|
| Ruch | `W` `A` `S` `D` / strzałki | lewa gałka / krzyżak | dotknij lewej połowy ekranu (joystick pojawia się pod palcem) |
| Umiejętność szczepu | `Spacja` | `A` | przycisk ✦ |
| Cięcie CRISPR-Cas (infekcja fagowa) | `E` | `B` / `X` | przycisk **E** |
| Zmiana antybiotyku | `Q` / `R` lub `1`–`6` | `LB` / `RB` | przycisk 💊 |
| Tryb mikroskopu | `M` | `Y` | przycisk 🔬 |
| Pauza | `P` / `Esc` | `Start` | przycisk **II** |
| Pełny ekran | `F` lub przycisk w menu i pauzie | – | przycisk ⛶ |
| Nawigacja w menu | strzałki + `Enter` | krzyżak + `A`, `B` wstecz | dotyk |

- Klawisze zmienisz w **Ustawieniach**.
- Toksyny i antybiotyk strzelają automatycznie w najbliższy cel. Glukoza przyciąga się sama z niewielkiej odległości.
- Wybór szczepu: klik lub `1`–`5`. Wybór plazmidu: klik lub `1`–`3`.

## 🧫 Szczepy

| Szczep | Typ | Umiejętność |
|---|---|---|
| *Staphylococcus aureus* | ziarniak Gram-dodatni | gruba mureina: tarcza ze zgrubiałej ściany komórkowej, odporność na MAC |
| *Escherichia coli* | pałeczka Gram-ujemna | chemotaksja (zryw) i szok endotoksyczny LPS po lizie komórki |
| *Pseudomonas aeruginosa* | pałeczka Gram-ujemna | biofilm (quorum sensing), słabsze działanie antybiotyków |
| *Bacillus subtilis* 🔒 | laseczka Gram-dodatnia | endospora: chwilowa nietykalność i leczenie, naturalna kompetencja |
| *Mycobacterium smegmatis* 🔒 | prątek kwasooporny | woskowa osłona z kwasów mykolowych: odporność na antybiotyki i barwienie |

🔒 Te szczepy odblokowujesz za punkty DNA.

## ⚔ Mechaniki

### Rozwój bakterii
- **Podziały komórkowe:** zebrana glukoza prowadzi do podziału, a po każdym podziale wybierasz plazmid.
- **Plazmidy i synergie:** beta-laktamaza, otoczka śluzowa, pompa efflux, szybsze rzęski, CRISPR-Cas, chemoreceptory,
  enzymy lityczne, kaseta genowa (wielostrzał), białka szoku cieplnego, DNaza, dyspersyna B i inne.
  Niektóre pary tworzą synergie, np. beta-laktamaza i pompa efflux dają wielolekooporność (MDR).
- **Horyzontalny transfer genów:** koniugacja (pilus F) i transformacja (fragmenty wolnego DNA) dają dodatkowe plazmidy.

### Antybiotyki
- **Antybiotyki jako broń:** penicylina, wankomycyna, polimyksyna B, cyprofloksacyna, ryfampicyna i nystatyna.
  Każdy lek działa zgodnie ze swoim rzeczywistym spektrum, np. polimyksyna tylko na Gram-ujemne, a nystatyna tylko na grzyby.
- **Antybiotykooporność:** nadużywanie jednego leku zwiększa presję selekcyjną i pojawiają się oporne szczepy
  (β-laktamaza, vanA, mcr-1, gyrA, rpoB). Trzeba zmieniać leki.
- **Krążki z antybiotykami:** strefy zahamowania (penicylina, wankomycyna, cyprofloksacyna) rosną jak w teście Kirby-Bauera.
  W strefie MIC obrażenia są największe, a zbieranie glukozy jest zablokowane.

### Przeciwnicy
- **Konkurencyjne mikroby:** *Streptococcus pyogenes* (łańcuszki), *Klebsiella pneumoniae* (otoczka),
  *Bacillus cereus* i *Geobacillus stearothermophilus* (endospory), *Clostridium perfringens* (toksyna α),
  *Mycobacterium tuberculosis* (kwasooporny) i *Listeria monocytogenes* (rośnie w zimnie). Wszystkie zjadają też Twoją glukozę.
- **Makrofagi i neutrofile:** gonią gracza. Makrofagi są wolne, wytrzymałe i spowalniają.
- **Bossowie co 3 pasaże:** neutrofil z sieciami NET, komórka olbrzymia Langhansa, układ dopełniacza (MAC) i grzyb *Candida albicans*.
- **Bakteriofagi:** po trafieniu masz kilka sekund na wycięcie wirusa (CRISPR-Cas). Inaczej czeka Cię liza (cykl lityczny)
  albo lizogenia (profag z bonusem, który stres może indukować). Sprzymierzony koktajl fagowy poluje na wrogie bakterie.
- **Biofilm:** wrogie bakterie w macierzy EPS są odporniejsze, więc najpierw trzeba rozbić macierz. Co 5. pasaż to poziom biofilmu.

### Środowisko
- **Podłoża jako mapy:** agar odżywczy, agar z krwią (hemoliza), podłoże MacConkeya, podłoże Chapmana i agar czekoladowy.
  Każde ma inne zasady, a trudniejsze dają mnożnik DNA.
- **Krzywa wzrostu:** fazy lag, logarytmiczna, stacjonarna i zamierania sterują tempem pojawiania się wrogich bakterii.
- **Temperatura i pH:** szok cieplny 45 °C, chłodzenie 4 °C i zakwaszenie do pH 4,5 działają różnie na różne szczepy.
- **Barwienie metodą Grama (co 4. pasaż):** fiolet krystaliczny, płyn Lugola, alkohol, safranina.
  Szczepy Gram-dodatnie i Gram-ujemne reagują inaczej. Schowaj się w biofilmie, żeby nie zostać wybarwionym.
- **Tryby mikroskopu:** widok normalny, barwienie Grama, barwienie Ziehla-Neelsena i preparat przyżyciowy.
  Fagów w mikroskopie świetlnym nie widać.

## 📖 Nauka i progresja

- **Encyklopedia (41 haseł, PL/EN):** szczepy, mikroby, komórki odpornościowe, wirusy, leki, podłoża i pojęcia.
  Hasła mają poprawną łacińską nomenklaturę i klikalne źródła (LPSN, NCBI Taxonomy, WHO, Wikipedia). Odblokowujesz je w trakcie gry.
- **Ściąga w pauzie:** tabela skuteczności leków na mikroby, które już spotkałeś.
- **Podsumowanie po śmierci:** co Cię zabiło, czego się nauczyłeś, nowe hasła i zdobyte osiągnięcia.
- **Bank DNA:** punkty DNA z każdej gry wydajesz na stałe ulepszenia i nowe szczepy.
- **21 osiągnięć** z mikrobiologicznymi nazwami, np. „Koch byłby dumny”, „Fleming 1928”, „Charpentier i Doudna”.
- **Samouczek** przy pierwszym uruchomieniu, który można powtórzyć z menu.

## ⚙ Ustawienia i dostępność

- Język polski i angielski.
- Muzyka i efekty dźwiękowe generowane na żywo (Web Audio), z suwakami głośności.
- Tryb dla daltonistów: symbole +/−/AF przy bakteriach i kontrastowe barwy Grama.
- Oszczędzanie baterii (30 FPS, mniej efektów), włączane automatycznie przy niskim FPS.
- Automatyczna pauza po przełączeniu karty lub aplikacji.
- Tryb pionowy i poziomy na telefonie, z obsługą wcięć ekranu (notch).
- Pełna obsługa klawiaturą i padem, widoczny fokus w menu.
- Ograniczone animacje interfejsu, gdy system ma włączoną opcję „ogranicz ruch”.

## 🎨 Wygląd

- Ciemny interfejs z matowego szkła z miętowym akcentem, a do tego bursztyn i fiolet jako kolory pomocnicze.
- Typografia: **Instrument Serif** w tytułach i łacińskich nazwach gatunków, **Inter** w interfejsie, **JetBrains Mono** przy klawiszach i liczbach.
- Jasna, kolorowa szalka z agarem jako plansza, na ciemnym stole laboratoryjnym.
- Płynne wejścia ekranów, efekty po najechaniu i HUD w tym samym stylu co menu.

## 🛠 Technologie

- HTML5 Canvas 2D z własnym rzutem izometrycznym
- Czysty JavaScript, bez bibliotek i bez kroku budowania
- Sterowanie dotykowe (Pointer Events), Gamepad API i Fullscreen API
- Web Audio API (proceduralna muzyka i efekty)
- `localStorage` do zapisu postępu
- Czcionki z Google Fonts (jedyny zasób z zewnątrz, opcjonalny)

## ⚠ Zastrzeżenie

Gram-Survivor: Szalka Petriego to projekt rozrywkowo-edukacyjny i **nie jest w pełni zgodny z wiedzą naukową**.
Mechaniki są uproszczone i przerysowane na potrzeby rozgrywki: bakterie „strzelają”, rozmiary nie są w skali,
antybiotyki działają w strefach wzorowanych na teście Kirby-Bauera, a plazmid zdobywa się po każdym podziale.

Fakty w encyklopedii są opisane starannie i mają źródła, ale gra nie zastępuje podręcznika.
Nie nadaje się jako jedyny materiał do nauki na egzamin ani do podejmowania decyzji medycznych.
Rzetelną wiedzę znajdziesz w podręcznikach mikrobiologii.

## 📄 Licencja

Dodaj wybraną licencję (np. MIT) w pliku `LICENSE`.
