# Aura Hub

Aplikacja dla systemu Windows do konfiguracji klawiatury, myszki, tabletu i słuchawek w jednym miejscu. Interfejs w języku polskim i angielskim.

Repozytorium zawiera **instalatory i pliki aktualizacji**. [English version](#english)

## Instalacja
1. Pobierz plik `AuraHub_Setup_<wersja>.exe` z [najnowszego wydania](https://github.com/AuraHosting/aura-hub-releases/releases/latest).
2. Uruchom instalator. Windows może ostrzec o nieznanym wydawcy, ponieważ instalator nie ma płatnego podpisu cyfrowego.
3. Potwierdź zgodę administratora.

Obsługa tabletu wymaga środowiska Microsoft .NET 10; aplikacja może je pobrać i zainstalować.

## Aktualizacje
Aplikacja raz dziennie sprawdza, czy jest dostępna nowa wersja, i pokazuje w ustawieniach listę zmian z nowościami i naprawionymi błędami. Aktualizacja rozpoczyna się po zatwierdzeniu przez użytkownika. Pobrany plik jest weryfikowany na podstawie podpisanej listy aktualizacji. Automatyczne sprawdzanie można wyłączyć w ustawieniach.

## Obsługiwane urządzenia
| Rodzaj | Pełna obsługa | Ograniczona obsługa |
| --- | --- | --- |
| Klawiatury | AULA HERO 68 HE, Dark Project Onionite | SteelSeries Apex 3 (samo rozpoznanie) |
| Myszki | Dark Project Novus, Logitech G309 LIGHTSPEED | Rampage PROTE M5 i SteelSeries Rival 3 Gen 2 (zapis testowy), Logitech PRO X2 SUPERSTRIKE (tylko odczyt) |
| Słuchawki | Logitech G733 | |
| Tablety | modele rozpoznawane przez aplikację | |

Zapis testowy działa po włączeniu go przez użytkownika i nie został jeszcze potwierdzony na prawdziwym sprzęcie. Inne urządzenia można dodać do listy, ale aplikacja niczego do nich nie wysyła.

## Dane i odinstalowanie
Ustawienia, profile i kopie zapasowe są przechowywane w folderze `%LOCALAPPDATA%\Aura Hub`. Aplikację usuwa się z listy zainstalowanych aplikacji w Windows. Podczas odinstalowania można zachować ustawienia albo przenieść je do Kosza.

## Zgłoszenia
Błąd lub prośbę o obsługę urządzenia można zgłosić z aplikacji (ikona „?” na stronie głównej), która przygotowuje treść zgłoszenia, albo bezpośrednio w zakładce [Issues](https://github.com/AuraHosting/aura-hub-releases/issues).

---

## English
Aura Hub is a Windows app that configures a keyboard, mouse, tablet and headset in one place. The interface is available in Polish and English. This repository holds **installers and update files**.

### Installation
1. Download `AuraHub_Setup_<version>.exe` from the [latest release](https://github.com/AuraHosting/aura-hub-releases/releases/latest).
2. Run the installer. Windows may warn about an unknown publisher because the installer has no paid code-signing certificate.
3. Confirm the administrator prompt.

Tablet support requires Microsoft .NET 10; the app can download and install it.

### Updates
The app checks for a new version once a day and shows the list of changes in Settings, with new features and bug fixes. An update starts only after you confirm it. The downloaded file is verified against a signed update list. Automatic checking can be turned off in Settings.

### Supported devices
| Type | Full support | Limited support |
| --- | --- | --- |
| Keyboards | AULA HERO 68 HE, Dark Project Onionite | SteelSeries Apex 3 (recognition only) |
| Mice | Dark Project Novus, Logitech G309 LIGHTSPEED | Rampage PROTE M5 and SteelSeries Rival 3 Gen 2 (test writing), Logitech PRO X2 SUPERSTRIKE (read-only) |
| Headsets | Logitech G733 | |
| Tablets | models recognized by the app | |

Test writing works only after you turn it on and has not yet been confirmed on physical devices. Other devices can be added to the list, but the app sends nothing to them.

### Data and uninstalling
Settings, profiles and backups are stored in `%LOCALAPPDATA%\Aura Hub`. Remove the app from the list of installed apps in Windows. During removal you can keep the settings or move them to the Recycle Bin.

### Reporting
Report a problem or request device support from the app (the “?” icon on the home screen), which prepares the report, or directly in [Issues](https://github.com/AuraHosting/aura-hub-releases/issues).
