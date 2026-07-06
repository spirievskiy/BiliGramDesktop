# BiliGram

![BiliGram Лого](.github/BiliGram.png) ![BiliChan](.github/BiliChan.png)

[ [English](README.md)  | Русский ]

## Функции и Фишки

- Полный режим призрака (настраиваемый)
- История удалений и изменений сообщений
- Кастомизация шрифта
- Режим Стримера
- Локальный телеграм премиум
- Переводчик
- Превью медиа и быстрая реакция при сильном нажатии на тачпад (macOS)
- Улучшенный вид

И многое другое. Посмотрите нашу [Документацию](https://docs.biligram.one/desktop/) для более подробной информации.

<h3>
  <details>
    <summary>Превью</summary>
    <table>
      <tr>
        <td><img src='.github/demos/demo1.png' width='268' alt='Preferences'></td>
        <td><img src='.github/demos/demo2.png' width='268' alt='BiliGram Options'></td>
        <td><img src='.github/demos/demo3.png' width='268' alt='Message Filters'></td>
      </tr>
      <tr>
        <td><img src='.github/demos/demo4.png' width='268' alt='Appearance'></td>
        <td><img src='.github/demos/demo5.png' width='268' alt='Chats'></td>
      </tr>
    </table>
  </details>
</h3>

## Установка

### Windows

#### Официальная версия

Вы можете скачать готовый бинарный файл со вкладки [Releases](https://github.com/BiliGram/BiliGramDesktop/releases) или из
[Телеграм канала](https://t.me/BiliGramReleases).

#### Winget

```bash
winget install RadolynLabs.BiliGramDesktop
```

#### Scoop

```bash
scoop bucket add extras
scoop install biligram
```

#### Сборка вручную

Следуйте [официальному руководству](https://github.com/BiliGram/BiliGramDesktop/blob/dev/docs/building-win-x64.md), если
вы хотите собрать BiliGram сами.

### macOS

#### Официальная версия

Вы можете скачать подписанный пакет со вкладки [Releases](https://github.com/BiliGram/BiliGramDesktop/releases).

#### Homebrew

```bash
brew install --cask biligram
```

### Arch Linux

#### Из исходников (рекомендованный способ)

Установите `biligram-desktop` из [AUR](https://aur.archlinux.org/packages/biligram-desktop).

#### Готовые бинарники

Установите `biligram-desktop-bin` из [AUR](https://aur.archlinux.org/packages/biligram-desktop-bin).

Примечание: данный пакет собирается не нами.

### NixOS

#### Флейк (рекомендуется)

Установите `biligram-desktop` из [ndfined-crp/biligram-desktop](https://github.com/ndfined-crp/biligram-desktop)

#### Nixpkgs

Установите `biligram-desktop` из [nixpkgs](https://search.nixos.org/packages?channel=unstable&show=biligram-desktop)

### ALT Linux

[Sisyphus](https://packages.altlinux.org/en/sisyphus/srpms/biligram-desktop/)

### Gentoo Linux

Инструкцию по установке можно найти в [этом репозитории](https://codeberg.org/OverLessArtem/biligram-ebuild-gentoo).

### Void Linux
Инструкцию по установке можно найти в [этом репозитории](https://codeberg.org/OverLessArtem/biligram-template-void)

### EPM

`epm play biligram`

### Fedora

Из репозитория [RPM Fusion](https://admin.rpmfusion.org/pkgdb/package/free/biligram-desktop/).

```bash
dnf install biligram-desktop
```

### Любой другой Линукс дистрибутив

Flatpak: https://github.com/0FL01/BiliGramDesktop-flatpak

Или следуйте [официальному руководству](https://github.com/BiliGram/BiliGramDesktop/blob/dev/docs/building-linux.md).

### Примечания для Windows

Убедитесь что у вас присутствуют эти зависимости:

- C++ MFC latest (x86 & x64)
- C++ ATL latest (x86 & x64)
- последний Windows 11 SDK

## Пожертвования

Вам нравится использовать **BiliGram**? Оставьте нам чаевые!

[Здесь доступные варианты.](https://docs.biligram.one/donate/)

## Использованные материалы

### Телеграм клиенты

- [Telegram Desktop](https://github.com/telegramdesktop/tdesktop)
- [Kotatogram](https://github.com/kotatogram/kotatogram-desktop)
- [64Gram](https://github.com/TDesktop-x64/tdesktop)
- [Forkgram](https://github.com/forkgram/tdesktop)

### Использованные библиотеки

- [JSON for Modern C++](https://github.com/nlohmann/json)
- [SQLite](https://github.com/sqlite/sqlite)
- [sqlite_orm](https://github.com/fnc12/sqlite_orm)

### Иконки

- [Solar Icon Set](https://www.figma.com/community/file/1166831539721848736)

### Боты

- [TelegramDB](https://t.me/tgdatabase) для получения юзернейма по ID (до закрытия бесплатной версии 2 апреля 2026)
