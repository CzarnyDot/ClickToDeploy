# ClickToDeploy

**Masz klucz do Office? Wklej go i sprawdź, którą edycję zainstalować.**

ClickToDeploy to przenośna aplikacja dla Windows 10 i 11. Rozpoznaje edycję Office na podstawie klucza, porównuje ją z pakietami na komputerze i pokazuje plan instalacji. W tym samym oknie sprawdzisz licencje, naprawisz Office lub usuniesz pozostałości po starej instalacji.

**[Pobierz ClickToDeploy.exe](https://github.com/CzarnyDot/ClickToDeploy/releases/latest/download/ClickToDeploy.exe)** · [Historia wydań](https://github.com/CzarnyDot/ClickToDeploy/releases) · [Obejrzyj film po polsku (40 s)](docs/ClickToDeploy-GitHub.mp4)

[![Plan instalacji Office LTSC Standard 2024 po wklejeniu przykładowego klucza](docs/ClickToDeploy.jpg)](docs/ClickToDeploy-GitHub.mp4)

## Od klucza do instalacji

1. **Wpisz lub wklej klucz** w polu **Mam klucz produktu** na górze zakładki **Szybka instalacja**. Program zamieni litery na wielkie i doda myślniki co pięć znaków. Możesz też wkleić fragment wiadomości zawierający klucz. Aplikacja wyodrębni go z tekstu.
2. **Sprawdź plan.** Zobaczysz rozpoznaną edycję, typ licencji, architekturę, język i przewidywane kroki aktywacji. Jeśli odpowiednia edycja jest już zainstalowana, kreator może zastosować klucz bez ponownego pobierania Office.
3. **Zapisz otwarte dokumenty i uruchom operację.** Kreator może zamknąć aplikacje Office. Jeśli musi usunąć niezgodny pakiet, poprosi o osobne potwierdzenie. Przy części kluczy detalicznych wskaże, jak przypisać zakup do konta Microsoft.

> Rozpoznawanie obsługiwanych kluczy działa offline. Pomaga wykryć literówki, ale nie potwierdza ważności licencji ani liczby dostępnych aktywacji. Wynik rozpoznania i status licencji w filmie są przykładowe.

## Pozostałe funkcje

| Zadanie | Jak pomoże ClickToDeploy |
| --- | --- |
| Instalacja bez podawania klucza na start | Wybierz kafelek Office LTSC, Home, Home & Business lub Microsoft 365 Apps for business. Ustaw język, architekturę i skróty. |
| Konfiguracja wdrożenia | W zakładce **Zaawansowane** dobierz Office, Visio lub Project, kanał aktualizacji i aplikacje. Sprawdź podgląd `configuration.xml` na żywo, zaimportuj plik lub zapisz go na później. |
| Zarządzanie licencjami | Sprawdź stan aktywacji MAK, KMS i Retail oraz licencje subskrypcyjne Microsoft 365. Dodaj lub usuń klucz, uruchom aktywację albo skopiuj raport z zamaskowanymi kluczami. |
| Naprawa i usuwanie Office | Uruchom szybką naprawę lub dostępną dla danej edycji naprawę online. Odinstaluj pakiety Click-to-Run i MSI. Przed głębokim czyszczeniem sprawdź zakres zmian. Program tworzy kopię zapasową rejestru. |
| Aktualizacje programu | Przy starcie aplikacja sprawdza dostępność wydania na GitHubie. Po wybraniu aktualizacji weryfikuje podpis pobranego pliku przed podmianą. |

## Co zmieniło się w wersji 0.1.4

- W pasku bocznym wybierzesz język polski lub angielski oraz motyw jasny, ciemny albo zgodny z Windows.
- Po nieudanej aktywacji program wyjaśnia typowe przyczyny błędu i podpowiada dalsze kroki.
- Kontrola przed instalacją wykrywa więcej konfliktów z Visio, Project i aplikacjami Volume.
- Podczas operacji program pokazuje bieżący etap i blokuje pozostałe działania. **Rozpoczętej operacji nie można anulować z poziomu aplikacji.**
- Dla Office 2016 Volume wyłączono naprawę online ze względu na ryzyko usunięcia pakietu. Nadal można skorzystać z szybkiej naprawy.

## Pierwsze uruchomienie

Potrzebujesz 64-bitowego Windows 10 lub 11, uprawnień administratora oraz [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Pobieranie pakietów Office i aktywacja online wymagają internetu.

Pobierz plik z [oficjalnego wydania](https://github.com/CzarnyDot/ClickToDeploy/releases/latest), sprawdź go i uruchom. ClickToDeploy działa bez instalatora. Windows poprosi o uprawnienia administratora.

### Sprawdzenie pliku (opcjonalnie)

Suma SHA-256 każdej wersji jest w opisie wydania. W PowerShell:

```powershell
Get-FileHash .\ClickToDeploy.exe -Algorithm SHA256
```

Każde wydanie ma też podpis [minisign](https://jedisct1.github.io/minisign/) (`ClickToDeploy.exe.minisig`).
Klucz publiczny:

```
RWQPQvz0FbRkblbct+JW0kEhEkGwKyZFd2O0HbQLjDZEMdfCpB87FS7l
```

```powershell
minisign -Vm ClickToDeploy.exe -P RWQPQvz0FbRkblbct+JW0kEhEkGwKyZFd2O0HbQLjDZEMdfCpB87FS7l
```

## Dane i licencje

Pliki robocze i dzienniki znajdziesz w `%ProgramData%\OfficeDeploy`. Program sprawdza podpis Microsoftu w pliku `setup.exe` narzędzia Office Deployment Tool. Przed dołączeniem zrzutu ekranu lub konfiguracji XML do zgłoszenia usuń pełny klucz produktu i dane konta.

ClickToDeploy wymaga własnej licencji Office lub Microsoft 365. Nie dostarcza kluczy i nie omija aktywacji. To niezależny projekt, niezwiązany z firmą Microsoft.

Repozytorium zawiera wydania programu. Błędy i propozycje możesz zgłaszać w [Issues](https://github.com/CzarnyDot/ClickToDeploy/issues).
