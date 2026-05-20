# Minutnik do Planszówek

Prosta, responsywna aplikacja webowa stworzona z myślą o kontrolowaniu czasu tury podczas gier planszowych. Działa płynnie zarówno na komputerach (skróty klawiszowe), jak i urządzeniach mobilnych (obsługa dotyku).

## Funkcje
* **Dwa progi ostrzegawcze:** Komunikaty dźwiękowe informujące o zbliżającym się końcu czasu (domyślnie przy 30 s i 10 s).
* **Obsługa dotyku:** Resetowanie czasu tury poprzez dotknięcie dowolnego miejsca na głównym ekranie.
* **Pamięć ustawień (LocalStorage):** Przeglądarka zapamiętuje ostatnio używane czasy (całkowity i progi ostrzegawcze), dzięki czemu nie trzeba ich wpisywać ponownie po zamknięciu karty.
* **Pauza:** Możliwość wstrzymania odliczania (oraz aktualnie odtwarzanego dźwięku) w przypadku przerw w grze.

## Sterowanie
* **Kliknięcie / Dotknięcie ekranu / Spacja** - Resetuje licznik do wartości początkowej.
* **Klawisz `P` / Przycisk Pauzy** - Wstrzymuje i wznawia odliczanie.
* **Klawisz `ESC` / Przycisk Ustawień** - Wraca do ekranu konfiguracji.

## Pliki dźwiękowe (Licencja)
Użyte w projekcie komunikaty dźwiękowe pochodzą z darmowych zasobów [Pixabay](https://pixabay.com/) i są wykorzystywane na mocy ich otwartej licencji.

## Uruchomienie lokalne
Aplikacja nie wymaga serwera bazodanowego ani backendu. Wystarczy pobrać pliki projektu i otworzyć plik `index.html` w dowolnej nowoczesnej przeglądarce.