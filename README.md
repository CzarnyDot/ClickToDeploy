<div align="center">



https://github.com/user-attachments/assets/724b31fe-7239-47f0-bc27-0366afa15cab



# ClickToDeploy

**Instalacja Microsoft Office jednym kliknięciem, porządek z licencjami i czysta deinstalacja.**
Jeden przenośny plik `.exe` dla Windows 10 i 11, bez instalatora.

[![Najnowsza wersja](https://img.shields.io/github/v/release/CzarnyDot/ClickToDeploy?label=wersja&color=2563eb)](https://github.com/CzarnyDot/ClickToDeploy/releases/latest)
[![Pobrania](https://img.shields.io/github/downloads/CzarnyDot/ClickToDeploy/total?label=pobrania&color=16a34a)](https://github.com/CzarnyDot/ClickToDeploy/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)

### [⬇ Pobierz ClickToDeploy.exe](https://github.com/CzarnyDot/ClickToDeploy/releases/latest/download/ClickToDeploy.exe)

<img src="docs/szybka-instalacja.png" alt="Ekran Szybkiej instalacji" width="860">

</div>

## Co dostajesz

|   |   |
|---|---|
| 🪄 **Mam klucz produktu** | Wklejasz klucz, a program sam rozpoznaje edycję Office, w razie potrzeby usuwa niezgodny Office, instaluje właściwą edycję, osadza klucz, tworzy skróty i aktywuje Office. Przed startem pokazuje cały plan. |
| ⚡ **Szybka instalacja** | Kafelki najpopularniejszych wersji Office: LTSC 2024 Standard i Professional Plus, Home 2024, Home & Business 2024, LTSC 2021, Microsoft 365 Apps for business. Wybierasz, klikasz „Zainstaluj”, resztę robi program: z postępem pobierania w procentach i skrótami Word, Excel i PowerPoint na pulpicie. |
| 🧩 **Konfigurator zaawansowany** | Pełny katalog produktów (Office, Visio, Project, Microsoft 365) z datami końca wsparcia, kanały aktualizacji, język, architektura, podgląd `configuration.xml` na żywo, import i eksport XML. |
| 🔑 **Licencje i klucze** | Instalacja i usuwanie kluczy, aktywacja online, rozpoznawanie edycji Office po samym kluczu (offline), podgląd licencji subskrypcyjnych Microsoft 365. |
| 🧹 **Naprawa, deinstalacja i czyszczenie** | Szybka i online naprawa Office, zwykła deinstalacja Click-to-Run i starszych wersji MSI, a gdy to nie wystarczy, głębokie czyszczenie pozostałości z kopią zapasową rejestru. Do tego usuwanie dołączanych do Windows aplikacji ze Sklepu, które dublują Office. |
| 🔄 **Automatyczne aktualizacje** | Program sam informuje o nowej wersji i aktualizuje się jednym kliknięciem, zawsze po sprawdzeniu podpisu. |

## Jak to wygląda

### Mam klucz produktu

Pole na samej górze Szybkiej instalacji. Wklej klucz, a program sprawdzi go bez internetu (edycja,
typ licencji, literówki) i porówna z tym, co jest na komputerze. Pod polem od razu widać plan: co
zostanie usunięte, co zainstalowane, w jakiej architekturze i języku oraz czy będzie aktywacja.
Jeśli ta edycja już jest, program tylko osadzi klucz i aktywuje Office. Przy kluczu z pudełka
(Home, Home & Business, Microsoft 365 Personal lub Family) podpowiada przypisanie go do konta
Microsoft. Otwarte aplikacje Office zostaną zamknięte, więc program uprzedza o nich przed startem.

### Bezpieczna instalacja

Przed każdą instalacją program pokazuje, co dokładnie zrobi: produkty, kanał, język, ostrzeżenia
(np. o usuwaniu starszych wersji MSI) i konflikty z tym, co już jest na komputerze. Nic nie startuje
bez Twojej zgody. W trakcie widać postęp pobierania w procentach, także na ikonie na pasku zadań,
a koniec każdej dłuższej operacji program sygnalizuje dźwiękiem.

<img src="docs/okno-kontroli.png" alt="Okno kontroli przed instalacją" width="860">

### Konfigurator dla wymagających

Zaznacz dowolne produkty, ustaw kanał i język, a program na bieżąco buduje plik konfiguracji
Office Deployment Tool i pilnuje jego poprawności. Gotowy XML możesz też wczytać albo zapisać.

<img src="docs/zaawansowane.png" alt="Katalog produktów w konfiguratorze" width="860">

<img src="docs/zaawansowane-xml.png" alt="Podgląd configuration.xml" width="860">

### Licencje pod kontrolą

Wpisz klucz, a ClickToDeploy powie, do jakiej edycji Office należy, czy nie ma literówki i jakiego
jest typu (Retail, MAK, KMS). Jednym przyciskiem zainstalujesz pasującą wersję. Klucze w logach
i raportach są zawsze maskowane.

<img src="docs/licencje.png" alt="Rozpoznawanie klucza produktu" width="860">

### Czysta deinstalacja

Najpierw standardowa deinstalacja. Jeśli Office zostawił po sobie ślady albo instalacja została
przerwana, głębokie czyszczenie usuwa pozostałości Click-to-Run, klucze rejestru i tokeny licencji.
**Twoje pliki (`.docx`, `.xlsx`, `.pst` i inne) nigdy nie są usuwane.**

Gdy Office działa, ale coś w nim szwankuje, wystarczy naprawa: szybka (bez internetu, kilka minut)
albo online (Office pobierany od nowa, kilka GB, nie da się jej przerwać).

Osobna lista pokazuje aplikacje ze Sklepu dołączane do Windows, które dublują Office albo reklamują
subskrypcję (Microsoft 365, nowy Outlook, Copilot, OneNote dla Windows 10, Microsoft Teams). Wybrane
usuniesz dla wszystkich kont i z obrazu systemu. Microsoft Teams jest domyślnie niezaznaczony, bo ten
sam pakiet to także Teams służbowy i szkolny.

<img src="docs/deinstalacja.png" alt="Deinstalacja i czyszczenie" width="860">

### Aktualizacje jednym kliknięciem

<img src="docs/aktualizacja.png" alt="Pasek dostępnej aktualizacji" width="860">

Przy starcie program sprawdza, czy jest nowsza wersja. Pobrany plik musi mieć prawidłowy podpis
cyfrowy, inaczej aktualizacja jest odrzucana. Jeśli nowa wersja nie wystartuje, program sam wraca
do poprzedniej.

## Wymagania

* Windows 10 lub 11, 64 bit.
* Konto z uprawnieniami administratora (program poprosi o nie przy starcie).
* Microsoft Edge WebView2 Runtime: jest w każdym aktualnym Windows 10 i 11. Na systemach bez
  Edge (np. Windows 10 LTSC) zainstaluj go ze
  [strony Microsoftu](https://developer.microsoft.com/microsoft-edge/webview2/).
* Internet przy instalacji Office: pakiety pobierane są prosto z serwerów Microsoftu.

## Pierwsze uruchomienie

1. Pobierz [`ClickToDeploy.exe`](https://github.com/CzarnyDot/ClickToDeploy/releases/latest/download/ClickToDeploy.exe)
   i uruchom. Instalacja nie jest potrzebna.
2. Plik nie ma jeszcze podpisu Authenticode, więc Windows może pokazać okno
   „System Windows ochronił ten komputer”. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**.
3. Potwierdź monit kontroli konta użytkownika (UAC).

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

## Prywatność i bezpieczeństwo

* Program nie wysyła żadnych danych. Łączy się tylko z serwerami Microsoftu (pobieranie Office,
  aktywacja, strona przypisania klucza do konta, gdy sam ją otworzysz) i z tym repozytorium
  (sprawdzenie nowej wersji). Skrypty wbudowane są w tej wersji wyłączone.
* Każdy pobrany `setup.exe` jest sprawdzany: musi mieć ważny podpis Microsoft Corporation.
* Pliki robocze i logi trafiają do `%ProgramData%\OfficeDeploy`, dostępnego tylko dla administratorów.
* Przed czyszczeniem rejestru powstaje kopia zapasowa.

## Ważne

* ClickToDeploy **nie zawiera i nie udostępnia licencji** ani narzędzi do obchodzenia aktywacji.
  Do korzystania z Office potrzebujesz własnej licencji (klucz, serwer KMS w firmie albo
  subskrypcja Microsoft 365).
* To niezależny projekt, niezwiązany z firmą Microsoft. Microsoft, Office i Microsoft 365 są
  znakami towarowymi Microsoft Corporation.
* To repozytorium zawiera tylko wydania programu. Błędy i propozycje zgłaszaj w
  [Issues](https://github.com/CzarnyDot/ClickToDeploy/issues).
