# PelletCAN dla Androida

Aplikacja do podglądu i sterowania kotłem pelletowym **Estyma igneoTouch** przez moduł **PelletCAN** (ESP32-C6 + MCP2515, most do magistrali CAN kotła). Ekrany i menu odtwarzają panel kotła, w nowoczesnym, szklanym wyglądzie.

| Pulpit | Kocioł | Ogrzewanie | Konfiguracja |
|---|---|---|---|
| ![Pulpit](img/pulpit.png) | ![Kocioł](img/kociol.png) | ![Ogrzewanie](img/ogrzewanie.png) | ![Konfiguracja](img/konfiguracja.png) |

Zrzuty pochodzą z trybu demo (dane przykładowe), nie z prawdziwego kotła.

## Możliwości

- Pulpit z kaflami: kocioł, ogrzewanie (obwody CO), ciepła woda, paliwo, bufor, solary.
- Ekrany szczegółowe kotła, palnika, obwodów, CWU, bufora i kaskady, z harmonogramem dnia.
- Listy nastaw z poziomami dostępu (PIN) jak w panelu; zapis do kotła dopiero po zatwierdzeniu w oknie.
- Alarmy z potwierdzaniem, statystyki, informacje o sieci i urządzeniu, test wyjść.
- Wyszukiwanie modułu w sieci i parowanie hasłem urządzenia. Aplikacja zapamiętuje token, nie hasło.
- Parametry, których Twój kocioł nie ma (zależy od wersji jego oprogramowania), są w aplikacji całkowicie ukryte.
- Sprawdzanie nowych wersji aplikacji i firmware modułu.
- Tryb demo bez kotła.

## Wymagania

- Android 8.0 (API 26) lub nowszy.
- Moduł PelletCAN w tej samej sieci Wi-Fi co telefon.

## Instalacja

1. Pobierz plik `.apk` z najnowszego wydania (zakładka **Releases**).
2. Zezwól na instalację z nieznanych źródeł dla przeglądarki lub menedżera plików, którego używasz.
3. Otwórz plik i zainstaluj.
4. W aplikacji: **Szukaj modułów** (system poprosi o uprawnienia do sieci lokalnej), wybierz moduł i sparuj go hasłem urządzenia.

Uwaga: kolejne wersje aktualizują się „na wierzch” tylko wtedy, gdy są podpisane tym samym kluczem co zainstalowana. Jeśli instalacja zgłosi konflikt podpisu, odinstaluj starą wersję i zainstaluj nową.

## Czego nie sprawdzono

Aplikację sprawdzono w emulatorze i w trybie demo oraz na wybranych telefonach. Nie na każdym urządzeniu i nie z każdą wersją firmware kotła. Jeśli coś wygląda inaczej niż na panelu, zgłoś to w [Issues](https://github.com/GieOeRZet/TeklaPelletDROIDv2/issues) z opisem telefonu, wersji aplikacji i zrzutem ekranu.

## Powiązane

- Firmware modułu: repozytorium [TeklaPelletCANv2_flash](https://github.com/GieOeRZet/TeklaPelletCANv2_flash).
- Integracja i karty Home Assistant: repozytorium [TeklaPelletHA_v2](https://github.com/GieOeRZet/TeklaPelletHA_v2).

Historia zmian: [CHANGELOG.md](CHANGELOG.md).
