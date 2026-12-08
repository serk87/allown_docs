# Пагинация задач — выпуск 2026-12-08

Опубликован релиз `task-pagination-20261208` на https://allown.ru/app/. Backend 0.8.13, web 0.5.12, UI kit 0.1.5.

## Поведение

Таблицы «Мои задачи», «Все задачи» и проекта загружают по 25 строк. Внизу показаны диапазон, total и кнопки страниц. Фильтры/сортировка/создание сбрасывают страницу; realtime обновляет текущую. После удаления последней страницы сервер возвращает последнюю существующую. При ошибке не показываются устаревшие totals. Выбор для массовых действий очищается при смене страницы; открытая карточка сохраняется, закрытая новая задача повторно не открывается.

Сервер принимает необязательные page/pageSize на `/api/tasks/search`, валидирует диапазоны, применяет фильтры и ACL до count/limit. Count и строки читаются в read-only repeatable-read транзакции; порядок заканчивается уникальным ID. TaskSummary сохраняет отсутствие описаний. Старые запросы без page/pageSize остаются полными; доска/календарь/timeline и выбор задач цикла не ограничены страницей таблицы. Миграций и включения seed/dev auth нет.

`Pagination` экспортируется из @task-tracker/ui; русские/английские labels, клавиатура, disabled и узкая раскладка. Отдельные stories используют тот же компонент/пример, что Docs и Overview.

## Проверки

- 150 web-тестов и production build; UI kit 27 тестов, typecheck, пакет, сохранение внешних шрифтов и Storybook build. Проверены 6 browser views, клавиатура и 390px. Чистая сборка выполнена из SHA пяти соседних репозиториев, включая admin.
- API: search/tasks/projects/permissions и vet. Новый тест на отдельной tmpfs PostgreSQL подтвердил 53 задачи → 25/25/3, отсутствие дублей/пропусков, поиск по описанию, пустой результат, clamp после удаления, scoped totals участника/владельца/токена.
- Изолированный browser flow использовал production web bundle, настоящие task handlers/repository и отдельную PostgreSQL. Startup auth/workspace данные и realtime-событие задавались тестовым harness. Проверены 25/25/3, поиск/очистка фильтра/пустой результат и переход со страницы 3 на 2 после удаления последних трёх задач. В production этот harness отсутствует (проверен бинарник).
- Независимый review: три P2 исправлены одним проходом с RED→GREEN — A→B→A, повторное открытие созданной задачи, старый total после ошибки. Повторный review не запускался.
- Старый TestRepositoryAppliesProjectAccessScopeIntegration ожидает удалённые demo-данные и падает FK-ошибкой также на исходном f1bd5cc; не менялся. Четыре прежних API-token падения полного Go-набора не затрагивались/не перезапускались. Полный Go-набор не объявляется зелёным.
- Отдельные тестовые контейнеры, схемы, приватные файлы и локальный harness удалены; пользовательские записи не менялись.

## Commit / push / deploy

Ветки `feat/task-pagination-20261208` опубликованы без merge в main/dev; локальные/удалённые SHA совпадают:

- Backend [db7f19210155c2baff1b61729df95f13f5640511](https://github.com/serk87/allown_backend/commit/db7f19210155c2baff1b61729df95f13f5640511).
- Web [39b9c9a180de2a81a499732b7aa2c2cb3fe33e2d](https://github.com/serk87/allown_web/commit/39b9c9a180de2a81a499732b7aa2c2cb3fe33e2d).
- UI [9c1c714a3ef57f169f21c1fba0353eeb1334f176](https://github.com/serk87/allown_ui/commit/9c1c714a3ef57f169f21c1fba0353eeb1334f176).
- Docs snapshot `d16b4791d33f58c586281880cb28ce877c224416`; итоговый отчёт добавлен следующим коммитом. Admin `ab7125a9ada641b2d15b7db31dc5bd42cd3e5305` не менялся.

Архив SHA256 `c1d742ceeba93e9831b1856142ced3372e1f09cd9ca72e72a29d2a8613656f09`. Guarded deploy проверил baseline, capacity (более 12 ГиБ), схему, flags и старые контейнеры, хеш API binary и HTTP-хеши изолированного web. В журнале подтверждён запуск новых API/web:

- API `719c07d0cd7a6600e57fdcea1f626f689e514e22ddec868dd9613dd2deb6fa46`, image `sha256:286b592983c69b6af1cd11aa713c795f324794ab9426ae1dc7ffb094794ee76a`.
- Web `0493fde03ade1e291d9c84cde96c155e6930b731b8cfe1f79ccb8a8d8cb92c1f`, image `sha256:99d908093e7ea9867799a7d12777616304058206f3e0debac48115bbc3be91dc`.

Публичный HTTPS подтвердил exact sourceCommits/release.json, хеши всех 58 файлов (включая 54 шрифта), gzip CSS/JS и анонимный browser без JS-ошибок. Публичный API отвечает: auth/methods 200 (чтение БД), tasks без сессии 401 как ожидается. Открытую вкладку нужно обновить для нового клиента.

## Границы проверки

Автоматическая проверка безопасности отклонила создание QA-записей в production и копирование тестовых сессий; команда не выполнилась. Вместо этого полный сценарий проверен на изолированном стенде с отдельной БД и локально созданными тестовыми credentials. Пользовательские сессии и содержимое задач не читались. Авторизованный бизнес-сценарий непосредственно в production не проверялся.

После запуска сервисов частный маршрут до 172.16.0.61 перестал отвечать: SSH reset/timeout ещё при banner exchange, HTTP health по частному адресу также timeout. Публичные сайт/API при этом доступны. Поэтому итоговый Docker health/снимок прочих контейнеров/послерелизный capacity и конечный серверный deployment-proof не получены. Не утверждаем успешность этих недоступных проверок. Зависший локальный SSH-клиент остановлен; опубликованные сервисы не останавливались.

Каталог `/srv/task-tracker/releases/task-pagination-20261208`. Старые контейнеры подготовлены под именами `task_tracker_mvp-api-1-before-task-pagination-20261208` и `task_tracker_mvp-app-web-1-before-task-pagination-20261208`; guarded script предусматривает откат. Для ручного отката после восстановления частного доступа проверить фактические ID/health, затем остановить новые API/web и вернуть прежние имена сохранённым контейнерам. БД/схему для отката не менять.

Доказательства: `output/task-pagination-20261208/release/final-verification.json`, `release/deploy.log`, `public-static.json`, `public-browser.json`, `api-integration.log`, `isolated-browser.json`, `storybook-check.json`, `stand-cleanup.json`.
