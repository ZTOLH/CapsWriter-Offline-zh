[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Faka'aonga'i 'a e ngaahi fakangatangata ki he tefito'i mo'oni

Ko e ngaahi me'a fakangatangata 'o e kau faifekau pea mo e Windows supervisor/autostart scripts ki he HaujetZhao / CapsWriter-Offline v2.6. ʻOku ne fokotuʻu ha Ctrl + Space toggle, pea maʻu ai e ngaahi faingataʻaʻia fakahangatonu, console windows, cues lahi mo e ngaahi founga unrecovered.

## Faka'aonga'i

- Ctrl+Space press-to-toggle mo e faka'aonga'i 'o e ngaahi me'a fakangatangata; ko hono ʻomi ʻo e kī, ʻoku ʻikai haʻu ki he tafoki, pea ʻe ‘ikai lava ke ma'u ʻa e Space
- ʻOku fakaʻaongaʻi e ngaahi meʻa fekauʻaki mo e audio ke fokotuʻu/tau ki he kouti (ʻoku 'ikai te nau lava mei ha koloa); ʻe ʻikai toʻo mai ha tau'ataina-fakahohaoni ia
- Faka'aonga'i 'a e engine default ki SenseVoice (fakamavahe ange mo fakaongoongo ange ki he CPU, ngaahi fakamatala fakangatangata); ko e ngaahi tu'unga pea mo e protocol ne ma'u
- Supervisor vakai 'i he 4 s: ngaahi me'a fakangatangata, BrokenPipe, potungaue 6016, state connection, pea restarts e taha faifai pe
- Ko e ngaahi foha 'oku faka'aonga'i mo CREATE_NO_WINDOW (ʻikai ha console windows mālū); fakasi'isi'i VBS fakangatangata pea ko e fokotu'utu'u faka'osi faka'ata

## Fakahingoa ʻo e Faʻahinga

Recommend: download the [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), fakahu ki he taha ʻo e ngaahi meʻangaue mo e fai `启动语音输入.bat`.
Press **Ctrl+SpaceZTPBz ki ha ngaahi me'a 'oku ne fakasi'isi'i ke fakahoko e fokotu'utu'u, pea press ia mo hono to'o e kupu.
Faka'aonga'i 'a e ngaahi me'a fakangatangata: to'o hono ngaue 'aki v2.6 client.zip / server.zip mo e SenseVoice, ke fai `git apply patch.diff` ki he root (pe ko e kope `overlay/`), pea tuku `scripts/` ki ai e root funga.
Faka'aonga'i 'a e ngaahi m `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/` e'a faka'ata:

## Requirements

Windows mo e kau ngaue v2.6 kakai/servidor pea mo SenseVoice-Small-ONNX ngaahi tu'unga (~414 MB, downloaded mei he 'ao ki lalo releases, ʻoku ‘ikai fakangatangata ia).

## Fakahinohino

- ʻOku ʻikai ko e ngaahi tuʻunga mo e ngaahi meʻa fakahangatonu ʻi he repo - ka ko e pa'anga mālōloa pea mo e scripts (ha toko ua ki ha toko).
- Upstream upgrades ki he ngaahi fakangatangata 'o e liliu overlay pea te tau'i-patching; Ctrl + Space kuo tofu, remap ia ki `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Laiseni mo e ngaahi totongi

Ko e ngaahi me'a faka-MIT ia 'o e Upstream HaujetZhao/CapsWriter-Offline; ko e ngaahi paʻanga mo e scripts ni foki ko e MIT — vakai ki he README.md.

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

