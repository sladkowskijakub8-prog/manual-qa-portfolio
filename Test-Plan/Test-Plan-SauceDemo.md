# Test Plan – SauceDemo Login

## 1. Cel
Celem testów jest sprawdzenie podstawowej funkcjonalności logowania w demonstracyjnej aplikacji SauceDemo.

## 2. Zakres testów
W zakresie:
- logowanie prawidłowymi danymi,
- logowanie nieprawidłowym hasłem,
- próba logowania z pustym loginem,
- próba logowania z pustym hasłem,
- weryfikacja komunikatów i zachowania formularza.

Poza zakresem: testy wydajnościowe, obciążeniowe, bezpieczeństwa, API oraz szerokie testy kompatybilności.

## 3. Środowisko
- Aplikacja: https://www.saucedemo.com/
- Przeglądarka: Google Chrome
- Urządzenie / system: wpisz faktycznie używane urządzenie i system przed wykonaniem testów.

## 4. Dane testowe
- Poprawny użytkownik: standard_user
- Poprawne hasło: secret_sauce
- Nieprawidłowe hasło: wrongpassword
- Puste wartości: zgodnie z danym przypadkiem testowym.

Są to dane demonstracyjne przeznaczone do ćwiczeń.

## 5. Podejście testowe
Testy manualne wykonuj krok po kroku zgodnie z przypadkami w katalogu `Manual-Testing/Test-Cases`. Porównaj wynik rzeczywisty z oczekiwanym. Każdą niezgodność udokumentuj jako defekt.

## 6. Kryteria rozpoczęcia
- Strona jest dostępna.
- Tester ma przeglądarkę i dostęp do Internetu.
- Przypadki testowe i dane testowe są przygotowane.

## 7. Kryteria zakończenia
- Każdy zaplanowany przypadek ma uzupełniony status.
- Wyniki rzeczywiste są zapisane.
- Wykryte defekty mają osobne zgłoszenia.
- Niewykonane testy są oznaczone jako NOT RUN.

## 8. Ryzyka
- Niedostępność aplikacji demonstracyjnej.
- Zmiany w interfejsie aplikacji.
- Różnice wynikające z urządzenia lub przeglądarki.

## 9. Rezultaty
- Uzupełniony rejestr wykonania testów.
- Przypadki testowe z wynikami.
- Zgłoszenia defektów, jeśli zostaną wykryte.
