<p align="right"><b>Русский</b> · <a href="README.en.md">English</a></p>

<h1 align="center">NeuroTranslator</h1>

<p align="center"><b>Все ваши модели NeuroTranslator под одной командой.</b><br>
Скачивание и проверка моделей по SHA-256 и выгрузка в S3 или Google Drive.</p>

<p align="center">
<a href="https://github.com/chvdbhcx-del/NeuroTranslator/releases"><img src="https://img.shields.io/badge/%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F-%D0%B2%20%D1%80%D0%B5%D0%BB%D0%B8%D0%B7%D0%B0%D1%85-2ea043?labelColor=3a3f47" alt="Версия в релизах"></a>
<img src="https://img.shields.io/badge/Windows-exe-0078d4?labelColor=3a3f47" alt="Windows, exe">
<img src="https://img.shields.io/badge/Python-3.8%2B-3776ab?labelColor=3a3f47" alt="Python 3.8+">
<img src="https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-%D0%BD%D0%B5%20%D1%83%D0%BA%D0%B0%D0%B7%D0%B0%D0%BD%D0%B0-6e7681?labelColor=3a3f47" alt="Лицензия не указана">
</p>

<p align="center">
<a href="#скачать"><b>Скачать: Windows, Python</b></a>
</p>

<p align="center">
<a href="#возможности">Возможности</a> · <a href="#ограничения">Ограничения</a> · <a href="#лицензия">Лицензия</a>
</p>

## Скачать

| | Что | Файл | Версия |
|---|---|---|---|
| **Windows** | Windows, готовая программа, установка не нужна | [Скачать](https://github.com/chvdbhcx-del/NeuroTranslator/releases) | в релизах |
| **Python** | Python 3.8+, команда `neurotranslator` через `pipx` или `pip` | `pipx install git+https://github.com/chvdbhcx-del/NeuroTranslator.git` | всегда свежая |

Старые сборки: [все релизы](https://github.com/chvdbhcx-del/NeuroTranslator/releases).

## Кому это нужно

Тем, кто работает с моделями NeuroTranslator: скачивает их списком, проверяет целостность по SHA-256 и выкладывает в S3 или Google Drive одной командой.

## Возможности

`neurotranslator` — командная строка поверх набора скриптов для установки зависимостей, скачивания и проверки моделей. Использует только стандартную библиотеку Python.

| Скачивание | Проверка | Выгрузка |
|---|---|---|
| Команда `download` скачивает модели по списку и проверяет их | Команда `checksums` считает SHA-256, `list` показывает список моделей | Загрузка в S3 (AWS CLI) или в Google Drive (rclone) |

Скрипты есть в двух вариантах: Bash для Linux и macOS, PowerShell для Windows.

## Ограничения

<details>
<summary>Что важно знать до начала работы</summary>

- Отдельного приложения для Android нет, поэтому `.apk` не выпускается.
- Для скриптов нужны Python 3, curl или wget, jq и unzip. Для выгрузки по желанию — AWS CLI и rclone.
- На странице релизов пока нет готового выпуска, поэтому `.exe` может быть недоступен.

</details>

## Лицензия

Лицензия пока не указана.
