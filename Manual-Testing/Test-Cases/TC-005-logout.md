# TC-005 – Wylogowanie użytkownika

- **ID:** TC-005
- **Moduł:** Nawigacja / sesja użytkownika
- **Typ:** Funkcjonalny, pozytywny
- **Priorytet:** Medium
- **Status wykonania:** NOT RUN

## Cel
Sprawdzenie, czy zalogowany użytkownik może poprawnie zakończyć sesję.

## Warunki wstępne
- Użytkownik jest zalogowany jako `standard_user`.
- Wyświetla się strona produktów.

## Dane testowe
- Login: `standard_user`
- Hasło: `secret_sauce`

## Kroki
1. Otwórz https://www.saucedemo.com/.
2. Zaloguj się prawidłowymi danymi.
3. Otwórz menu nawigacyjne.
4. Wybierz opcję **Logout**.

## Oczekiwany rezultat
Użytkownik zostaje wylogowany i widzi stronę logowania. Dostęp do chronionej części aplikacji wymaga ponownego zalogowania.

## Rzeczywisty rezultat
Nie wykonano.

## Status
NOT RUN
