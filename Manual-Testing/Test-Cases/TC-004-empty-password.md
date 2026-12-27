# TC-004 – Logowanie bez podania hasła

**1. ID testu:** TC-004

**2. Nazwa testu:** Próba logowania bez podania hasła.

**3. Moduł:** System logowania.

**4. Cel testu:**
Sprawdzenie, czy aplikacja blokuje próbę logowania, gdy użytkownik nie poda hasła.

**5. Środowisko testowe:**
- Aplikacja: SauceDemo
- Adres URL: https://www.saucedemo.com/
- System operacyjny: Android
- Urządzenie: Smartfon
- Przeglądarka: Google Chrome
- Rodzaj testowania: Manual Testing

**6. Warunki wstępne:**
- Użytkownik znajduje się na stronie logowania.
- Strona została poprawnie załadowana.
- Pola loginu i hasła są widoczne.

**7. Dane testowe:**
- Login: standard_user
- Hasło: puste

**8. Kroki testowe:**
1. Otworzyć stronę SauceDemo.
2. Wprowadzić prawidłowy login standard_user.
3. Pozostawić pole hasła puste.
4. Kliknąć przycisk „Login”.
5. Sprawdzić reakcję aplikacji.

**9. Oczekiwany rezultat:**
Aplikacja powinna zablokować próbę logowania i wyświetlić komunikat informujący o konieczności podania hasła.

**10. Rzeczywisty rezultat:**
Aplikacja nie pozwoliła na zalogowanie. Użytkownik pozostał na stronie logowania.

**11. Status testu:** PASS

**12. Priorytet:** High

**13. Podsumowanie:**
Test zakończony powodzeniem. Aplikacja blokuje próbę logowania bez podania hasła.
