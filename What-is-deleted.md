# Что удаляется и что нет / What is deleted and what is not

## RU

Каждый пункт можно выключить в настройках.

| Пункт | Папка |
|---|---|
| Временные файлы пользователя | `%TEMP%` |
| Временные файлы Windows | `C:\Windows\Temp` — только ваши файлы |
| Кэш браузеров | Chrome, Edge, Яндекс, Opera, Brave, Vivaldi: `Cache`, `Code Cache`, `GPUCache`, `Service Worker\CacheStorage`; Firefox: `cache2`. Пароли, cookies, история и вкладки остаются |
| Дампы сбоев программ | `%LOCALAPPDATA%\CrashDumps` |
| Системный интернет-кэш | `%LOCALAPPDATA%\Microsoft\Windows\INetCache` |
| Отчёты об ошибках Windows | `C:\ProgramData\Microsoft\Windows\WER\ReportArchive` — только ваши файлы |
| Корзина | выключено по умолчанию |

**Не удаляется никогда** (проверка перед каждым удалением файла): Документы, Рабочий стол, Загрузки, OneDrive, сохранения игр (`Saved Games`, `My Games`), папки Steam, Epic Games и GOG, кэш шейдеров видеокарт (NVIDIA, AMD, Intel, DirectX). Ссылки и junction-папки не проходятся; файлы моложе заданного возраста (по умолчанию 1 час) и открытые файлы пропускаются.

**Только вручную:** сброс кэша шейдеров в карточке «Counter-Strike 2» (после подтверждения) и аппаратное ускорение Discord (одна настройка, есть «Вернуть как было»). Карточки видны, только если эти программы установлены.

**Сеть:** только проверка новой версии на `api.github.com`; обновление скачивается по кнопке и сверяется по SHA-256.

## EN

Each item can be turned off in Settings.

| Item | Folder |
|---|---|
| User temporary files | `%TEMP%` |
| Windows temporary files | `C:\Windows\Temp` — your own files only |
| Browser cache | Chrome, Edge, Yandex, Opera, Brave, Vivaldi: `Cache`, `Code Cache`, `GPUCache`, `Service Worker\CacheStorage`; Firefox: `cache2`. Passwords, cookies, history and tabs stay |
| Application crash dumps | `%LOCALAPPDATA%\CrashDumps` |
| Windows internet cache | `%LOCALAPPDATA%\Microsoft\Windows\INetCache` |
| Windows error reports | `C:\ProgramData\Microsoft\Windows\WER\ReportArchive` — your own files only |
| Recycle Bin | off by default |

**Never deleted** (checked before every file is deleted): Documents, Desktop, Downloads, OneDrive, game saves (`Saved Games`, `My Games`), Steam, Epic Games and GOG folders, GPU shader caches (NVIDIA, AMD, Intel, DirectX). Links and junctions are not followed; files newer than the age limit (1 hour by default) and files in use are skipped.

**Manual only:** shader cache reset in the "Counter-Strike 2" card (asks first) and Discord hardware acceleration (one setting, with "Undo"). These cards appear only if the apps are installed.

**Network:** only a new-version check on `api.github.com`; an update is downloaded when you click and is checked with SHA-256.
