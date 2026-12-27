# Test Plan – SauceDemo Web Application

## 1. Cel
Celem projektu jest praktyczne przećwiczenie testowania manualnego aplikacji webowej SauceDemo: logowania, listy produktów, koszyka i podstawowej nawigacji.

## 2. Aplikacja i zakres
- Aplikacja: https://www.saucedemo.com/
- Zakres: logowanie, walidacja danych, wylogowanie, dodawanie i usuwanie produktów z koszyka, sortowanie listy produktów.
- Poza zakresem: testy wydajnościowe, obciążeniowe, bezpieczeństwa, API oraz pełna macierz kompatybilności.

## 3. Przypadki testowe
| ID | Obszar | Scenariusz | Status |
|---|---|---|---|
| TC-001 | Login | Prawidłowe dane | PASS – wynik zapisany w przypadku |
| TC-002 | Login | Nieprawidłowe hasło | PASS – wynik zapisany w przypadku |
| TC-003 | Login | Pusty login | PASS – wynik zapisany w przypadku |
| TC-004 | Login | Puste hasło | PASS – wynik zapisany w przypadku |
| TC-005 | Sesja | Wylogowanie | NOT RUN |
| TC-006 | Koszyk | Dodanie produktu | NOT RUN |
| TC-007 | Koszyk | Usunięcie produktu | NOT RUN |
| TC-008 | Produkty | Sortowanie po cenie rosnąco | NOT RUN |

## 4. Środowisko testowe
Dla TC-001–TC-004 w dokumentacji zapisano Android i Google Chrome na smartfonie. Dokładny model urządzenia, wersja systemu i przeglądarki nie zostały zapisane. Dla kolejnych testów należy wpisać faktycznie używane środowisko.

## 5. Dane testowe
Dane demonstracyjne znajdują się w [Test Data](../Test-Data/Test-Data-SauceDemo.md). Podstawowe konto: `standard_user` / `secret_sauce`.

## 6. Podejście
Testy manualne wykonywane krok po kroku. Dla każdego przypadku należy porównać wynik rzeczywisty z oczekiwanym i zapisać status. Niezgodność należy opisać w osobnym zgłoszeniu błędu.

## 7. Kryteria rozpoczęcia
- Strona jest dostępna.
- Tester ma przeglądarkę i dostęp do Internetu.
- Dane i przypadki testowe są przygotowane.

## 8. Kryteria zakończenia
- Każdy przypadek ma status PASS, FAIL, BLOCKED lub NOT RUN.
- Wyniki rzeczywiste są zapisane.
- Każdy potwierdzony defekt ma zgłoszenie.
- Retesty są odnotowane.

## 9. Ryzyka i ograniczenia
- Aplikacja demonstracyjna może ulec zmianie lub być niedostępna.
- Zachowanie może różnić się zależnie od urządzenia i przeglądarki.
- Niepełne dane środowiskowe ograniczają możliwość odtworzenia testu przez inną osobę.

## 10. Artefakty
- Przypadki testowe: `Manual-Testing/Test-Cases/`
- Rejestr wykonania: [Test Execution Log](../Test-Execution/Test-Execution-Log.md)
- Szablon zgłoszenia: [Bug Report Template](../Bug-Reports/BUG-REPORT-TEMPLATE.md)
- Rejestr defektów: [Bug Log](../Bug-Reports/BUG-LOG.md)
