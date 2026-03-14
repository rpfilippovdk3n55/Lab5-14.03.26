# Презентация 
# Лабораторная работа №5 
## Менеджер паролей pass и chezmoi 

Студент: Филиппов Рудольф 
Группа: НБИбд-02-25
Преподователь: Кулябов Дмитрий Сергеевич 
Дата: 13.04.26

# Цель работы 

Изучить: 

- менеджер паролей **pass** 
- систему управления конфигурациями **chezmoi** 
- использование Git для синхронизации настроек 

___

# Менеджер паролей pass 

Pass - стандартный менеджер паролей для Unix.

Особенности: 

- хранение в файловой системе 
- шифрование с помощью GPG 
- простая структура 
- интеграция с Git 

___

# Структура хранилища 

Пример записей: 

example.com.pgp
example.com/user.pgp
user@example.com.pgp
example.com:22.pgp

```код

Структура определяется пользователями. 

___

# Реализация pass 

Основные реализации: 

- pass 
- gopass 

Интерфейсы:

- qtpass 
- webpass
- gopass-ui

___

# Установка pass 

Установка: 
```bash 
sudo dnf install pad pass-otp

```код 

Проверка:
```bash
pass -version 

код

---

# Создание GPG ключа

Просмотр ключей:
```bash
gpg - list-secret-keys

```код

Создание ключа:
```bash
gpg -full-generate-key

```код

---

# Инициализация pass
```bash
pass init

```код

Создаётся каталог:
```bash
~ password-store

```код

---

# Добавление пароля

Добавление:
```bash
pass insert example.com/user

```код

Просмотр:
```bash

pass example.com/user

```код

___
 
# Система chezmoi

chezmoi используется для:

-﻿﻿ хранения dotfiles
-﻿﻿ синхронизации настроек
- ﻿﻿настройки новой системы

# Установка chezmoi
```код
sh-c"$(wget -qO-chezmoi.io/get)"

```код

Проверка:

chezmoi -version

```код
___

# Инициализация

chezmoi init git@github.com:/dotfiles.git

```код

___

# Применение конфигурации

chezmoi diff 
chezmoi apply

```код 

___

# Настройка новой машины

Одной командой:

chezmoi init -apply https://github.com// dotfiles.git

```код 

---

# Вывод

В ходе работы изучены:

- менеджер паролей pass
- шифрование GPG
- система управления конфигурациями chezmoi
- синхронизация через Git

---



