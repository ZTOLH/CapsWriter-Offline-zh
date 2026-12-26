[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Edición China Mejorada (Ctrl+Espacio)

Parche del código cliente y scripts de supervisor/autoinicio de Windows para HaujetZhao/CapsWriter-Offline v2.6. Sustituye mantener CapsLock por alternar con Ctrl+Espacio y corrige fallos tras reinicio, ventanas negras, ausencia de sonidos y procesos que no se recuperan.

## Funciones principales

- Alternancia con Ctrl+Espacio con detección real de modificador+tecla; mantener pulsado no cancela y Espacio sin Ctrl funciona normal
- Sonidos de inicio/fin sintetizados por código (sin archivos de audio); el silencio no inserta solo puntuación
- Motor predeterminado cambiado a SenseVoice (más rápido y preciso en CPU, puntuación integrada); modelos y protocolo intactos
- Supervisor revisa cada 4 s el árbol de procesos, BrokenPipe, puerto 6016 y conexiones, reiniciando solo lo afectado
- Procesos hijos con CREATE_NO_WINDOW (sin consolas negras); arranque oculto mediante VBS y autoinicio opcional

## Inicio rápido

Recomendado: descargar el [paquete completo con modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), descomprimir fuera de la unidad del sistema y ejecutar `启动语音输入.bat`.
Pulsa **Ctrl+Espacio** en cualquier campo de texto para empezar y de nuevo para insertar el resultado.
Instalación manual: descomprime client.zip / server.zip v2.6 y el modelo SenseVoice, ejecuta `git apply patch.diff` en la raíz (o copia `overlay/`) y copia `scripts/` a la raíz de instalación.
Ruta del modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows con cliente/servidor oficiales v2.6 y el modelo SenseVoice-Small-ONNX (~414 MB, descargado de upstream, no incluido).

## Notas

- Los modelos y exe no están en este repositorio, solo parches y scripts (decenas de KB).
- Actualizar el cliente upstream sobrescribe overlay y requiere reaplicar el parche; Ctrl+Espacio queda reservado, cámbialo en shortcuts de config_client.py (p. ej. F9, Alt+Q).

## Licencia y créditos

Upstream HaujetZhao/CapsWriter-Offline es MIT; los parches y scripts de aquí también son MIT, ver README.md.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](README.md)
