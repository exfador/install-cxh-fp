![CXH FP Ubuntu](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-install-cxh-fp.png)

# Установка CXH FP на Ubuntu

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-ustanovit-6b64.svg" alt="Установить" align="absmiddle">](#установить) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-sostav-ustanovki-303a.svg" alt="Состав установки" align="absmiddle">](#что-устанавливается) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-obnovleniya-f45c.svg" alt="Обновления" align="absmiddle">](#повторный-запуск-и-обновления) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-sluzhba-cca9.svg" alt="Служба" align="absmiddle">](#управление)

Мастер устанавливает [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-bota-dlya-funpay-ebfb.svg" alt="бота для FunPay" align="absmiddle">](https://github.com/exfador/cxh-fp) на сервер, проверяет подпись релиза, готовит отдельное окружение Python и настраивает запуск через systemd. Интерфейс доступен на русском и английском.

В [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-versii-1-1-1-89d4.svg" alt="версии 1.1.1" align="absmiddle">](https://github.com/exfador/install-cxh-fp/releases/tag/v1.1.1) исправлены остановка после выбора языка на Ubuntu 20.04 и сборка зависимости pyTelegramBotAPI. Версия установщика и версия самого бота могут отличаться.

## Перед началом

- **Система** — Ubuntu 20.04, 22.04 или 24.04 LTS на x86-64 или ARM64. Для нового сервера выбирайте 22.04 или 24.04.
- **Доступ** — интерактивный терминал, sudo, systemd и подключение к Ubuntu, GitHub, python.org и PyPI.
- **Время** — первая сборка Python обычно занимает 10–20 минут. Число потоков зависит от доступной памяти.

Мастер не обновляет ОС. Для Ubuntu 20.04 расширенные обновления доступны через [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-ubuntu-pro-esm-eb0d.svg" alt="Ubuntu Pro / ESM" align="absmiddle">](https://ubuntu.com/security/esm).

## Установить

Скачайте файл, затем запустите его:

```bash
curl --fail --show-error --location --proto '=https' --tlsv1.2 https://raw.githubusercontent.com/exfador/install-cxh-fp/refs/heads/main/install_cxh_fp.sh -o cxh-fp-install.sh
bash cxh-fp-install.sh --preview --language ru
sudo bash cxh-fp-install.sh
```

Сначала выберите язык. Установщик покажет обнаруженную версию ОС и проверит совместимость. Если система не поддерживается, он явно сообщит причину и завершится без установки. Затем мастер запросит настройки FunPay и Telegram. Ключи вводятся в терминале без отображения. Служба включается после сохранения настроек.

Для проверки поддерживаемой системы без установки:

```bash
bash cxh-fp-install.sh --check --language en
```

Просмотр плана доступен на любой системе и ничего не меняет. Файл установщика также следует проверять перед запуском с sudo: скачивание по HTTPS не заменяет доверие к исходному коду.

## Что устанавливается

| Компонент | Расположение |
| --- | --- |
| CXH FP | `/opt/cxh-fp` |
| Python 3.11.16 | `/opt/cxh-python/3.11.16` |
| Виртуальное окружение | `/opt/cxh-fp/.venv` |
| Системный пользователь | `coxerhub`, без интерактивного входа |
| Домашняя папка | `/var/lib/cxh-fp` |
| Служба | `cxh-fp.service` |

Системный Python и глобальная локаль не меняются. PPA не добавляются, `get-pip.py` не скачивается и не запускается. Python собирается из исходников [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-python-3-11-16-5364.svg" alt="Python 3.11.16" align="absmiddle">](https://www.python.org/downloads/release/python-31116/); SHA-256 закреплён в установщике.

Релиз загружается из `exfador/cxh-fp`. Встроенный проверяющий код, системный Python и подписанный пакет Ubuntu `python3-cryptography` проверяют Ed25519-подпись закреплённым ключом, размер и SHA-256 архива, пути и типы ZIP-записей, точный список файлов и каждый хеш. Код проекта запускается только после проверки, от пользователя `coxerhub`. Зависимости устанавливаются из PyPI с закреплёнными версиями и хешами; готовые пакеты обязательны для всех зависимостей, кроме закреплённой `pyTelegramBotAPI 4.15.2`, доступной только исходным архивом. Её SHA-256 также проверяется; сборка выполняется от `coxerhub`, без автоматической загрузки дополнительных сборочных зависимостей.

Служба ограничена systemd: запрещено повышение прав, домашние каталоги закрыты, системные каталоги доступны только для чтения. Запись в папку проекта остаётся доступной для настроек, плагинов и подписанных обновлений. Плагины работают с правами бота: устанавливайте только доверенные.

## Повторный запуск и обновления

Повторный запуск обновляет существующую установку в `/opt/cxh-fp` до последнего подписанного релиза. Установщик проверяет подпись релиза и сравнивает версии: если в папке уже последняя или более новая версия, код не меняется. Перед заменой кода служба останавливается, а прежний код сохраняется в `/opt/cxh-fp-backups`. Настройки (`configs`), товары и данные (`storage`), плагины (`plugins`), журналы (`logs`), оформление бота (`bot-profile`) и окружение Python остаются на месте. Затем установщик восстанавливает зависимости, завершает отменённую настройку и перезапускает службу. Обновлять CXH FP можно и в Telegram кнопкой **Обновления → Обновить**.

Существующие установки в других папках не переносятся и не удаляются. Для миграции предварительно остановите прежнего бота, сохраните резервную копию и перенесите совместимые настройки и данные отдельно. Одновременный запуск двух ботов с одним Telegram-токеном приводит к конфликту получения сообщений.

## Управление

```bash
sudo systemctl status cxh-fp
sudo systemctl restart cxh-fp
sudo systemctl stop cxh-fp
sudo journalctl -u cxh-fp -n 50
```

Установщик подтверждает готовность по маркеру текущего дочернего процесса, а не только по статусу systemd. Если подключение к FunPay или Telegram не установлено, он сообщает, что готовность не подтверждена. Данные сохраняются.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-kanal-proekta-56a5.svg" alt="Канал проекта" align="absmiddle">](https://t.me/funpay_coxerhub) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-coxerhub-94de.svg" alt="COXERHUB" align="absmiddle">](https://t.me/coxerhub)

## Development

The readable verifier lives in `bootstrap/`; `installer.sh.in` contains the shell workflow, and `cxh-fp.service` contains the service configuration. `build.py` embeds the reviewed verifier and service into the single downloadable script without fetching unsigned helper code.

```bash
python3 build.py
bash -n install_cxh_fp.sh
python3 -m pytest tests -q
```

Tests use generated signing keys and isolated temporary directories. They cover tampering, ZIP traversal, symlinks, private paths, case collisions, compression bombs, malformed manifests, signature/key mismatches, existing-data preservation and interrupted installation. These checks do not replace an actual server installation test. CI checks the distro bootstrap verifier on Ubuntu 20.04, 22.04 and 24.04. The Ubuntu 20.04 container additionally builds Python 3.11.16, verifies and installs the signed release, installs hash-locked dependencies as the service user, checks runtime imports and setup commands, and validates the systemd unit. A container test does not verify service startup on a full VM or live FunPay/Telegram authentication.

[<img src="https://github.com/exfador/install-cxh-fp/actions/workflows/quality.yml/badge.svg?branch=main" alt="Installer checks" width="230">](https://github.com/exfador/install-cxh-fp/actions/workflows/quality.yml)
