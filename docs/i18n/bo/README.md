[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle) རྒྱ་ཡིག་གི་ཡར་རྒྱས་ཐོན་པའི་དཔེ་དེབ་ཞིག

HaujetZhao/CapsWriter-Offline v2.6 ཡི་ཆེད་དུ་གློག་ཀླད་འཛིན་སྐྱོང་དང་གློ་བུར་འབྱེད་རྩོམ་ཡིག་གི་ཁ་ཕྱེམས། Ctrl+Space མཉམ་སྦྲེལ་གྱིས་ hold-CapsLock-to-talk ཀྱི་ཚབ་བྱས་པ་དང་། སླར་ཡང་འབྱེད་མ་ཐུབ་པའི་དཀའ་ངལ་དང་། console སྒེའུ་ཁུང་། འཚང་བའི་བརྡ་བྱང་། བསྐྱར་གསོ་མ་བྱས་པའི་བྱ་རིམ་རྣམས་ལེགས་བཅོས་བྱས།

## ཁྱད་ཆོས་

- Ctrl+Space བཏུབ་ནས་ལྡེ་སྒྲོམ་འདེམས་དགོས།
- སྒྲ་ལམ་གྱི་འགོ་འཛུགས་དང་མཚམས་འཇོག་བྱ་རྒྱུའི་བརྡ་རྟགས་དེ་ཡིག་འབྲུ་ནང་བཀོད་ཡོད། (དངོས་རིགས་དགོས་མཁོ་མེད།) ཆད་མཚམས་གཅིག་པུའི་ཁ་དོག་ནི་བཙུགས་མི་ཆོག
- སྔོན་སྒྲིག་འཕྲུལ་ཆས་ SenseVoice ལ་སྒྱུར་བ། (མྱུར་བ་དང་ངེས་ཅན་ CPU དང་ནང་འཇུག་ཅན་གྱི་ཡིག་དོན།) འདྲ་དཔེ་དང་ལམ་ལུགས་ལ་གནོད་སྐྱོན་མ་ཐེབས་པ།
- བལྟ་རྟོག་པས་ 4s ཚང་མ་བརྟག་དཔྱད་བྱེད། བྱ་རིམ་གྱི་ཤིང་སྡོང་གི་གནས་སྟངས་དང་། BrokenPipe, port 6016, connection state, and restarts the failed part
- བྱིས་པ་ཚོས་ CREATE_NO_WINDOW (ཀན་སོལ་སྒེའུ་ཁུང་ནག་པོ་མེད་) དང་མཉམ་དུ་འགོ་བརྩམས་པ། VBS འགོ་བཙུགས་དུས་སྦས་ཏེ་གདམ་ཁ་ཅན་གྱི་འགོ་བཟུང་རང་སྒྲིག་འགོ་བཙུགས་

## མྱུར་དུ་འགོ་འཛུགས་

ཆེད་མངགས་ཕབ་ལེན། [དཔེ་དེབ་ཆ་ཚང་དང་འབྲེལ་བའི་མཉེན་ཆས། 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip ཕབས་ལེན་བྱེད་པ། སྣུམ་འཁོར་གྱི་དྲ་ལམ་ནས་བཏོན་ཏེ་ `启动语音输入.bat` བེད་སྤྱོད་བྱེད་པ།
ཡིག་སྣོད་འགོ་བཙུགས་ནིའི་དོན་ལུ་ ནང་ཐིག་གང་རུང་གི་ནང་ **Ctrl+Space** ཨེབ་ཞིནམ་ལས་ ལོག་ཨེབ་གཏང་།
ལག་རྩལ་གྱི་སྒྲིག་བཀོད། གཞུང་འབྲེལ་གྱི་ v2.6 client.zip/server.zip དང་ SenseVoice འདྲ་བཤུས་ཕྱིར་བཏོན་བྱེད་དེ་ `git apply patch.diff` རྩ་བའི་ནང་འཇུག་བྱེད་ (ཡང་ན་ `overlay/` ཡིག་སྒྱུར་བྱེད་) ། དེ་ནས་ `scripts/` ཡིག་སྒྱུར་གྱིས་རྩ་བའི་ནང་འཇུག་བྱེད།
འདྲ་བཤུས་ལམ་བུ། `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## དགོས་མཁོ་

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, upstream releases ལས་ཕབ་ལེན་བྱས་པ། ད་ལྟའི་ནང་མ་ཚུད་)

## གྲོས་ཆོད།

- འདྲ་བཤུས་དང་ལག་བསྟར་མ་ཐུབ་པའི་ཡིག་སྣོད་འདི་ནང་མེད། ⁇ source patches and scripts (a few dozen KB)
- སྟེང་གི་རིམ་པ་གོང་དུ་བསྐྱར་བཅོས་བྱས་ན་ overlay འགྱུར་བ་རྣམས་གསར་དུ་འབྲི་དགོས་པ་དང་། ཡང་བསྐྱར་རགས་པར་བྱ་དགོས། Ctrl+Space ལ་སྒེར་འཇོག་བྱེད་དེ་ `config_client.py` ཐབས་ལམ་ཕྲ་རིང་ (དཔེར་ན་ F9, Alt+Q) ནང་བསྐྱར་བཀོད་བྱེད་དགོས།

## ལག་ཁྱེར་དང་ཁེ་དོན།

Upstream HaujetZhao/CapsWriter-Offline ནི་ MIT ཡིན། ད་ལྟའི་དྲ་ཚིགས་དང་རྩོམ་ཡིག་རྣམས་ཀྱང་ MIT ཡིན། ⁇ README.md ལ་གཟིགས།

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

