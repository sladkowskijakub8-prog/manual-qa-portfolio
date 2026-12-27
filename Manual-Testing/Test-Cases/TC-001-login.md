# TC-001 – Logowanie do strony

**1. ID testu:** TC-001

**2. Nazwa testu:** Logowanie do aplikacji przy użyciu prawidłowych danych.

**3. Moduł:** System logowania.

**4. Cel testu:**
Sprawdzenie, czy użytkownik może poprawnie zalogować się do aplikacji przy użyciu prawidłowego loginu i hasła.

**5. Środowisko testowe:**
- Aplikacja: SauceDemo
- Adres URL: https://www.saucedemo.com/
- System operacyjny: Android
- Urządzenie: Smartfon
- Przeglądarka: Google Chrome
- Rodzaj testowania: Manual Testing

**6. Warunki wstępne:**
- Użytkownik ma dostęp do strony internetowej.
- Strona logowania została poprawnie załadowana.
- Użytkownik posiada prawidłowe dane logowania.

**7. Dane testowe:**
- Login: standard_user
- Hasło: secret_sauce

**8. Kroki testowe:**
1. Otworzyć stronę https://www.saucedemo.com/.
2. Wprowadzić prawidłowy login.
3. Wprowadzić prawidłowe hasło.
4. Kliknąć przycisk „Login”.
5. Sprawdzić, czy użytkownik został przekierowany na stronę produktów.

**9. Oczekiwany rezultat:**
Użytkownik powinien zostać poprawnie zalogowany i przekierowany na stronę zawierającą listę produktów.

**10. Rzeczywisty rezultat:**
Użytkownik został poprawnie zalogowany. Po kliknięciu przycisku „Login” wyświetliła się lista produktów.

**11. Status testu:** PASS

**12. Priorytet:** High

**13. Podsumowanie:**
Test zakończony powodzeniem. Funkcja logowania działa zgodnie z oczekiwaniami dla prawidłowych danych logowania.
