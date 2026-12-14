# Парижская коммуна — Удалёнка

Репозиторий проекта централизованного администрирования Windows.

## Структура исходного архива
Полный исходный пакет подготовлен отдельно как `ParisCommuneRemote_GitHubActions_v10.zip`.
Ожидаемая структура после импорта: `ParisCommuneRemote/ParisCommuneRemote.sln`.

## Сборка
После импорта каталога `ParisCommuneRemote` GitHub Actions автоматически выполнит restore, build и публикацию Windows Client и Desktop Agent для win-x64.

**Важно:** наличие workflow само по себе не означает, что исходники уже импортированы или что сборка прошла успешно.
