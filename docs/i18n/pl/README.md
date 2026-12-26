[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (przełącznik Ctrl+Space)

Łatka źródłowa klienta oraz skrypty nadzorca/autostartu dla Windows do HaujetZhao/CapsWriter-Offline v2.6. Zastępuje przytrzymywanie CapsLock przełącznikiem Ctrl+Space i naprawia błędy restartu, okna konsoli, brakujące sygnały oraz nieodtworzone procesy.

## Główne funkcje

- Przełączanie Ctrl+Space z rzeczywistym wykrywaniem modyfikator+klawisz; przytrzymanie nie anuluje, a zwykła spacja działa normalnie
- Syntetyzowane sygnały dźwiękowe startu/stopu generowane w kodzie (bez plików zasobów); nie wstawia ciszy z samymi znakami interpunkcyjnymi
- Domyślny silnik zmieniony na SenseVoice (szybszy i dokładniejszy na CPU, wbudowana interpunkcja); modele i protokół bez zmian
- Nadzorzec sprawdza co 4 s: kondycję drzewa procesów, BrokenPipe, port 6016, stan połączenia i restartuje uszkodzony element
- Procesy potomne uruchamiane z CREATE_NO_WINDOW (bez czarnych okien konsoli); ukryty autostart VBS i opcjonalny start z systemem

## Szybki start

Zalecane: pobierz [pełny pakiet z modelem, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), rozpakuj poza dyskiem systemowym i uruchom `启动语音输入.bat`.
W dowolnym polu tekstowym naciśnij **Ctrl+Space**, aby rozpocząć nagrywanie, i ponownie, aby wstawić tekst.
Ręczna łatka: rozpakuj oficjalne client.zip / server.zip v2.6 oraz model SenseVoice, uruchom `git apply patch.diff` w katalogu głównym (lub skopiuj `overlay/`), a następnie skopiuj `scripts/` do katalogu instalacji.
Ścieżka modelu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Wymagania systemowe

Windows z oficjalnym klientem/serwerem v2.6 oraz modelem SenseVoice-Small-ONNX (~414 MB, pobieranym z wydań upstream, nie dołączonym).

## Uwagi

- Modele i pliki wykonywalne nie znajdują się w tym repozytorium — wyłącznie łatki źródłowe i skrypty (kilka dziesiątek KB).
- Aktualizacje upstream nadpisują zmiany w overlay i wymagają ponownego łatkowania; Ctrl+Space jest zarezerwowany, zmień przypisanie w `config_client.py` (np. F9, Alt+Q).

## Licencja i autorstwo

Upstream HaujetZhao/CapsWriter-Offline to MIT; łatki i skrypty tutaj również MIT — zob. README.md.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)

