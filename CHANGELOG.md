# Changelog

Изменения форка относительно базового `Untru/ibcmd-rs` (`v0.4.1`).

## [0.4.6] - 2026-12-07
- Расширена поддержка заимствованных объектов в расширениях `.cfe`: все универсальные блоки (`ManagerModule`, `ObjectModule`, `RecordSetModule`, `ValueManagerModule`, `CommandModule`, `Module`, `Predefined`, `Flowchart`, `Template`, `Help`, `Style`, `WsDefinitions`, `Package`, `Schedule`, `SettingsStorage.ManagerModule`) сопоставлены с полным перечнем видов метаданных 1С (`properties.rs`, `BLOCK_STATE_ORDER` в `project.rs`).
- Добавлен обобщённый каталог из 289 свойств метамодели 1С (`metamodel_properties.rs`, извлечён из EDT-метамодели `metamodel.jsonl`) как двусторонний fallback в `meaning` и `guid_for` для всех видов кроме `Configuration` (включая `Catalog.DefaultObjectForm`, `InformationRegister.DefaultRecordForm`, `CommandGroup.Category` и все остальные контролируемые свойства).

## [0.4.5] - 2026-12-07
- Добавлено общее аддитивное дозаполнение legacy-индексов (`object_refs`, `metadata_object_refs`, `form_object_refs`, `type_index`, `dcs_type_index`, пересборка `moxel_generated_types`/`form_object_ref_index`) из версионно-независимого `ModelExport::names()` (`backfill_legacy_indexes_from_model`), закрывающее все старые `object_code` и обёртки дочерних элементов для СКД, схем бизнес-процессов (`Flowchart.xml`), форм и макетов без влияния на новые форматы.
- Определение `Task.*.AddressingAttribute.*` в `standalone_child_reference` переведено на UUID коллекции `e97c0570-251c-4566-b0f1-10686820f143` (независимо от версии обёртки `{3,{27,…}}` vs `{4,{27,…}}`), а в `RAW_GENERATED_TYPE_SCHEMAS` добавлен `Task` `object_code = 31` для `--legacy-export` и `.cfe`.
- В декодировании и компиляции `Configuration.xml` (`refs.rs`, `configuration_properties_evidence.rs` и `metadata_model/root`) поддержаны поле `19` (`ObjectAutonumerationMode`: `0` <-> `AutoFree`, `1` <-> `NotAutoFree`), fail-closed валидация поля `21` (`DefaultRunMode`: `0`/`1`) и `<DefaultConstantsForm>` из второго UUID секции `9fcd25a0-…` (`CommonForm.*`).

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
