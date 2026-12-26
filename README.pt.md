[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Edição Chinesa Aprimorada (Ctrl+Espaço)

Patch do código cliente e scripts de supervisor/autoinício do Windows para HaujetZhao/CapsWriter-Offline v2.6. Substitui segurar CapsLock por alternar com Ctrl+Espaço e corrige falhas após reinício, janelas pretas, ausência de sons e processos que não se recuperam.

## Recursos principais

- Alternância com Ctrl+Espaço com detecção real de modificador+tecla; segurar não cancela e Espaço sem Ctrl continua normal
- Sons de início/fim sintetizados em código (sem arquivos de áudio); silêncio não insere apenas pontuação
- Motor padrão trocado para SenseVoice (mais rápido e preciso na CPU, pontuação embutida); modelos e protocolo intactos
- Supervisor verifica a cada 4 s a árvore de processos, BrokenPipe, porta 6016 e conexões, reiniciando só o necessário
- Processos filhos com CREATE_NO_WINDOW (sem consoles pretas); inicialização oculta via VBS e autoinício opcional

## Início rápido

Recomendado: baixar o [pacote completo com modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrair fora da unidade do sistema e executar `启动语音输入.bat`.
Pressione **Ctrl+Espaço** em qualquer campo para iniciar e novamente para inserir o texto.
Instalação manual: extraia client.zip / server.zip v2.6 e o modelo SenseVoice, execute `git apply patch.diff` na raiz (ou copie `overlay/`) e copie `scripts/` para a raiz de instalação.
Caminho do modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows com cliente/servidor oficiais v2.6 e modelo SenseVoice-Small-ONNX (~414 MB, baixado do upstream, não incluído).

## Observações

- Modelos e executáveis não estão neste repositório — apenas patches e scripts (dezenas de KB).
- Atualizar o cliente upstream sobrescreve overlay e exige reaplicar o patch; Ctrl+Espaço fica reservado, remapeie em shortcuts de config_client.py (ex. F9, Alt+Q).

## Licença e créditos

Upstream HaujetZhao/CapsWriter-Offline é MIT; patches e scripts aqui também são MIT, ver README.md.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](README.md)
