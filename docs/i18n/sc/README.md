[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edizione chinesa megiorada (Ctrl+Space toggle)

Su client source patch prus Windows supervisor/autostart scripts pro HaujetZhao/CapsWriter-Offline v2.6. S'istrutzat su hold-CapsLock-to-talk cun una custrinta Ctrl+Space, e corret fallimentos de reboot, finestras de console, signos mancantes e protzessos non recuperados.

## Caraterìsticas

- Ctrl+Space press-to-toggle cun modificatore reale+key matching; tenende sa tzilia no annullat, e Space plain est non afetadu
- S'arresonu de su cumintzu/s'arrègu sintetizadu generadu in còdighe (non bi sunt bisòngios acessos); non si inserit silèntzia cun puntura sola
- Su motore predefinidu est istadu cambiadu a SenseVoice (più veloce e prus pretzisu in su CPU, punctuatzione integrada); modellos e protòcolu non tocados
- Su supervisore verificat cada 4 segundos: sa salude de s'arbre de protzessos, BrokenPipe, portu 6016, istadu de cunnessone e torrat a cumintzare sa parte difitzile
- In pitzinnos cumintzadu cun CREATE_NO_WINDOW (nessun'a finestreddos de console pretzisos); cumintzu ocannu VBS e automàticu cumintzu opzionale

## Comintzu de s'isperimentu

Recomandadu: scaricare su [pagnu cumpletu cun modellu, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraire dae fora de sa unidade de sistema e esecutare `启动语音输入.bat`.
Presione **Ctrl+Space** in cale si siat campu de intrada pro cumintzare a registrare, e poi pressione una borta prus pro inserire su testu.
Patch manuale: estrai su client.zip / server.zip ufitziale e su modellu SenseVoice, esecutare `git apply patch.diff` in sa raíz (o copiare `overlay/`), a pustis copiare ZTF2Z in sa radixa de installazione.
Cùstigu de modellu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows cun su client/server ufitziale v2.6 prus modellu SenseVoice-Small-ONNX (~414 MB, iscarrigadu dae sas versiones upstream, non inclùidu in custu).

## Notas

- Modellos e esecutàbiles non sunt in custu repo ⁇ solu patches de fonte e script (cantas decenas de KB).
- Sas atualitzatziones a su passu de artziamentu iscrient in subra sos cambiamentos de sovratzione e rechen retzessu; Ctrl+Space est riservadu, remapare in curtzeddos `config_client.py` (pro esèmpiu F9, Alt+Q).

## Licèntzia e creditos

A su prus de HaujetZhao/CapsWriter-Offline est MIT; sos patches e is script in custu casu sunt fintzas MIT ⁇ bìdere README.md.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

