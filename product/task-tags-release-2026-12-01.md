# Выпуск тегов задач — 1 декабря 2026

Поддержка тегов опубликована на [allown.ru/app/](https://allown.ru/app/) по запросу пользователя «релизь». Обновлены только API и app-web. Новые контейнеры запущены 1 декабря в 22:34 МСК; оба healthy.

Доступны создание, переименование и удаление тегов пространства с подтверждением, назначение нескольких тегов задаче, снятие назначений и фильтрация. Копирование сохраняет теги. Переименование обновляет названия во всех связанных задачах; удаление тега сохраняет сами задачи. Контракт и ограничения описаны в [спецификации](task-tags-2026-12-01.md).

## Исходники и публикация

Сборка выполнена из чистых checkout фиксированных локальных коммитов в `output/task-tags-20261201/`. Исходные checkout и незавершённые изменения сохранены.

| Компонент | Версия | Коммит |
| --- | --- | --- |
| backend | 0.8.9 | `ab1c8b8270637fd5c5458c3bdc505c268b1f609c` |
| web | 0.5.6 | `074d44449663fe6050bd5fd377f21713a36c0ee7` |
| UI kit | 0.1.1 | `3d8f849bc0ef384029665015a9147afc0334e943` |
| docs на момент сборки | — | `898cb4c673210b097a6af7920bc1261ebcae22df` |
| admin в release assembly | 0.1.0, без изменений | `372c8b9059a92095d35cf7bf8a2f5629587df4e1` |

Commit: исходники сохранены локально в ветках `feature/task-tags-20261201`; этот отчёт добавлен отдельным последующим docs-коммитом. Push, merge и Git-теги не выполнялись. Deploy: выполнен и проверен на production. Значение `task_id` равно `null`.

Release ID: `task-tags-20261201-r1`. Серверный каталог: `/srv/task-tracker/releases/task-tags-238df476e331b344`. Опубликованный [release.json](https://allown.ru/app/release.json) совпал с артефактом по SHA-256. Общий старый symlink `current` не является источником фактической версии; используй release.json и образы активных контейнеров.

| Артефакт | SHA-256 |
| --- | --- |
| Архив API, migrator и web dist, 11 863 766 байт | `238df476e331b3449a5dee48cf5c14795de1bf8bf7120eded0270aa5e6868cc5` |
| Producer `pack-tags.py` | `a2187553ea2d677aa545cc3d4965086ea7c7a436db2feb1e4679315ced37311e` |
| Deploy helper `deploy-tags.py` | `7587d3f618139a9fd9dc4471fd13401a65d1cb2cdb38115ae4bdc285081aa410` |
| Published QA helper `published-qa.py` | `886942acbc9590f96becefe5923ba02a49f0a73d8f2b7d719c22ed8f55b93bc1` |
| Независимое ревью выпуска | `70444e9f5a982de8668335b15a4349fb8580ddb16c6290ed3812ed977d86540a` |

| Сервис | Container ID | Image ID |
| --- | --- | --- |
| API | `d406e8d819bd63b9882e04c232aeeee642e8ef800ad1e2b0f60998338f322da5` | `sha256:dd2f664473481202fa540b4596338a07f434019f6c417794588839fef3d42c34` |
| app-web | `64e1612716e668743e378a9a598755ef91cd85a91283d463a6c74988dec0b00e` | `sha256:719479da97467aa0e3bee795e727a12245635580606e23aea09dcacf570befc4` |

## Миграция и данные

До изменения схемы создана резервная копия `/srv/task-tracker/backups/task-tags-238df476e331b344/database.dump`: 149 278 байт, SHA-256 `6d698d7944cb8351c312ab72b915a4e20cd0cbe5cebcb139903cff788015216a`. Восстановление проверено в отдельном PostgreSQL без сети и опубликованных портов. Дамп и metadata остаются на сервере с правами 0600 в приватном каталоге; локально получены только технические доказательства.

Старый API остановлен до DDL. Выделенный migrator применил `0025_task_tags.sql`, SHA-256 `563c7477dd7d67cb6c7315b36835921a1f02435564c30533b6042365de3c809c`. Все checksum миграций 0001–0024 совпали до и после выпуска. В работающем API `RUN_MIGRATIONS=false`, `SEED_DEV_DATA=false`, `ENABLE_DEV_SESSION=false`.

Landing, admin, worker, Redis и PostgreSQL сохранили container/image IDs и время запуска. Всего работают семь контейнеров. Существующий завершённый цикл сохранён; несогласованных связей пространства/проекта/цикла не обнаружено. После выпуска и QA свободно 12,806 GiB и более 3,45 млн inode. Пользовательские проекты для тестирования не использовались.

После попытки миграции возвращать старый API, способный записывать данные по прежней схеме, запрещено. Способ восстановления — исправление вперёд на основе candidate и подтверждённой цепочки из 25 миграций. При неопределённой схеме API должен оставаться остановленным до ручного восстановления; автоматическое восстановление старого дампа поверх новых пользовательских записей не выполняется.

## Проверки выпуска

- Независимое ревью проверило точные исходники helpers, архив, статические Linux/amd64-бинарники, встроенные миграции, исходные SHA, runtime flags и ограничения сервисов. Открытых critical/important замечаний нет.
- На сервере кандидат проверен до замены API в отдельной БД и внутренней сети, с новыми синтетическими учётными данными. Применён переход 24 → 25 теми же образами. Прошли CRUD тегов, Unicode/дубли, назначение/очистка/поиск/копирование, история, запрет null, чек-листы и жизненный цикл цикла. Созданные rehearsal-ресурсы удалены с проверкой владения. Production-БД и её environment в rehearsal не использовались.
- Опубликованная сборка прошла **30 проверок**: hash HTML/JS/CSS/release.json, создание и дубли без потери ввода, назначение двух тегов, сохранение после reload, переименование со стабильным ID, чтение вторым аккаунтом, копирование и запрет доступа к чужому проекту, фильтр, снятие отдельного тега, подтверждение удаления, сохранение задач после удаления и окно 390 px. Ошибок страницы нет.
- Для браузерной проверки созданы отдельное пространство, два синтетических пользователя и временные сессии. Публичные HTTPS API-запросы выполнялись через серверный relay; токены и CSRF оставались на сервере. WebSocket в этом прогоне не использовался; межаккаунтный realtime проверен локально на тех же коммитах, а не заявляется проверенным публичным WebSocket-прогоном.
- Первый QA-прогон остановился из-за попытки тестового helper разобрать текстовый 404 как JSON. Helper исправлен, первая фикстура удалена. Повторный прогон на новой фикстуре прошёл 30/30. После него удалены только созданное пространство и два пользователя; сессии отозваны, файл credentials удалён, приватный QA-каталог пуст.
- Финальная проверка подтвердила 200 health API, 401 для анонимного `/api/tags`, точное совпадение публичного release.json, healthy новых контейнеров, неизменность остальных пяти контейнеров и цепочки миграций.

Технические артефакты сохранены в `output/task-tags-20261201/release/qa/`: `runtime-release-proof.json`, `published-browser/report.json`, снимки desktop/mobile, `published-cleanup.json`, `final-production-inventory.json`, `public-postflight.json`, `release-review.md` и журналы. Секреты и дампы в Git не добавлялись.

## Локальные проверки и оставшиеся падения

Подробности локальной проверки — в [отдельном отчёте](task-tags-2026-12-01-verification.md). Новые серверные сценарии тегов: 58/58; UI kit: 22/22, типы, библиотека и Storybook; отдельные stories: 10/10; сквозной локальный браузер: 23/23. Production-сборки web/API и API vet, worker tests/build проходят; 359 ссылок OpenAPI разрешаются.

Полный API-набор: 292 проходят, **40 прежних падений**; baseline: 234 проходят и те же 40 падений. Полный web-набор: 108 проходят, **два прежних падения**; baseline: 96 проходят и те же два. Новых падений нет; общие наборы не объявляются полностью прошедшими.

Прежние web-падения в `App.test.tsx`:

- `renders compact workspace settings and keeps deletion in the overflow menu`
- `refreshes the table and selected drawer when a task realtime event arrives` — проверяет устаревшее точное число WebSocket-соединений.

Прежние API-падения, подтверждённые сравнением baseline/final в `qa-backend/comparison.json`:

```text
comments/TestRepositoryCreatesCommentAndWritesPrivacySafeEventIntegration
comments/TestRepositoryHonorsProjectScopeIntegration
events/TestReplayRepositoryFiltersEventsByTokenProjectScopeIntegration
exports/TestRepositoryCreatesAndListsExportJobsIntegration
httpapi/TestRouterMountsTokenCreateRoute
imports/TestRepositoryCreatesAndListsImportJobsIntegration
milestones/TestRepositoryCreatesMilestoneAndWritesEventIntegration
milestones/TestRepositoryCreatesReleaseAndWritesEventIntegration
milestones/TestRepositoryRejectsReleaseForMilestoneInAnotherProjectIntegration
projects/TestDeleteProjectCascadeIntegration
projects/TestDeleteProjectPermissionAndRollbackIntegration
projects/TestDeleteProjectRechecksMembershipAndPreservesSharedWorkflowIntegration
projects/TestDeleteProjectRejectsExistingForeignWorkspaceIntegration
projects/TestNotificationGeneratorWaitsForDeletionIntegration
savedviews/TestRepositoryCreatesSavedViewAndWritesEventIntegration
savedviews/TestRepositoryListsSeededSavedViewsIntegration
tasks/TestCopyAtomicCrossTeamAndAccessIntegration
tasks/TestRepositoryAllowsAnyWorkflowStatusTransitionIntegration
tasks/TestRepositoryAppliesProjectAccessScopeIntegration
tasks/TestRepositoryAssignsTaskToCycleIntegration
tasks/TestRepositoryClearsTaskAssignmentAndDueDateIntegration
tasks/TestRepositoryCreatesTaskAndWritesEventIntegration
tasks/TestRepositoryDeletesTaskSoftlyAndWritesEventIntegration
tasks/TestRepositoryDoesNotExposeAssigneeOutsideWorkspaceMembershipIntegration
tasks/TestRepositoryNoopUpdateDoesNotWriteEventIntegration
tasks/TestRepositoryReadsSeededTasksIntegration
tasks/TestRepositoryReadsTaskDetailByKeyIntegration
tasks/TestRepositoryRejectsAssignmentOutsideWorkspaceIntegration
tasks/TestRepositorySearchesAndFiltersTasksIntegration
tasks/TestRepositoryUpdatesTaskAndWritesEventIntegration
tasks/TestRepositoryUpdatesTaskAssignmentAndDueDateIntegration
tokens/TestHandlerCreatesToken
tokens/TestHandlerRejectsDeveloperTokenCreation
tokens/TestHandlerRevokesToken
tokens/TestRepositoryCreatesTokenAndReturnsPlainValueOnceIntegration
tokens/TestRepositoryResolvesBearerTokenSessionIntegration
tokens/TestRepositoryRevokesBearerTokenIntegration
webhooks/TestRepositoryCreatesSubscriptionAndQueuesMatchingEventsIntegration
webhooks/TestRepositoryListsUpdatesAndRevokesSubscriptionsIntegration
workspaces/TestRepositoryDeletesWorkspaceCascadeAndMovesOwnerSessionIntegration
```
