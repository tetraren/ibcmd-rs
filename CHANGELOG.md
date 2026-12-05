# Changelog

Изменения форка относительно базового `Untru/ibcmd-rs` (`v0.4.1`).

## [0.4.4] - 2026-12-06
- Добавлен режим `--partial` для `ibcmd-rs cf bootstrap` (`--files`, `--list-file`, `--merge-settings`) для быстрой сборки дельта-контейнеров `.cf` и `.cfe` (Format15) с резолвом всех межобъектных UUID-ссылок по полному дереву XML без компиляции нетронутых объектов.
- Реализован точный скоупинг дочерних форм и макетов внутри затронутых объектов (нетронутые соседние формы/макеты исключаются из дельта-контейнера) и компиляция лёгких корневых модулей/интерфейсов с пропуском `Ext/ParentConfigurations` — патч безопасен даже при объединении без `MergeSettings.xml`.
- Добавлена генерация нативного `MergeSettings.xml` (`AllowMainConfigurationObjectDeletion=false`, `<Version>`/`<Vendor>`, `Configuration/Properties=DoNotMerge`, `DoNotMerge` для технически включённого `DefaultLanguage`, `Form=DoNotMerge` + `FormModule=GetFromSecondConfiguration` при правке только модуля формы).
- Добавлены юнит- и интеграционные тесты (`mssql::partial_cf`, `tests/cf_bootstrap_partial.rs`) и включены в CI-пайплайн `.github/workflows/ci-release.yml`.

## [0.4.3] - 2026-12-05
- Поддержан экспорт staged V68-корня `Configuration.xml` с разными полями совместимости (`compat_43 > compat_26`, например `80324`/`80327`) под платформой 8.5.1 (XML 2.21).
- Добавлен `<TitleFont>` в порядок дочерних элементов 2.21 для `<PictureField>`.
- Поддержано сохранение висячих ссылок `0:<uuid>` для `v8ui:Picture` в настройках СКД и терминальных макетах областей (`ibcmd-xml`) без ложного отказа как отсутствующего `StyleItem`.
- Поддержан парсинг и обратная упаковка доп. индексов (`AdditionalIndexes.xml`) с незаданной таблицей (`{0}` <-> `<Table/>`).
- Исправлены тестовые импорты/инициализаторы в `external_data_source.rs` и `source_assets.rs` для `cargo test --lib`.

## [0.4.2] - 2026-12-04
- Потоковый экспорт `--stream-stdout` (параллельное декодирование `rayon`, бинарные фреймы `(путь, байты)` и JSON-отчет в `stdout`).
- Поддержка старых форматов CF (< 8.3.27, включая 8.3.10 и `container revision 2`), legacy-ревизий `Configuration.xml`, форм (`Form Attributes`), `MOXCEL`, `Role.Rights`, `CommandInterface`, `ExternalDataSource`, `StyleItem`, `Predefined`, `Interface.bin`.
- Исправления для распаковки полной 1С:ERP и расширений `.cfe`, классификация поврежденных deflate-потоков.
- Обновлены `README.md` и `AUTHORS.md`.
