# Слияние карточки задачи и обновление API-справочника

Три PR #1 смёржены 1 декабря 2026 в 23:51 МСК. Каждый merge commit сохраняет дерево опубликованного task-layout-sharing-20261201-r2; перед слиянием повторно прошли 126 web и 25 UI kit тестов. GitHub CI для этих PR не был настроен (0 statuses/check runs); проверка опирается на локальные тесты и сравнение деревьев, а не на заявленный CI.

| Репозиторий | Основная ветка | Merge commit |
| --- | --- | --- |
| allown_ui | `main` | `6848bb69ecafe123f21ca84e5cf8424ba9ec8b3b` |
| allown_web | `import/current-workspace` | `55ddbcd4f98a487e859364db60811387c949ee11` |
| allown_docs | `main` | `5562911b2226a167f37287f86b81fd0f04d1b40a` |

Это последующее решение заменяет прежнюю запись «PR открыты / merge не выполнялся» в отчёте r2. Теги и исходные feature-ветки сохранены. Повторный deployment приложения для merge не потребовался: исходники не менялись.

## API и руководство

[Руководство по ссылкам и тегам](../api/task-links-and-tags.md) описывает канонический UUID, browser-route workspace query, членство, переключение cookie-сессии с CSRF, привязанный контекст Bearer-токенов, назначения tagIds, OR-фильтр тегов и отмену массового удаления.

Подготовлен OpenAPI 0.9.1 для работающего backend 0.8.9: 90 операций, включая четыре уже опубликованных метода каталога тегов, Task.tags, UUID-пример и описание постоянной браузерной ссылки. В старом публичном справочнике было 86 операций и не было тегов. Новых HTTP-маршрутов и полей payload не добавлено; Go-код, миграции и серверный бинарник не меняются.

Контракт проходит разбор YAML/JSON, разрешение 358 ссылок и проверку уникальности 90 operationId. Landing: 24/24 теста, typecheck и build. Новый полный Go-набор не запускался для этой документационной правки; известные прежние результаты серверного набора сохранены в отчёте тегов, не объявляются полностью зелёными.

## Публикация справочника — 2 декабря 2026

[API-справочник](https://allown.ru/docs/api/) и [OpenAPI JSON](https://allown.ru/docs/api/openapi.json) обновлены до контракта **0.9.1, 90 операций**. Новый landing запущен 2 декабря в 00:11:53 МСК. Браузер по публичному адресу прошёл **50 проверок на 1440/390/320 px**: точные хэши HTML/JS/CSS/JSON, 90 операций и provenance, параметры tagId, описание постоянной ссылки и workspace, работа навигации/Back, модели авторизации, фокус/Escape, локальные шрифты и границы окна. Ошибок страницы и запрещённых запросов нет. Try It выполнил только явно нажатый анонимный GET session с ожидаемым 401; записи в API не выполнялись, тестовые записи и сессии не создавались.

| Источник | Коммит |
| --- | --- |
| Landing | `cb130db9ce72926d3f376a428971d0bbdf216dc4` |
| Backend contract | `5019fb9a1ee738cfe0fee1e85a932b769aacfe00` |
| UI kit | `639bacefd468acd16641007df834e44a414f24c2` |
| Серверный runtime, без изменений | `ab1c8b8270637fd5c5458c3bdc505c268b1f609c` |

Документационные PR также приняты: [docs #2](https://github.com/serk87/allown_docs/pull/2) → `1953b5a819f40ee5d0ed7cbeb68ad4b98b0a9a2d`, [backend #1](https://github.com/serk87/allown_backend/pull/1) → `eb64892c5ed53f8e66446adb25cd2bc419ec473e`, [landing #1](https://github.com/serk87/allown_landing/pull/1) → `b9c7144e40ba7ccb42838f891e97793021823923`. Backend принят в его фактическую основную import/current-workspace; landing/docs — main. Итоговые деревья равны проверенным source commits. Ветви и старые release-теги сохранены.

Архив `task-links-tags-api-reference-20261202-r1.tar.gz`, 5 790 539 байтов, SHA-256 `f01300439b2d2cc90eb1a7cabbc6bdf1d10c55a4f34fc3b4a0cbf69bf7246b31`. Он содержит 52 публичных статических файла, nginx-конфигурацию и metadata. Изменились только четыре файла внутри docs/api; остальные **48 файлов и nginx совпали побайтно**. Развёрнут только landing-web с прежним образом `sha256:4e741c72fcb36e11e074ecd751cf1476dc44c500b2e0d5403dd8a75429e63c32` и новыми read-only mounts. Новый контейнер `1a00ed9968a15d52453d5d77ade713a35f5523e7a57ae5d03af9ee12b7a15013` healthy. Все **12 остальных контейнеров**, включая app-web, API и legacy-admin, сохранили ID, image, startedAt и состояние. Все **25 checksum миграций** и production-флаги сохранились. Свободно 13710479360 байт и 3456039 inode.

До замены отдельно доказано, что Compose выбирает только canonical landing, исключая legacy-admin с прежними service-метками. Deployment helper `babdbe85bb035406e2e565bd54ba6178fb02a6491065c021bf22e843555a0850` прошёл независимое ревью; scoped rollback проверен в локальной модели с отсутствующим target и с временными old/new контейнерами, неизвестные ресурсы отклоняются до удаления. Старый статический release сохранён. Для возврата используются три исходных Compose-файла из preflight, без override f01300439b2d2cc9, `up -d --no-deps --no-build --pull never --force-recreate landing-web` и повторные health/asset checks. Image, API и данные при таком возврате сохраняются. Откат не потребовался.

Доказательства вне Git: `output/task-layout-sharing-20261201/api-docs-release/qa/` (preflight/postflight, состав Compose, doc-only proof, source audit и final-production-proof), `published-qa/report.json`, screenshots и `github-merge-results.json`. Credentials и разрешённые Compose-конфиги не выгружались. Живые OAuth-провайдеры, реальные токены пользователей и новые серверные записи этим статическим smoke не проверялись.

Commit/push: исходники контракта, справочника и руководства сохранены и отправлены в GitHub. Merge: три исходных PR и документационные дополнения приняты в основные ветки. Deploy: статический справочник опубликован; runtime приложения и API сохранились.

