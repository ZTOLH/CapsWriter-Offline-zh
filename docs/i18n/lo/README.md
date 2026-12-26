[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

ແບັກຊ໌ແຫຼ່ງຂອງລູກຄ້າພ້ອມກັບ Windows supervisor / autostart script ສໍາ ລັບ HaujetZhao/CapsWriter-Offline v2.6. ປ່ຽນການສົນທະນາ hold-CapsLock ກັບ Ctrl + Space toggle, ແລະແກ້ໄຂຄວາມຜິດພາດໃນການເລີ່ມຕົ້ນ ໃຫມ່, windows console, ສ່ອງຫວ່າງທີ່ຂາດຫາຍໄປແລະຂະບວນການທີ່ບໍ່ໄດ້ຮັບການຟື້ນຕົວ.

## ຄຸນລັກສະນະ

- Ctrl+Space press-to-toggle ກັບຕົວແທນທີ່ແທ້ຈິງ + ປຸ່ມທີ່ເຫມາະສົມ; ການຖືປຸ່ມບໍ່ໄດ້ຍົກເລີກ, ແລະ Space ງ່າຍດາຍແມ່ນບໍ່ໄດ້ຮັບຜົນກະທົບ
- ການຊີ້ບອກສຽງເລີ່ມຕົ້ນ / ຢຸດທີ່ສັງລວມສ້າງໃນລະຫັດ (ບໍ່ ຈໍາ ເປັນຕ້ອງມີຊັບສິນ); ບໍ່ໃສ່ຄວາມງຽບໂດຍໃຊ້ຈຸດ ຫມາຍ ປາຍປາຍເທົ່ານັ້ນ
- ເຄື່ອງຈັກແບບເລີ່ມຕົ້ນປ່ຽນໄປ SenseVoice (ໄວແລະຖືກຕ້ອງກວ່າໃນ CPU, ການຊີ້ແຈງທີ່ສ້າງຂື້ນ); ຮູບແບບແລະໂປໂຕໂກລຍັງບໍ່ທັນຖືກ ສໍາ ຜັດ
- ຜູ້ກວດກາກວດສອບທຸກໆ 4 ຊວ: ການຮັກສາສຸຂະພາບຂອງຕົ້ນໄມ້ຂະບວນການ, BrokenPipe, port 6016, ສະພາບເຊື່ອມຕໍ່, ແລະ restarts ພາກທີ່ຜິດພາດ
- ເດັກນ້ອຍທີ່ເປີດໃຊ້ CREATE_NO_WINDOW (ບໍ່ມີປ່ອງຢ້ຽມຄອມພິວເຕີ ດໍາ); ການເລີ່ມຕົ້ນ VBS ທີ່ເຊື່ອງໄວ້ແລະ boot boot ແບບອັດຕະໂນມັດ

## ເລີ່ມຕົ້ນໄວ

ແນະ ນໍາ: ດາວໂຫລດ [ຊຸດເຕັມດ້ວຍຮູບແບບ, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ຖອດອອກຈາກໄດສະເຕີມແລະດໍາເນີນການ `启动语音输入.bat`.
ກົດ **Ctrl+Space** ໃນສະ ຫນາມ ເຂົ້າໃດ ຫນຶ່ງ ເພື່ອເລີ່ມຕົ້ນບັນທຶກ, ຈາກນັ້ນກົດອີກຄັ້ງເພື່ອໃສ່ຂໍ້ຄວາມ.
ປັບປຸ່ມຄູ່ມື: ດຶງ v2.6 ທາງການ client.zip / server.zip ແລະຮູບແບບ SenseVoice, ດໍາ ເນີນການ `git apply patch.diff` ໃນຮາກ (ຫຼື ສໍາ ເນົາ `overlay/`), ຫຼັງຈາກນັ້ນສໍາເນົາ `scripts/` ກັບຮາກຕິດຕັ້ງ.
ເສັ້ນທາງແບບ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## ຄວາມຕ້ອງການ

Windows ທີ່ມີຕົວແບບຄລິກ / ເຄື່ອງແມ່ຂ່າຍ v2.6 ຢ່າງເປັນທາງການພ້ອມກັບ SenseVoice-Small-ONNX (~ 414 MB, ຖືກດາວໂຫລດຈາກລຸ້ນລຸ້ນ Upstream, ບໍ່ລວມຢູ່ໃນນີ້).

## ບັນທຶກ

- ຮູບແບບແລະ executables ບໍ່ຢູ່ໃນ repo ນີ້ ⁇ ພຽງແຕ່ source patches ແລະ scripts (ສອງສາມສິບ KB).
- ການປັບປຸງທາງເທິງຂຽນປ່ຽນແປງການໂອບແລວແລະຕ້ອງການປ້ ໍາ ປັບຄືນ; Ctrl+Space ແມ່ນຖືກຄຸ້ມຄອງ, ນໍາ ເອົາມັນມາ ໃຫມ່ ໃນສັ້ນທາງ `config_client.py` (ເຊັ່ນ: F9, Alt + Q).

## ໃບອະນຸຍາດ & ກູ້ຢືມ

Upstream HaujetZhao / CapsWriter-Offline ແມ່ນ MIT; patches ແລະ script ທີ່ນີ້ຍັງແມ່ນ MIT ⁇ ເບິ່ງ README.md.

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)

