# TC-007 – Usunięcie produktu z koszyka

- **ID:** TC-007
- **Moduł:** Koszyk
- **Typ:** Funkcjonalny, pozytywny
- **Priorytet:** Medium
- **Status wykonania:** PASS

## Cel
Sprawdzenie, czy użytkownik może usunąć wcześniej dodany produkt z koszyka.

## Warunki wstępne
- Użytkownik jest zalogowany jako `standard_user`.
- Co najmniej jeden produkt został dodany do koszyka.

## Kroki
1. Otwórz https://www.saucedemo.com/.
2. Zaloguj się jako `standard_user`, używając hasła `secret_sauce`.
3. Dodaj jeden produkt do koszyka.
4. Otwórz koszyk.
5. Kliknij **Remove** przy dodanym produkcie.

## Oczekiwany rezultat
Produkt znika z listy koszyka, a licznik koszyka aktualizuje się zgodnie z liczbą pozostałych produktów.

## Rzeczywisty rezultat
Tester potwierdził, że produkt został pomyślnie usunięty z koszyka.

## Status
PASS
