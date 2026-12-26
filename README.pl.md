[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · **Polski** · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](README.md)

