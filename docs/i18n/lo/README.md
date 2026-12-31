[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

ການແກ້ໄຂແຫລ່ງທີ່ມາຂອງລູກຄ້າບວກກັບ Windows supervisor/autostart scripts ສໍາ ລັບ HaujetZhao/CapsWriter-Offline v2.6. ທົດແທນ hold-CapsLock-to-talk ດ້ວຍ Ctrl+Space toggle, ແລະແກ້ໄຂຄວາມລົ້ມເຫຼວໃນການເລີ່ມຕົ້ນ ໃຫມ່, ປ່ອງຢ້ຽມ console, ຄິວທີ່ຂາດຫາຍໄປແລະຂະບວນການທີ່ບໍ່ຟື້ນຕົວ.

## ຄຸນລັກສະນະ

- Ctrl+Space press-to-toggle with real modifier+key matching; ການຄວບຄຸມປຸ່ມບໍ່ໄດ້ຍົກເລີກ, ແລະ Plain Space ບໍ່ໄດ້ຮັບຜົນກະທົບ
- ການເລີ່ມຕົ້ນ / ຢຸດເຊົາສຽງທີ່ສັງເຄາະໄດ້ສ້າງຂື້ນໃນລະຫັດ (ບໍ່ມີຊັບສິນທີ່ ຈໍາ ເປັນ); ຄວາມງຽບພຽງແຕ່ປະໂຫຍກເທົ່ານັ້ນບໍ່ໄດ້ຖືກໃສ່
- ເຄື່ອງຈັກແບບຕັ້ງຄ່າປ່ຽນໄປເປັນ SenseVoice (ໄວແລະຖືກຕ້ອງກວ່າໃນ CPU, ການຊັກຊ້າທີ່ຖືກສ້າງເຂົ້າ); ຮູບແບບແລະໂປໂຕຄອນບໍ່ຖືກກະທົບ
- ຜູ້ຊີ້ນໍາກວດສອບທຸກໆ 4 s: ຂະບວນການຕົ້ນໄມ້ສຸຂະພາບ, BrokenPipe, ດ່ານ 6016, ລັດເຊື່ອມຕໍ່, ແລະ restarts ພາກສ່ວນທີ່ຜິດພາດ
- ເດັກນ້ອຍເປີດດ້ວຍ CREATE_NO_WINDOW (ບໍ່ມີປ່ອງຢ້ຽມ console ສີດໍາ); ການເລີ່ມຕົ້ນ VBS ທີ່ເຊື່ອງໄວ້ແລະ boot autostart ທາງເລືອກ

## ເລີ່ມຕົ້ນໄວ

ແນະ ນໍາ: ດາວໂຫລດ [ຊຸດເຕັມທີ່ມີຮູບແບບ, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ສະກັດຈາກຂັບລະບົບແລະແລ່ນ `启动语音输入.bat`.
ກົດ **Ctrl+Space** ໃນຂົງເຂດການປ້ອນຂໍ້ມູນໃດຫນຶ່ງເພື່ອເລີ່ມຕົ້ນການບັນທຶກ, ຈາກນັ້ນກົດອີກຄັ້ງເພື່ອໃສ່ຂໍ້ຄວາມ.
ການແກ້ໄຂດ້ວຍມື: ສະກັດເອົາ v2.6 client.zip / server.zip ແລະຮູບແບບ SenseVoice ຢ່າງເປັນທາງການ, ແລ່ນ `git apply patch.diff` ໃນຮາກ (ຫຼື ສໍາ ເນົາ `overlay/`), ຈາກນັ້ນສໍາເນົາ `scripts/` ໃສ່ຮາກການຕິດຕັ້ງ.
ເສັ້ນທາງແບບ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## ຄວາມຕ້ອງການ

Windows ກັບ v2.6 client/server plus SenseVoice-Small-ONNX ແບບ (~414 MB, ດາວໂຫລດຈາກການປ່ອຍລຸ້ນເທິງ, ບໍ່ລວມຢູ່ບ່ອນນີ້).

## ບັນທຶກ

- ຮູບແບບແລະ executables ແມ່ນບໍ່ຢູ່ໃນ repo ນີ້ ⁇ ພຽງແຕ່ patches ແຫຼ່ງແລະ script (ສອງສາມສິບ KB).
- ການປັບປຸງຂັ້ນເທິງຈະຂຽນໃສ່ການປ່ຽນແປງ overlay ແລະ ຈໍາ ເປັນຕ້ອງມີການສ້ອມແປງຄືນ ໃຫມ່; Ctrl + Space ແມ່ນຖືກສະຫງວນໄວ້, ປ່ຽນແຜນທີ່ມັນໃນທາງຫຍໍ້ `config_client.py` (ເຊັ່ນ: F9, Alt + Q).

## ໃບອະນຸຍາດ & ກູ້ຢືມ

Upstream HaujetZhao/CapsWriter-Offline ແມ່ນ MIT; patches ແລະ scripts ຢູ່ທີ່ນີ້ຍັງແມ່ນ MIT ⁇ ເບິ່ງ README.md.

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)

