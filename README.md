# Wrota Przeznaczenia 0.3 — Atlas klasyczny

Grywalna przeglądarkowa gra fantasy, inspirowana klasycznymi planszówkami. HTML + CSS + JavaScript, bez serwera gry, zależności i kompilacji. Tryby solo, CPU i hot seat.

## Start
Otwórz `index.html` w Chrome/Edge/Firefox albo uruchom `python -m http.server 8000` w katalogu projektu. W przeglądarce otwórz `http://localhost:8000`.

## GitHub Pages
1. Utwórz repozytorium `wrota-przeznaczenia`.
2. Rozpakuj ZIP. Wgraj **zawartość** katalogu (w tym `index.html`, `js`, `css`, `.nojekyll`), bez dodatkowego folderu nadrzędnego.
3. W Settings → Pages → Build and deployment wybierz Deploy from a branch, `main`, `/(root)` i Save.
4. Adres pojawi się w Settings → Pages. Format: `https://NAZWA-UZYTKOWNIKA.github.io/wrota-przeznaczenia/`.

## Grafika historyczna i prawa
Publiczny pakiet ma autorską planszę złożoną z fragmentów wcześniej wygenerowanych ilustracji tuszem i akwarelą w układzie zrekonstruowanym na podstawie zdjęcia. Nie zawiera skanu planszy Sfery. Opcja „Własna plansza” pozwala lokalnie wczytać wyprostowany obraz 1350 × 1000. Nie przesyła obrazu na serwer; trzeba go wczytać ponownie po odświeżeniu. Pakiet lokalny zawiera dostarczoną fotografię po korekcji perspektywy; nie publikuj go bez sprawdzenia praw do planszy i zdjęcia oraz uzyskania wymaganych zezwoleń. Pakiet publiczny też nie stanowi gwarancji prawnej: odwzorowanie układu i nazw wymaga własnej oceny przed publikacją. Nie jest to oficjalny produkt Sfery.

## Mechanika
- 49 pól głównej planszy: 24 zewnętrzne, 16 środkowych, 8 wewnętrznych i centrum. Granice klikalne ręcznie dopasowane do zdjęcia. Pola są nieregularnymi czworokątami, zgodnie ze źródłem, nie dosłownymi heksagonami.
- Pięć innych krain zachowanych z 0.2. Bramy dostosowano do nowej topologii: Strażnik ↔ Wzgórza, Miasto ↔ miasto, Ruiny ↔ podziemia, Skały ↔ smocze szczyty, Ruiny środkowe ↔ jaskinia, Jaskinia Czarownika ↔ otchłań, Tajemne Wrota ↔ krąg wewnętrzny (3 pieczęcie).
- Każde lądowanie, także po przejściu, dobiera nową kartę; po rozpatrzeniu można skorzystać z dodatkowej akcji. Przy wyczerpaniu talii i stosu odrzuconych działa neutralna karta zastępcza. Przejście przez bramę maksymalnie raz na turę.
- Zasady kart, bohaterowie, pieczęcie i walka to autorski silnik 0.2, nie wierna instrukcja Sfery. Wewnętrzny krąg liniowy prowadzi do finałowej korony; można ponawiać finał.
- Zapis v3 jest niekompatybilny z v1/v2 z powodu zmienionych identyfikatorów pól. Nową rozgrywkę zacznij od początku.
- Nie ma multiplayera internetowego. Hot seat to kilku graczy przy jednym urządzeniu.

## Struktura
`index.html` – ekran i interfejs; `css/game.css` – wygląd; `js/board.js` – mapa i wielokąty pól; `js/game.js` – silnik, karty, AI i renderowanie; `js/config.js` – źródła grafiki; `assets/atlas-malowany.webp` – autorska plansza.

## Uwaga
Nazwy i położenie pól odczytano z dostarczonego zdjęcia. Granice są przybliżone ręcznie, a zasady drobnego druku nie zostały przepisane. Wariant autorski jest cyfrowym montażem wcześniej wygenerowanych ilustracji, nie nową ręcznie malowaną kopią oryginału. Pięć dodatkowych krain zachowuje grafikę wektorową z 0.2.

## Testy
Sprawdzono składnię JavaScript, 49 klikalnych obszarów i obowiązkowe dobieranie karty po ruchu. Osiem symulacji czterech graczy komputerowych zakończyło się zwycięstwem. Test przeglądarkowy wykonano po wczytaniu zawartości HTML, CSS i JS, ponieważ lokalny HTTP był blokowany w środowisku testowym. Wdrożenie na koncie GitHub nie zostało wykonane.
