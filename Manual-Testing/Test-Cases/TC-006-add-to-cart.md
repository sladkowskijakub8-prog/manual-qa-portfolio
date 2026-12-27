# TC-006 – Dodanie produktu do koszyka

- **ID:** TC-006
- **Moduł:** Produkty / koszyk
- **Typ:** Funkcjonalny, pozytywny
- **Priorytet:** High
- **Status wykonania:** PASS

## Cel
Sprawdzenie, czy użytkownik może dodać produkt do koszyka.

## Warunki wstępne
- Użytkownik jest zalogowany jako `standard_user`.
- Wyświetla się lista produktów.

## Kroki
1. Otwórz https://www.saucedemo.com/.
2. Zaloguj się jako `standard_user`, używając hasła `secret_sauce`.
3. Wybierz dowolny produkt z listy.
4. Kliknij przycisk **Add to cart** przy wybranym produkcie.
5. Sprawdź licznik koszyka.
6. Otwórz koszyk.

## Oczekiwany rezultat
Licznik koszyka zwiększa się o jeden, a wybrany produkt jest widoczny na stronie koszyka z prawidłową nazwą i ceną.

## Rzeczywisty rezultat
Produkt **Sauce Labs Backpack** został dodany do koszyka. Licznik koszyka pokazuje wartość **1**, a na stronie koszyka widoczna jest nazwa produktu i cena **$29.99**. Wynik potwierdzono zrzutem ekranu.

## Status
PASS
