[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Sigar Sinanci da Ingantacciya (maɓallin Ctrl+Space)

Faci na lambar abokin ciniki tare da rubutun sa ido/farawa ta atomatik na Windows don HaujetZhao/CapsWriter-Offline v2.6. Yana maye gurbin riƙe CapsLock don magana da maɓallin Ctrl+Space, kuma yana gyara gazawar sake farawa, tagogin console, rashin alamomi da matakai da ba a dawo da su ba.

## Manyan Siffofi

- Ctrl+Space don canzawa tare da daidaita maɓalli na modifier+maɓalli na gaskiya; riƙe maɓalli bai soke ba, kuma Space na yau da kullun bai shafa ba
- Alamomin sauti na fara/tsayawa da lambar ta ƙirƙira (babu fayilolin albarkatun da ake buƙata); ba a saka shiru mai alamar rubutu kaɗai ba
- An canza injin da aka saba zuwa SenseVoice (yana da sauri kuma madaidaici a CPU, tare da alamomin rubutu); ba a canza samfurin ko yarjejeniya ba
- Mai sa ido yana dubawa kowace 4 s: lafiyar bishiyar matakai, BrokenPipe, tashar 6016, yanayin haɗi, kuma yana sake farawa ɓangaren da ya gaza
- Ana ƙaddamar da matakai na yara da CREATE_NO_WINDOW (babu baƙaƙen tagogin console); farawa VBS mai ɓoye da farawa ta atomatik na zaɓi

## Fara Da Sauri

An ba da shawara: sauke [cikakken kunshin tare da samfurin, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), cire a wajen faifan tsarin sannan gudanar da `启动语音输入.bat`.
Danna **Ctrl+Space** a kowane filin shigarwa don fara rikodi, sannan danna kuma don saka rubutu.
Faci na hannu: cire client.zip / server.zip na hukuma v2.6 da samfurin SenseVoice, gudanar da `git apply patch.diff` a tushe (ko kwafi `overlay/`), sannan kwafi `scripts/` zuwa tushen shigarwa.
Hanyar samfurin: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Abubuwan Da Ake Bukata

Windows tare da abokin ciniki/server na hukuma v2.6 da samfurin SenseVoice-Small-ONNX (~414 MB, ana saukewa daga fitowar asali, ba a haɗa shi nan ba).

## Bayanan Kula

- Samfura da fayilolin aiwatarwa ba su cikin wannan repo — faci da rubutun tushe kaɗai (daruruwan KB).
- Haɓaka asali yana share canje-canjen overlay kuma yana buƙatar sake faci; an keɓe Ctrl+Space, canza shi a gajerun hanyoyin `config_client.py` (misali F9, Alt+Q).

## Lasisi da Godiya

Asalin HaujetZhao/CapsWriter-Offline MIT ne; faci da rubutun nan ma MIT ne — duba README.md.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](../../../README.md)

