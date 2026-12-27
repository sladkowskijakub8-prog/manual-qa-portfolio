# TC-008 – Sortowanie produktów według ceny rosnąco

- **ID:** TC-008
- **Moduł:** Lista produktów
- **Typ:** Funkcjonalny, pozytywny
- **Priorytet:** Low
- **Status wykonania:** PASS

## Cel
Sprawdzenie, czy lista produktów może zostać posortowana według ceny rosnąco.

## Warunki wstępne
- Użytkownik jest zalogowany jako `standard_user`.
- Wyświetla się lista produktów.

## Kroki
1. Otwórz https://www.saucedemo.com/.
2. Zaloguj się jako `standard_user`, używając hasła `secret_sauce`.
3. Otwórz listę sortowania produktów.
4. Wybierz opcję **Price (low to high)**.
5. Porównaj ceny kolejnych produktów na liście.

## Oczekiwany rezultat
Produkty są wyświetlone w kolejności od najniższej do najwyższej ceny.

## Rzeczywisty rezultat
Tester potwierdził, że sortowanie produktów według ceny rosnąco zadziałało prawidłowo.

## Status
PASS
