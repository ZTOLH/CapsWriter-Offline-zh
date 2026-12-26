[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · **Français** · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Édition Chinoise Améliorée (Ctrl+Espace)

Patch du code client et scripts de supervision/autodémarrage Windows pour HaujetZhao/CapsWriter-Offline v2.6. Remplace le maintien de CapsLock par un basculement Ctrl+Espace et corrige les échecs après redémarrage, fenêtres noires, absences de sons et processus non récupérés.

## Fonctionnalités principales

- Bascule Ctrl+Espace avec détection réelle modificateur+touche ; maintenir ne annule pas et Espace seul reste normal
- Sons de début/fin synthétisés par le code (aucun fichier audio) ; le silence n'insère pas uniquement un signe de ponctuation
- Moteur par défaut basculé sur SenseVoice (plus rapide et précis sur CPU, ponctuation intégrée) ; modèles et protocole inchangés
- Superviseur toutes les 4 s : arbre de processus, BrokenPipe, port 6016 et connexions, redémarrage ciblé
- Processus enfants lancés avec CREATE_NO_WINDOW (aucune console noire) ; démarrage masqué via VBS et autodémarrage optionnel

## Démarrage rapide

Recommandé : télécharger le [pack complet avec modèle, 553 Mo](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraire hors du disque système et lancer `启动语音输入.bat`.
Appuyez sur **Ctrl+Espace** dans un champ de saisie pour démarrer, puis à nouveau pour insérer le texte.
Installation manuelle : extraire client.zip / server.zip v2.6 et le modèle SenseVoice, lancer `git apply patch.diff` à la racine (ou copier `overlay/`), puis copier `scripts/` à la racine d'installation.
Chemin du modèle : `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Prérequis

Windows avec client/serveur officiels v2.6 et modèle SenseVoice-Small-ONNX (~414 Mo, à télécharger depuis l'amont, non inclus).

## Notes

- Modèles et exécutables ne figurent pas dans ce dépôt — seulement patchs et scripts (quelques dizaines de Ko).
- Une mise à jour amont écrase overlay et nécessite de reappliquer le patch ; Ctrl+Espace est réservé, modifiez-le dans shortcuts de config_client.py (ex. F9, Alt+Q).

## Licence et crédits

Amont HaujetZhao/CapsWriter-Offline sous MIT ; patchs et scripts ici également sous MIT, voir README.md.

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](../../../README.md)
