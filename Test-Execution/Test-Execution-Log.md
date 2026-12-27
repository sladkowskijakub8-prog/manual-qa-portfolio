# Test Execution Log – SauceDemo

## Informacje
- **Projekt:** SauceDemo
- **Tester:** Jakub Sładkowski
- **Data wykonania:** nie została zapisana w pierwotnych notatkach
- **Środowisko TC-001–TC-004:** Android / smartfon / Google Chrome (dokładne wersje nieudokumentowane)

## Wyniki

| Test ID | Scenariusz | Status | Uwagi |
|---|---|---|---|
| [TC-001](../Manual-Testing/Test-Cases/TC-001-login.md) | Logowanie prawidłowymi danymi | PASS | W zapisanym wyniku wyświetliła się lista produktów. |
| [TC-002](../Manual-Testing/Test-Cases/TC-002-invalid-password.md) | Logowanie nieprawidłowym hasłem | PASS | W zapisanym wyniku logowanie zostało odrzucone. |
| [TC-003](../Manual-Testing/Test-Cases/TC-003-empty-username.md) | Logowanie bez loginu | PASS* | Zapisano brak możliwości zalogowania; dokładny tekst komunikatu nie został zanotowany. |
| [TC-004](../Manual-Testing/Test-Cases/TC-004-empty-password.md) | Logowanie bez hasła | PASS* | Zapisano brak możliwości zalogowania; dokładny tekst komunikatu nie został zanotowany. |
| [TC-005](../Manual-Testing/Test-Cases/TC-005-logout.md) | Wylogowanie | PASS | Tester potwierdził, że wylogowanie zadziałało. |
| [TC-006](../Manual-Testing/Test-Cases/TC-006-add-to-cart.md) | Dodanie produktu do koszyka | PASS | Sauce Labs Backpack widoczny w koszyku, licznik = 1, cena $29.99; potwierdzono zrzutem ekranu. |
| [TC-007](../Manual-Testing/Test-Cases/TC-007-remove-from-cart.md) | Usunięcie produktu z koszyka | PASS | Tester potwierdził pomyślne usunięcie produktu z koszyka. |
| [TC-008](../Manual-Testing/Test-Cases/TC-008-product-sorting.md) | Sortowanie produktów po cenie | PASS | Tester potwierdził prawidłowe sortowanie według ceny rosnąco. |

## Podsumowanie
- PASS: 8
- FAIL: 0
- BLOCKED: 0
- NOT RUN: 0

\* Dla TC-003 i TC-004 wynik potwierdza zablokowanie logowania, ale nie zawiera dokładnej treści komunikatu. Przy kolejnym uruchomieniu warto zapisać komunikat dosłownie i dołączyć zrzut ekranu.

## Defekty
W repozytorium nie ma jeszcze potwierdzonych zgłoszeń. Zobacz [Bug Log](../Bug-Reports/BUG-LOG.md).

## Definicje statusów
- **PASS** – wynik rzeczywisty spełnia kryteria oczekiwane.
- **FAIL** – wynik rzeczywisty różni się od oczekiwanego; utwórz zgłoszenie błędu.
- **BLOCKED** – testu nie można wykonać z powodu przeszkody.
- **NOT RUN** – test nie został jeszcze wykonany.

Nie oznaczaj testu jako PASS bez faktycznego wykonania i porównania wyniku.
