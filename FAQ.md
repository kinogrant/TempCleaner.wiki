# Частые вопросы / FAQ

## RU

**Безопасно ли удалять временные файлы Windows?**
Обычно да: Windows и программы создают их заново. TempCleaner дополнительно пропускает свежие и открытые файлы и не трогает личные папки, игры и сохранения. Корзина по умолчанию не очищается.

**Чем TempCleaner отличается от CCleaner и BleachBit?**
Он меньше и проще: только временные файлы и кэш, автоматически и в фоне. Не чистит реестр, не показывает рекламу, не требует прав администратора.

**Зачем, если в Windows есть «Контроль памяти»?**
Если встроенного хватает — ставить не нужно. TempCleaner добавляет очистку кэша браузеров, очистку при выключении ПК, счётчик мусора на панели задач и порог «не удалять файлы моложе N часов».

**Как автоматически очищать временные файлы в Windows 10/11?**
Включите очистку при выключении ПК (включена по умолчанию) или по расписанию. Регулярная проверка объёма сама ничего не удаляет.

**Почему браузер после очистки открывается чуть медленнее?**
Он заново скачивает кэш — это несколько секунд.

**Почему SmartScreen предупреждает?**
У файла пока нет цифровой подписи и «репутации» у Microsoft. Скачивайте только с GitHub и сверяйте SHA-256 — см. [[Install-and-check-the-file]].

## EN

**Is it safe to delete temporary files in Windows?**
Usually yes: Windows and apps recreate them. TempCleaner also skips recent and open files and never touches personal folders, games or saves. The Recycle Bin is not emptied by default.

**How is TempCleaner different from CCleaner and BleachBit?**
It is smaller and simpler: temporary files and caches only, automatically and in the background. No registry cleaning, no ads, no admin rights.

**Why use it if Windows has Storage Sense?**
If Storage Sense is enough, you don't need it. TempCleaner adds browser cache cleanup, cleanup at shutdown, a taskbar junk counter and a "keep files newer than N hours" guard.

**How do I clean temporary files automatically in Windows 10/11?**
Turn on cleanup at shutdown (on by default) or a schedule. The regular scan only counts and never deletes.

**Why does the browser start a bit slower after a cleanup?**
It downloads its cache again — a few seconds.

**Why does SmartScreen warn?**
The file is not code-signed yet and has no reputation with Microsoft. Download only from GitHub and compare the SHA-256 — see [[Install-and-check-the-file]].
