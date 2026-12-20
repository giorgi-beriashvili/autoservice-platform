# Progress

## 2026-10-09
- ✅ Модель Service, миграции, админка
- ✅ ServiceSerializer, ServiceViewSet
- ✅ Следующий шаг: Router + URL-ы

## 2026-10-11
- ✅ Добавил фильтрацию через django-filter (is_active, price)
- 📝 Решение: django-filter вместо ручного get_queryset — экономит код, валидация из коробки
- ✅ Следующий шаг: поиск, сортировка, пагинация

## 2026-10-29
- ✅ Создана модель `Booking` (записи).
- ✅ Настроена валидация пересечения времени (защита от дублей).
- ✅ Добавлена автоподстановка клиента (`perform_create`) и цены (`save()`).
- ⬜ Следующий шаг: Логика свободных слотов (какие окна свободны).

## 2026-12-08
- ✅ Написал `services/permissions.py`: класс `IsOwnerOrReadOnly`, подключён к `ServiceViewSet`.
- ✅ Проверено вручную через Insomnia: без токена 401, клиент 403, владелец 201.
- ✅ Разобрался: `get()` бросает `DoesNotExist`, 401 vs 403, `has_permission` vs `has_object_permission`.
- ⬜ Не проверено: чужой владелец делает PUT/DELETE на чужую услугу (ожидаю 403 от `has_object_permission`).
- ⬜ Следующий шаг: `.gitignore` и `SECRET_KEY` в `.env`, автотест на 403 для клиента, права и изоляция для мастеров и записей.

## 2026-12-09
- ✅ SECRET_KEY вынесен в `.env`, подключён через `env_file` в docker-compose.
- ⬜ Добавить `.env.example` и README.
- ⬜ Вынести DEBUG и ALLOWED_HOSTS в окружение.
- ⬜ Бонус-проверка: чужой владелец делает PUT/DELETE.

## 2026-12-10
- ✅ Добавил `.env.example` в `backend`, чтобы проект можно было запустить на другом устройстве.
- ✅ Поправил `.gitignore`: правило `.env.*` игнорировало и пример, добавил исключение `!.env.example`.
- ⬜ Добавить README.

## 2026-12-12
- ✅ Запустил pytest, 1 из 4 падал: `test_race_condition` (жёсткая дата в прошлом).
- ✅ Заменил жёсткую дату на `now + timedelta(days=1)`, все 4 теста проходят.
- ⬜ Переименовать `test_race_condition` в `test_overlapping_booking_rejected`.
- ⬜ Исправить `test_can_cancel_false_less_than_2_hours` (дата и время от одного datetime).
- ⬜ Тесты на права: клиент получает 403, чужой владелец не меняет чужую услугу.

## 2026-12-13
- ✅ Тест на права: клиент получает 403 при POST /api/services/, услуга не создаётся.
- ✅ Проверил тест на прочность: без `permission_classes` он падает с `Autoservice.DoesNotExist`.
- ⬜ Переименовать `test_race_condition` в `test_overlapping_booking_rejected`.
- ⬜ Исправить `test_can_cancel_false_less_than_2_hours` (дата и время от одного datetime).
- ⬜ Тест: чужой владелец не может изменить или удалить чужую услугу (`has_object_permission`).

## 2026-12-20
- ✅ Тест: чужой владелец не может удалить услугу (404 благодаря изоляции в `get_queryset`).
- ✅ Проверил на прочность: при `all()` тест получает 403 от `has_object_permission`, значит два слоя защиты работают.
- ⬜ Исправить `SECRET_KEY` без `$` в `.env` (предупреждения `tc`, `d2lb`).
- ⬜ Переименовать `test_race_condition`, исправить `test_can_cancel_false_less_than_2_hours`.
- ⬜ Изоляция мастеров и записей, исправить создание записи клиентом.