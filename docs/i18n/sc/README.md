[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch de orìgine cliente prus iscriptas de supervisione/autostart de Windows pro HaujetZhao/CapsWriter-Offline v2.6. Replasat hold-CapsLock-to-talk cun una tastiera Ctrl+Space, e curret sos fallimentos de rilanciu, ventanas de console, indicos mancantes e protzessos no recuperados.

## Caraterìsticas

- Ctrl+Space press-to-toggle with real modifier+key matching; mantènnere sa tecla non si cancellat, e su pranu de ispaziu no est afetadu
- Is signales àudio de incumentzu/arrestu sintetizados generados in còdighe (no bi cheret ativos); su silèntziu chi si podet usare petzi pro puntuazione non est insertadu
- Motore predefinidu cambiadu a SenseVoice (prus lestru e prus pretzisu in sa CPU, puntuazione integrada); modellos e protocolu no tocados
- Su sorvegliante controllat ogni 4 s: salude de s'àrbore de su protzessu, BrokenPipe, porta 6016, istadu de connessione e torrat a incumentzare sa parte fallida
- Sos pipios sunt aviados cun CREATE_NO_WINDOW (no b'at bentanas de console nieddas); VBS cuadu e auto-avantzu de incaminamentu opzionale

## Comintzu de s'isperimentu

Recomandat: iscarrigare su [bundle cumpletu cun modellu, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estràere dae s'impitadore de sistema e esecutare `启动语音输入.bat`.
Premere **Ctrl+Space** in cale si siat campu de intrada pro cumintzare a registrare, e a pustis torrare a imprime·lu pro insertare su testu.
Patch manuale: estrai su client.zip / server.zip ufitziale e su modellu SenseVoice, esecutare i `git apply patch.diff` n sa raíz (o copiare ), a p `overlay/` ustis copiare ZTF2Z `scripts/` in sa radixa de installazione.
Modellu de ruta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows cun client/server v2.6 ufitziale prus modellu SenseVoice-Small-ONNX (~414 MB, iscarrigadu dae sas versiones upstream, non inclùdidas inoghe).

## Notas

- Sos modellos e sos esecutibles non sunt in custu repositoriu solu sas curas de orìgine e iscriptos (unas chidas de KB).
- Sas modìficas a monte annuntziant sos cambiamentos de superpètzia e rechedent unu parche nou; Ctrl+Space est riservadu, mudende·lu in sas trastos curtzos `config_client.py` (pro esèmpiu F9, Alt+Q).

## Licèntzia e creditos

Upstream HaujetZhao/CapsWriter-Offline est MIT; is patch e is scripts aici funt puru MIT bidda README.md.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

