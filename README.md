# PelletCAN dla Androida

Aplikacja do podglądu i sterowania kotłem pelletowym **Estyma igneoTouch** przez moduł **PelletCAN** (ESP32-C6 + MCP2515, most do magistrali CAN kotła). Ekrany i menu odtwarzają panel kotła, w nowoczesnym, szklanym wyglądzie.

| Pulpit | Kocioł | Ogrzewanie | Ciepła woda |
|---|---|---|---|
| ![Pulpit](img/pulpit.png) | ![Kocioł](img/kociol.png) | ![Ogrzewanie](img/ogrzewanie.png) | ![Ciepła woda](img/ciepla_woda.png) |

| Harmonogram | Tabele nastaw | Konfiguracja | Motyw jasny |
|---|---|---|---|
| ![Harmonogram](img/harmonogram.png) | ![Tabele nastaw](img/tabele_nastaw.png) | ![Konfiguracja](img/konfiguracja.png) | ![Motyw jasny](img/pulpit_jasny.png) |

Zrzuty pochodzą z trybu demo (dane przykładowe), nie z prawdziwego kotła.

## Możliwości

- Pulpit z kaflami: kocioł, ogrzewanie (obwody CO), ciepła woda, paliwo, bufor, solary.
- Ekrany szczegółowe kotła, palnika, obwodów, CWU, bufora i kaskady oraz harmonogramy (godziny × dni tygodnia).
- Listy nastaw z poziomami dostępu (PIN) jak w panelu; zapis do kotła dopiero po zatwierdzeniu w oknie.
- Alarmy z potwierdzaniem, statystyki, informacje o sieci i urządzeniu, test wyjść.
- Ustawianie zegara kotła z telefonu.
- Tabele nastaw kotłów Tekla i kalkulator czasu podawania (Menu → Narzędzia).
- Motyw jasny i ciemny; opcjonalna blokada aplikacji PIN-em, odciskiem palca lub twarzą.
- Pierwsza konfiguracja nowego modułu przez Bluetooth.
- Wyszukiwanie modułu w sieci i parowanie hasłem urządzenia. Aplikacja zapamiętuje token, nie hasło.
- Parametry, których Twój kocioł nie ma (zależy od wersji jego oprogramowania), są w aplikacji całkowicie ukryte.
- Aktualizacja aplikacji i firmware modułu z telefonu (moduł nie potrzebuje internetu; potrzebne jest hasło urządzenia).
- Tryb demo bez kotła.

## Wymagania

- Android 8.0 (API 26) lub nowszy.
- Moduł PelletCAN w tej samej sieci Wi-Fi co telefon.

## Instalacja

1. Pobierz plik `.apk` z najnowszego wydania (zakładka **Releases**).
2. Zezwól na instalację z nieznanych źródeł dla przeglądarki lub menedżera plików, którego używasz.
3. Otwórz plik i zainstaluj.
4. Uruchom aplikację (na telefonie nazywa się *TeklaPellet*; startuje w trybie demo) i otwórz *Menu → Narzędzia → Dodaj / przełącz moduł*:
   - **moduł jest już w sieci Wi-Fi:** wybierz go z listy „Wykryj moduł w sieci” i sparuj hasłem urządzenia,
   - **nowy moduł:** w karcie „Nowy moduł (Bluetooth)” wybierz **Szukaj modułów** i przejdź konfigurację Wi-Fi. Android 12 i nowszy zapyta o uprawnienie „Urządzenia w pobliżu”, starszy o lokalizację.

Uwaga: kolejne wersje aktualizują się „na wierzch” tylko wtedy, gdy są podpisane tym samym kluczem co zainstalowana. Jeśli instalacja zgłosi konflikt podpisu, odinstaluj starą wersję i zainstaluj nową.

## Czego nie sprawdzono

Zmiana nastaw i ustawienie zegara są potwierdzone na prawdziwym kotle. **Niepotwierdzone na kotle:** test wyjść, ręczne podanie paliwa i potwierdzanie alarmów (wymaga modułu 0.5.53 lub nowszego). Pierwszą próbę tych funkcji zrób przy kotle.

Aplikacji nie sprawdzono na każdym telefonie ani z każdą wersją firmware kotła. Jeśli coś wygląda inaczej niż na panelu, zgłoś to w [Issues](https://github.com/GieOeRZet/TeklaPelletDROIDv2/issues) z opisem telefonu, wersji aplikacji i zrzutem ekranu.

## Powiązane

- Firmware modułu: repozytorium [TeklaPelletCANv2_flash](https://github.com/GieOeRZet/TeklaPelletCANv2_flash).
- Integracja i karty Home Assistant: repozytorium [TeklaPelletHA_v2](https://github.com/GieOeRZet/TeklaPelletHA_v2).
- Pełna instrukcja aplikacji: [04_ANDROID.md](https://github.com/GieOeRZet/TeklaPelletCANv2/blob/main/docs/dokumentacja/04_ANDROID.md).

Historia zmian: [CHANGELOG.md](CHANGELOG.md).
