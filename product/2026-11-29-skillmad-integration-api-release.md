# SkillMad integration API — опубликованный выпуск

Отдельное additive API-дополнение опубликовано на allown.ru после массового удаления. Контракт согласован с владельцем интеграции SkillMad t98; установленный provider 33bfcb7 независимо сверил публичную схему.

Bearer GET /api/auth/session возвращает безопасный tokenContext и capabilities. Email в списке участников раскрывается только management PAT нужной роли, без ограничений team/project и с обоими scopes. POST /api/projects допускает unrestricted write PAT owner/lead; memberIds атомарно добавляет существующим участникам только доступ к проекту. История возвращает initialStatus и statusHistoryComplete по всему сохранённому потоку в одном snapshot с текущей страницей. Отсутствующие/повреждённые события не превращаются в фиктивный planned или полную историю.

Первый provider SkillMad требует product_owner, tasks:read + tasks:write, null teamId/projectId и обе положительные capabilities. Lead не получает обещание полного списка всех проектов. Bearer без cookie не требует CSRF; при наличии session cookie сохранена проверка CSRF. Assignees endpoint не расширялся: транзакционный 201 гарантирует memberIds/grant.

Backend runtime/contract: 5290babf3b3c7024d6a30e09bb44d63ec90cad18.
Отдельный integration commit: 176945824a545d91e1f30826eee4b983786be127.
Второй parent merge: bulk ea8e3e0a42e994c32e1d933264e0cc2960b3c9b7.
Web: 70c8594b3632b97cffecfb606f6d3d1688bfff0f; UI kit: df1051b4b5884d4de8326ec3ae6f736da741c1a8.
Core release: /srv/task-tracker/releases/skillmad-integration-72b9ff23ee7827d6.
Core archive SHA-256: 72b9ff23ee7827d62693ce32b1a93d52166c448071ad214d944e342cb6d9bfaa.

Reference release: /srv/task-tracker/releases/api-reference-f684a8a2bee5a486.
Landing source: 4e191d31c45d9d5542d084b7fd655c6d3d808532.
Reference archive SHA-256: f684a8a2bee5a486b9f1a9afa313954b83100b168d8863a4efafd41ab1f7f5d3.
OpenAPI: https://allown.ru/docs/api/openapi.json
Public SHA-256: 112cc4dc7236d8eaf4253f12306fbc415faa737f6bfecdc71f7c28048ac8899f.
76 операций, 54 пути, 246 внутренних разрешённых ссылок; байты публичного OAS/JS/CSS совпали с архивом.

Проверено 37 ручных API/SQL сценариев на уже существовавших synthetic участниках и данных: контекст/scopes, условный email, атомарное создание проекта и назначение, отсутствие повышения роли, понижение текущей роли, CSRF, реальные переходы статусов и все cursor-страницы, legacy без начального события, повреждённые поля и case-folded aliases за пределами страницы. Исходное событие и роль восстановлены. Новые tests/fixtures не создавались. Сборки API/worker/web/reference, типы и vet прошли.

Независимые Sol-ревью закрыли R1/S1/R2, проверили merge, фактические архивы и release helpers. Точный новый Docker-образ подтвердил context/email/memberIds/assignee/history, очистку собственного проекта/токена и прежние bulk/checklist/PAT сценарии. Публичный Chrome: приложение 16/16, reference 37/37 на трёх размерах окна, без запрещённых запросов и page errors.

Миграции/DDL не запускались, 22 контрольные суммы неизменны; seed/dev/migrations flags false. API/app-web и затем только landing-web обновлены; остальные ID/images/StartedAt сохранены. После выпуска свободно 13.13 GiB. Guarded rollback Compose сохранён в release-каталогах. Временные собственные API/Vite/PG/том/сеть/туннель и приватные synthetic-конфигурации удалены. Production-задачи/проекты не изменялись для функциональной QA.

t98 получил финальный release callback с backend/release/OAS SHA и независимо подтвердил публичный контракт. Реальный пользовательский токен не запрашивался; подключение пользователя в SkillMad не сохранялось и его живой обмен данными не заявляется. Push/tag/merge в main не выполнялись.
