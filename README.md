# Вариант 09: Версионирование и продвижение артефактов

## Архитектура
- **CI/CD**: Jenkins (Pipeline из SCM)
- **Хранилище артефактов**: Локальный Docker Registry (`localhost:5000`) вместо ресурсоёмкого Nexus
- **Стенды**:
  - `app-test` (`http://localhost:8081`) — тестовое окружение
  - `app-prod` (`http://localhost:8082`) — production-окружение

## Принцип работы
1. При выборе `BUILD_AND_TEST` собирается immutable-образ с тегом `VERSION`, пушится в Registry и разворачивается на `test` с проверкой `curl`.
2. При выборе `PROMOTE_TO_PROD` пересборка **не выполняется** — Jenkins забирает из Registry именно тот артефакт, который прошёл тест, и катит его на `prod`.
