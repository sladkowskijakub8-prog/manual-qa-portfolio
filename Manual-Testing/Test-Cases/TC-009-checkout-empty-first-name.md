# TC-009 – Walidacja formularza Checkout – brak imienia

- **ID:** TC-009
- **Moduł:** Checkout
- **Typ:** Funkcjonalny, negatywny
- **Priorytet:** Medium
- **Status wykonania:** NOT RUN

## Cel
Sprawdzenie, czy formularz zamówienia blokuje przejście dalej, gdy pole First Name jest puste.

## Warunki wstępne
- Użytkownik jest zalogowany jako `standard_user`.
- Co najmniej jeden produkt znajduje się w koszyku.

## Kroki
1. Otwórz https://www.saucedemo.com/.
2. Zaloguj się jako `standard_user`, używając hasła `secret_sauce`.
3. Dodaj dowolny produkt do koszyka.
4. Otwórz koszyk i kliknij **Checkout**.
5. Pozostaw pole **First Name** puste.
6. Wpisz dowolne niepuste wartości w pola **Last Name** i **Zip/Postal Code**.
7. Kliknij **Continue**.
8. Odczytaj komunikat walidacyjny.

## Oczekiwany rezultat
Formularz nie przechodzi do następnego kroku i wyświetla komunikat informujący, że pole First Name jest wymagane.

## Rzeczywisty rezultat
Nie wykonano.

## Status
NOT RUN
