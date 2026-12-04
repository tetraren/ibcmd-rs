# Changelog

Изменения форка относительно базового `khorevaa/ibcmd-rs` (`v0.4.1`).

## [0.4.2] - 2026-12-04
- Потоковый экспорт `--stream-stdout` (параллельное декодирование `rayon`, бинарные фреймы `(путь, байты)` и JSON-отчет в `stdout`).
- Поддержка старых форматов CF (< 8.3.27, включая 8.3.10 и `container revision 2`), legacy-ревизий `Configuration.xml`, форм (`Form Attributes`), `MOXCEL`, `Role.Rights`, `CommandInterface`, `ExternalDataSource`, `StyleItem`, `Predefined`, `Interface.bin`.
- Исправления для распаковки полной 1С:ERP и расширений `.cfe`, классификация поврежденных deflate-потоков.
- Обновлены `README.md` и `AUTHORS.md`.
