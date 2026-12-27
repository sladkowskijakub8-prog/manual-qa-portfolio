# TC-002 – Logowanie z nieprawidłowym hasłem

**1. ID testu:** TC-002

**2. Nazwa testu:** Próba logowania przy użyciu nieprawidłowego hasła.

**3. Moduł:** System logowania.

**4. Cel testu:**
Sprawdzenie, czy aplikacja blokuje dostęp do konta w przypadku podania nieprawidłowego hasła.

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

**7. Dane testowe:**
- Login: standard_user
- Hasło: wrongpassword

**8. Kroki testowe:**
1. Otworzyć stronę SauceDemo.
2. Wprowadzić login standard_user.
3. Wprowadzić nieprawidłowe hasło wrongpassword.
4. Kliknąć przycisk „Login”.
5. Sprawdzić reakcję aplikacji.

**9. Oczekiwany rezultat:**
Aplikacja powinna odmówić dostępu do konta i wyświetlić komunikat informujący o nieprawidłowych danych logowania.

**10. Rzeczywisty rezultat:**
Aplikacja odrzuciła próbę logowania. Użytkownik nie został zalogowany i pozostał na stronie logowania.

**11. Status testu:** PASS

**12. Priorytet:** High

**13. Podsumowanie:**
Test zakończony powodzeniem. Aplikacja prawidłowo odrzuca próbę logowania przy użyciu nieprawidłowego hasła i nie umożliwia dostępu do konta.
