# Установка и проверка файла / Install and check the file

## RU

1. Скачайте [TempCleaner.exe](https://github.com/kinogrant/TempCleaner/releases/latest/download/TempCleaner.exe) — только со страницы [Releases](https://github.com/kinogrant/TempCleaner/releases).
2. Windows может показать «Система Windows защитила ваш компьютер». Так SmartScreen реагирует на программы без цифровой подписи и без «репутации» у Microsoft — само по себе это не значит, что в файле вирус.
3. Сверьте контрольную сумму с файлом `TempCleaner.exe.sha256` из того же релиза (PowerShell в папке с файлом):
   ```powershell
   (Get-FileHash .\TempCleaner.exe -Algorithm SHA256).Hash
   ```
   Строки должны совпасть (регистр букв не важен). Затем «Подробнее» → «Выполнить в любом случае».
4. Выберите настройки и нажмите «Установить». Права администратора не нужны.
5. Значок появится рядом с часами, виджет — на панели задач. Если значок спрятан под «^»: «Параметры → Персонализация → Панель задач → Другие значки в трее → TempCleaner → Вкл.»

Без установки: `TempCleaner.exe --portable`. Удаление: «Параметры → Приложения → Установленные приложения → TempCleaner → Удалить». Не отключайте SmartScreen и антивирус ради этой программы.

## EN

1. Download [TempCleaner.exe](https://github.com/kinogrant/TempCleaner/releases/latest/download/TempCleaner.exe) — only from the [Releases](https://github.com/kinogrant/TempCleaner/releases) page.
2. Windows may show "Windows protected your PC". SmartScreen does this for apps without a code-signing certificate and without an established reputation with Microsoft — by itself it does not mean the file is a virus.
3. Compare the checksum with `TempCleaner.exe.sha256` from the same release (PowerShell in the file's folder):
   ```powershell
   (Get-FileHash .\TempCleaner.exe -Algorithm SHA256).Hash
   ```
   The strings must match (letter case does not matter). Then "More info" → "Run anyway".
4. Choose the settings and click "Install". No admin rights needed.
5. The icon appears next to the clock and the widget on the taskbar. If the icon is hidden under "^": Settings → Personalization → Taskbar → Other system tray icons → TempCleaner → On.

Run without installing: `TempCleaner.exe --portable`. Uninstall: Settings → Apps → Installed apps → TempCleaner → Uninstall. Do not turn off SmartScreen or your antivirus for this app.
