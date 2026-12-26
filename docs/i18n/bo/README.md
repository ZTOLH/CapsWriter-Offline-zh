[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline རྒྱ་ཡིག་གི་ཨང་ཆེའི་ཨེབ་ཐག་ (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6 ཕྱིར་འབུད་བྱེད། Ctrl+Space བསྒྱུར་བཅོས་བྱེད་སྒོ་ཞིག་བརྒྱུད་ནས་ hold-CapsLock-to-talk བསྒྱུར་ཞིང་། སླར་ཡང་འགོ་འཛུགས་མ་ཐུབ་པ། console windows, missing cues དང་ recovery མ་བྱས་པའི་ལས་རིམ་རྣམས་སེལ་འཐུ་བྱེད།

## ཁྱད་ཆོས་

- Ctrl+Space བཟོས་སྒྱུར་དངོས་པོའི་ལྡེ་མིག་དང་འབྲེལ་བའི་ཐིག་ལེ་མཉམ་འཇོག་བྱེད། སྒྱུ་མ་བཟུང་ནས་ཕྱིར་འབུད་བྱེད་མི་ཐུབ།
- སྣ་ཚོགས། གློག་ཀླད་འགོ་འཇུག་/མཚམས་འཇོག་བརྡ་སྟོན་ (code) ནང་བཀོད་པ། (མ་དགོས་པའི་རྒྱུ་དངོས་མིན།)
- Default engine switched to SenseVoice (CPU སྟེང་མྱུར་བ་དང་གཏན་འབེབས་ལེགས་པ་དང་། ནང་འཁོད་གི་དུས་རྟགས་བཀོད་) མདོར་དང་ཡིག་ཆའི་རྣམ་གཞག་ལ་གནོད་སྐྱོན་མེད།
- བལྟ་རྟོག་པ་ཡིས་རང་བཞི་ལ་ཐེངས་གཅིག་ཏུ་བརྟག་དཔྱད་བྱེད། བྱ་རིམ་ཤིང་གི་སྨན་སྦྱོར། BrokenPipe, port 6016, connection state དང་ fail part སླར་ཡང་འབྱེད་དགོས།
- CREATE_NO_WINDOW (ཀོང་སོལ་དཀར་མོའི་སྒེ་ཁུང་མེད་) གྱི་སྒོ་ནས་ཕྲུ་གུ་གློག་བརྙན་གཏོང་། VBS འགོ་བཙུགས་བྱེད་སྦས་པ། རང་བཞིན་གྱིས་ boot start གདམ་ཁ་རྐྱབས།

## མྱུར་དུ་འགོ་འཛུགས་

གྲོས་ཐག་ཆོད་པ། [དཔེ་སྒྲོམ་ཆ་ཚང་ཨང་གྲངས་ 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip]ལེན་པ། སྣུམ་འཁོར་གྱི་དྲ་ལམ་ལས་ཕྱི་རུ་བཏོན་ཏེ་ `启动语音输入.bat` བརྩོན་དགོས།
སྒྲིག་འཇུག་བྱས་ཚད། ཐེངས་བཅུ་གཉིས་པ། མདུན་ངོས། > གསར་རྩོམ། > ནང་དོན་དངོས།
ལག་ལེན་པ་: v2.6 client.zip / server.zip དང་ SenseVoice མདོར་བསྡུས་བཏོན་ནས་ root ནང་ `git apply patch.diff` བརྩོན་ (ཡང་ན་ `overlay/` ཡིག་སྒྱུར་བྱས་) དང་། དེ་ནས་ install root ནང་ ZTF2Z ཡིག་སྒྱུར་བྱེད།
མདོར་ལམ་: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## དགོས་མཁོ་

Windows སྒྲིག་འཇུག་བྱས་ཚད། 2.6 ཐོན་རིམ་ 5.7.1 ནང་དུ་ཚོད་ལྟ་བྱས་ཟིན། ཟླ 4 སྔོན་ལ་གསར་བཅོས་བྱས།

## གྲོས་ཆོད།

- མདོར་བ་དང་ལག་ལེན་ཆས། འདི་ནང་མ་ཡིན། ⁇ གཞི་རྟེན་པད་ཀེཊ་དང་ཡིག་འབྲུ་ཙམ་ (KB ༡༢ ལ་རག་ཙམ་)
- ཕྱོགས་གོང་གི་གསར་བཅོས་ཀྱིས་ཁེབས་ཀྱི་འགྱུར་བཅོས་ལ་ overwritten བསྒྱུར་བཅོས་དང་ re-patching དགོས་; Ctrl+Space འདི་བསྐྱར་བཀོད་བྱས་ཡོད། `config_client.py` shortcuts (དཔེར་ན། F9, Alt+Q) ནང་བསྐྱར་བཀོད་བྱེད།

## ལག་ཁྱེར་དང་ཁེ་དོན།

Upstream HaujetZhao/CapsWriter-Offline ནི་ MIT ཡིན།; འདི་ནང་ལུ་ བཀྲམ་སྤེལ་དང་ ཡིག་འབྲུ་ཡང་ MIT ཡིན། ReadME.md མཐོང་རོགས།

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

