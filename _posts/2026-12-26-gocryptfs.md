---
layout: post
title: gocryptfs
date: 2026-12-26 9:00:00
last_modified_at: 2026-12-26 9:00:00
categories:
  - Linux
  - Utilities
tags:
  - linux
  - cryptography
  - filesystem
description: gocryptfs — утилита для шифрования файлов в каталоге и его монтирования в расшифрованном виде в пространстве пользователя.
---

![Логотип](/assets/img/gocryptfs/logo.png)

[gocryptfs](https://github.com/rfjakob/gocryptfs) — утилита для шифрования файлов в каталоге и его монтирования в расшифрованном виде в пространстве пользователя.

![Скриншот](/assets/img/gocryptfs/screenshot.png)

## Инициализация хранилища

```shell
gocryptfs --init <путь/к/каталогу>
```

Вводим пароль и готово.

## Монтирование

```shell
gocryptfs <путь/к/зашифрованному/каталогу> <путь/к/точке/монтирования>
```

Вводим тот же пароль, что использовали при инициализации.

## Хранилища секретов

При монтировании можно передать в опции `--extpass` команду, которая выдаст пароль в стандартный поток вывода. Для этого удобно использовать системные хранилища паролей. Два широко используемых хранилища — это KWallet и GNOME Keyring. Оба могут работать как системный secret service и разблокироваться  при логине в окружение рабочего стола.

Secret service API имеет D-Bus интерфейс на сессионной шине. Для работы с ним удобно (нет) использовать утилиту `secret-tool`.

Для работы с KWallet можно использовать штатную утилиту `kwallet-query`, либо `secret-tool`, если он запущен как системный secret service (по умолчанию).

### Запись секрета в KWallet

Создаём в KWalletManager каталог `GoCryptFS`. В категории `Passwords` добавляем запись `Common`. Туда вписываем пароль, используемый при инициализации.

> Использовать командную строку с KWallet можно, но неудобно и небезопасно, потому как секрет вводится из stdin без маскирования:
>
> ```shell
> kwallet-query -f GoCryptFS -w Common kdewallet
> secret-value
> <CTRL+D>
> ```
>
> или
>
> ```shell
> echo secret-value | kwallet-query -f GoCryptFS -w Common kdewallet
> ```

### Запись секрета в GNOME Keyring

Так как для доступа к GNOME Keyring используется API secret service, а реализовывать его может что угодно, нужно убедиться, что Вы работаете именно с GNOME Keyring. Секреты и хранилища можно просматривать в графической утилите `seahorse`, но создавать юзабельные через `secret-tool` пароли там не получится, поскольку `seahorse` не даёт добавить к записи атрибуты, которые необходимы `secret-tool` для поиска записи.

Для того, чтобы секрет был обратно совместим с KWallet, стоит использовать следующие атрибуты:

- `server`: `GoCryptFS`
- `user`: `Common`
- `type`: `palintext`

```bash
secret-tool store --label "GoCryptFS/Common" server GoCryptFS user Common type palintext
```

Пароль будет запрошен в интерактивном режиме с маскированием ввода.

## Автомонтирование при логине в среду рабочего стола

Итак, финальные команды выглядят следующим образом.

Для KWallet:

```shell
gocryptfs \
    --extpass="kwallet-query -f GoCryptFS -r Common kdewallet" \
	<путь/к/зашифрованному/каталогу> \
	<путь/к/точке/монтирования>
```

Для `secret-tool`:

```shell
gocryptfs \
    --extpass="secret-tool lookup server GoCryptFS user Common" \
	<путь/к/зашифрованному/каталогу> \
	<путь/к/точке/монтирования>
```

Добавляем нужную команду в автозапуск: создаём файл `~/.config/autostart/gocryptfs.desktop`.

```ini
[Desktop Entry]
Exec=gocryptfs --extpass="kwallet-query -f GoCryptFS -r Common kdewallet" /data/vault/encrypted /data/vault/VAULT
Name=Mount GoCryptFS Vault
```

или

```ini
[Desktop Entry]
Exec=gocryptfs --extpass="secret-tool lookup server GoCryptFS user Common" /data/vault/encrypted /data/vault/VAULT
Name=Mount GoCryptFS Vault
```