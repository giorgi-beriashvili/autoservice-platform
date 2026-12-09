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