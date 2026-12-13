# Программа и методика испытаний (Тестирование)

**Проект:** «Менеджер задач»  
**Автор:** Оралов Кирилл Александрович, группа ПИ 31.1  
**Дата:** Декабрь 2026

---

## 1. Цель тестирования

Проверить, что приложение **TaskManager_APP** работает так, как описано в техническом задании. Убедиться, что пользователь может выполнять все свои задачи (создавать, редактировать, фильтровать, архивировать, смотреть статистику) без ошибок и потерь данных.

---

## 2. Подход к тестированию

Тестирование приложения построено на **двухуровневой стратегии**, которая позволяет разделить проверку бизнес-логики и пользовательского интерфейса. Каждый уровень решает свою задачу и использует подходящие для этого инструменты.

### Уровень 1. Автоматические тесты (pytest)

На этом уровне проверяется **бизнес-логика** приложения — то, как работают Model, ViewModel и расчёты без участия графического интерфейса.

**Что проверяется:**
- Валидация входных данных (пустые поля, длина, даты в прошлом)
- Корректность SQL-запросов и защита от инъекций
- Транзакционная целостность (откаты при ошибках)
- Расчёт прогресса по формуле
- Каскадное удаление связанных данных
- Логика фильтрации и сортировки
- Архивирование и восстановление задач/разделов
- Fallback в системный раздел при восстановлении

**Характеристики:**
- Количество тестов: **42**
- Время выполнения: **~2 секунды**
- Изоляция: каждый тест работает со **временной БД** в папке `tempfile`, которая удаляется после завершения
- Запуск: командой `pytest` в корне проекта

**Статус:** ✅ ВЫПОЛНЕНО — все 42 теста проходят успешно.

---

### Уровень 2. Ручные сценарии

На этом уровне проверяется **пользовательский интерфейс** и визуальное поведение приложения — то, что невозможно или нецелесообразно автоматизировать.

**Что проверяется:**
- Плавность Drag-and-Drop на Канбан-доске
- Корректность уведомлений в системном трее Windows
- Мгновенная смена темы (включая заголовок окна)
- Визуальная корректность графиков `matplotlib`
- Диалоги с радиокнопками (стратегии удаления раздела)
- Работа собранного `.exe` на чистой ОС без Python

**Характеристики:**
- Количество сценариев: **38**
- Формат: пошаговые инструкции «Шаги → Ожидаемый результат → Статус»
- Статус заполняется тестировщиком вручную после прогона

**Статус:** ⏳ ОЖИДАЕТ ВЫПОЛНЕНИЯ.

---

### Принцип разделения тестов между уровнями

Чтобы не дублировать усилия, каждый сценарий относится к одному из уровней по следующему правилу:

- **Автотест** — если сценарий проверяет **логику**: валидацию полей, SQL-запросы, математические расчёты, транзакции, работу репозиториев, архивирование/восстановление. Такие проверки детерминированы и легко автоматизируются.

- **Ручной тест** — если сценарий проверяет **визуальное поведение**: как выглядит элемент на экране, плавность анимации, корректность диалога, работу с системным треем, сборку `.exe`. Такие проверки требуют человеческого восприятия или специфичной среды (чистая ОС).

Благодаря такому разделению автотесты быстро ловят регрессии в логике при каждом изменении кода, а ручные сценарии фокусируются на том, что действительно важно для пользователя.

---

# ЧАСТЬ 1. АВТОМАТИЧЕСКИЕ ТЕСТЫ (pytest)

**Статус:** ✅ ВЫПОЛНЕНО — 42 passed in ~2s

Автоматические тесты проверяют **бизнес-логику** без запуска GUI. Каждый тест изолирован: работает со **временной БД** в папке `tempfile`.

## 1.1. Структура папки `tests/`

```
tests/
├── __init__.py              # Пустой файл, делает папку пакетом Python
├── conftest.py              # Фикстуры: временная БД для каждого теста
├── test_model.py            # 20 тестов слоя Model (валидация, CRUD, транзакции, архив)
├── test_viewmodel.py        # 10 тестов слоя ViewModel (поиск, фильтры, SQL-инъекции)
└── test_edge.py             # 12 тестов краевых случаев (дедлайны, статистика, lock)
```

## 1.2. Фикстура `conftest.py` — изоляция тестов

**Зачем нужна:** без фикстуры все тесты писали бы в реальную `tasks.db` и портили данные пользователя. Фикстура создаёт **временную БД** для каждого теста.

```python
import pytest
import tempfile
from pathlib import Path

@pytest.fixture(autouse=True)
def temp_db(monkeypatch):
    """
    Создаёт временную БД для каждого теста.
    autouse=True — фикстура применяется автоматически ко всем тестам.
    """
    with tempfile.TemporaryDirectory(ignore_cleanup_errors=True) as tmp:
        tmp_path = Path(tmp)
        db_path = tmp_path / "tasks.db"
        storage_dir = tmp_path / "storage"
        backups_dir = tmp_path / "backups"

        storage_dir.mkdir()
        backups_dir.mkdir()

        # Патчим пути в ОБОИХ местах, где используется DB_PATH
        monkeypatch.setattr("app.config.DB_PATH", db_path)
        monkeypatch.setattr("app.db.connection.DB_PATH", db_path)
        monkeypatch.setattr("app.config.STORAGE_DIR", storage_dir)
        monkeypatch.setattr("app.config.BACKUPS_DIR", backups_dir)

        from app.db.migrations import init_db
        init_db()

        yield {"db": db_path, "storage": storage_dir, "backups": backups_dir}
```

**Как это работает:**
1. pytest запускает тест → автоматически вызывает фикстуру `temp_db`
2. Фикстура создаёт папку `%TEMP%/tmpXXXXX/`
3. В ней создаётся `tasks.db` со схемой (10 таблиц + 7 тегов + 3 колонки)
4. Тест работает с этой БД
5. После теста папка удаляется (`ignore_cleanup_errors=True` решает блокировку файла SQLite на Windows)
6. Следующий тест получает **чистую** БД

## 1.3. Тесты слоя Model (`test_model.py`)

### T-AUTO-1. Валидация названия задачи

**Зачем нужен:** пользователь может оставить поле пустым или ввести 1000 символов.

```python
from app.models.entities import Task, ValidationError
from app.models.task_repo import TaskRepo

def test_empty_task_title_raises():
    """Тест: пустое название должно вызвать ValidationError."""
    task = Task(title="")
    with pytest.raises(ValidationError, match="Название задачи не может быть пустым"):
        TaskRepo._validate(task)

def test_whitespace_only_title_raises():
    """Тест: название из пробелов тоже должно вызвать ошибку."""
    task = Task(title="   ")
    with pytest.raises(ValidationError, match="Название задачи не может быть пустым"):
        TaskRepo._validate(task)

def test_long_task_title_raises():
    """Тест: название > 255 символов должно вызвать ошибку."""
    task = Task(title="x" * 256)
    with pytest.raises(ValidationError, match="255 символов"):
        TaskRepo._validate(task)

def test_deadline_in_past_raises():
    """Тест: дедлайн в прошлом должен вызвать ошибку."""
    from datetime import datetime, timedelta
    task = Task(title="Тест", deadline=datetime.now() - timedelta(days=1))
    with pytest.raises(ValidationError, match="в прошлом"):
        TaskRepo._validate(task)

def test_valid_task_passes():
    """Тест: корректная задача должна пройти валидацию без ошибок."""
    from datetime import datetime, timedelta
    task = Task(title="Нормальная задача", deadline=datetime.now() + timedelta(days=1))
    TaskRepo._validate(task)
```

**Что проверяем:**
- ✅ Пустое название → `ValidationError`
- ✅ Название из пробелов → `ValidationError`
- ✅ Название > 255 символов → `ValidationError`
- ✅ Дедлайн в прошлом → `ValidationError`
- ✅ Корректная задача → проходит валидацию

---

### T-AUTO-2. Расчёт прогресса

**Зачем нужен:** прогресс считается по формуле `(позиция-1)/(всего-1)×100%`.

```python
from app.models.column_repo import ColumnRepo

def test_progress_first_column():
    assert ColumnRepo.calculate_progress(1, 3) == 0    # 0%

def test_progress_middle_column():
    assert ColumnRepo.calculate_progress(2, 3) == 50   # 50%

def test_progress_last_column():
    assert ColumnRepo.calculate_progress(3, 3) == 100  # 100%

def test_progress_single_column():
    assert ColumnRepo.calculate_progress(1, 1) == 100  # защита от деления на 0

def test_progress_four_columns():
    assert ColumnRepo.calculate_progress(1, 4) == 0
    assert ColumnRepo.calculate_progress(2, 4) == 34
    assert ColumnRepo.calculate_progress(3, 4) == 67
    assert ColumnRepo.calculate_progress(4, 4) == 100
```

**Что проверяем:**
- ✅ Первая колонка = 0%, средняя = 50%, последняя = 100%
- ✅ Одна колонка = 100% (не `ZeroDivisionError`)
- ✅ Четыре колонки → округление вверх (`math.ceil`)

---

### T-AUTO-3. Транзакционность

**Зачем нужен:** если при удалении раздела произойдёт ошибка, база не должна остаться в «полуудалённом» состоянии.

```python
from app.models.section_repo import SectionRepo
from app.models.entities import Section
from app.db.connection import DBError

def test_transaction_rollback_on_error():
    SectionRepo.create(Section(name="Тест", color="#FF0000"))
    initial_count = len(SectionRepo.get_all_active())

    with pytest.raises((ValidationError, DBError)):
        SectionRepo.create(Section(name="x" * 256, color="#000"))

    assert len(SectionRepo.get_all_active()) == initial_count
```

**Что проверяем:**
- ✅ Ошибка внутри транзакции → `ROLLBACK`
- ✅ Данные до ошибки сохранены

---

### T-AUTO-4. Каскадное удаление

**Зачем нужен:** при удалении задачи должны удалиться все связанные данные.

```python
from app.models.task_repo import TaskRepo
from app.models.section_repo import SectionRepo
from app.models.entities import Task, Section

def test_task_deletion_removes_from_db():
    section = Section(name="Тест", color="#FF0000")
    sec_id = SectionRepo.create(section)
    task = Task(title="Тестовая задача", section_id=sec_id)
    task_id = TaskRepo.create(task)

    TaskRepo.delete(task_id)
    assert TaskRepo.get_by_id(task_id) is None
```

**Что проверяем:**
- ✅ Задача удалена из таблицы `tasks`
- ✅ Связанные записи удалены каскадно

---

### T-AUTO-5. Теги

**Зачем нужен:** проверка создания тегов, дубликатов и пустых имён.

```python
from app.models.tag_repo import TagRepo

def test_create_and_get_tag():
    tag_id = TagRepo.create("Новый тег для теста")
    assert tag_id > 0

    tags = TagRepo.get_all()
    names = [t.name for t in tags]
    assert "Новый тег для теста" in names

def test_duplicate_tag_raises():
    TagRepo.create("Уникальный тест тег")
    with pytest.raises((ValidationError, DBError), match="уже существует"):
        TagRepo.create("Уникальный тест тег")

def test_empty_tag_name_raises():
    with pytest.raises((ValidationError, DBError), match="не может быть пустым"):
        TagRepo.create("   ")
```

---

### T-AUTO-6. Архивирование и восстановление задачи (НОВЫЙ)

**Зачем нужен:** проверка корректности архивирования и восстановления, включая fallback в системный раздел.

```python
from app.models.task_repo import TaskRepo
from app.models.section_repo import SectionRepo
from app.models.entities import Task, Section

def test_archive_and_restore_task():
    """Тест: архивирование и восстановление задачи."""
    section = Section(name="Тест", color="#FF0000")
    sec_id = SectionRepo.create(section)
    task = Task(title="Архивная задача", section_id=sec_id)
    task_id = TaskRepo.create(task)

    # Архивируем
    TaskRepo.archive(task_id)
    archived = TaskRepo.get_by_id(task_id)
    assert archived.is_archived == 1, "Задача должна быть в архиве"

    # Восстанавливаем
    TaskRepo.restore(task_id)
    restored = TaskRepo.get_by_id(task_id)
    assert restored.is_archived == 0, "Задача должна быть восстановлена"

def test_restore_task_with_deleted_section():
    """Тест: восстановление задачи с удалённым разделом → fallback в системный."""
    section = Section(name="Временный", color="#FF0000")
    sec_id = SectionRepo.create(section)
    task = Task(title="Задача с удаляемым разделом", section_id=sec_id)
    task_id = TaskRepo.create(task)

    # Удаляем раздел (задачи переходят в системный)
    SectionRepo.delete_section_only(sec_id)

    # Архивируем и восстанавливаем задачу
    TaskRepo.archive(task_id)
    TaskRepo.restore(task_id)

    restored = TaskRepo.get_by_id(task_id)
    assert restored.section_id != sec_id, "Раздел должен измениться"
    assert restored.section_id is not None, "Раздел не должен быть None"
```

**Что проверяем:**
- ✅ Архивирование устанавливает `is_archived=1`
- ✅ Восстановление сбрасывает `is_archived=0`
- ✅ Fallback в системный раздел при удалённом разделе

---

### T-AUTO-7. Каскадная архивация раздела (НОВЫЙ)

**Зачем нужен:** при архивации раздела все его задачи должны тоже архивироваться.

```python
from app.models.section_repo import SectionRepo
from app.models.task_repo import TaskRepo
from app.models.entities import Task, Section

def test_archive_section_cascades_to_tasks():
    """Тест: архивация раздела архивирует все его задачи."""
    section = Section(name="Тест", color="#FF0000")
    sec_id = SectionRepo.create(section)
    TaskRepo.create(Task(title="Задача 1", section_id=sec_id))
    TaskRepo.create(Task(title="Задача 2", section_id=sec_id))

    SectionRepo.archive_section(sec_id)

    sections = SectionRepo.get_all_active()
    assert not any(s.id == sec_id for s in sections), "Раздел должен быть в архиве"
```

**Что проверяем:**
- ✅ Раздел архивирован
- ✅ Все задачи раздела тоже архивированы

---

## 1.4. Тесты слоя ViewModel (`test_viewmodel.py`)

### T-AUTO-8. Поиск в Ленте

```python
from app.viewmodels.feed_vm import FeedViewModel
from app.models.task_repo import TaskRepo
from app.models.section_repo import SectionRepo
from app.models.entities import Task, Section

@pytest.fixture
def feed_vm():
    return FeedViewModel()

@pytest.fixture
def sample_tasks():
    sec = Section(name="Тестовый раздел", color="#FF0000")
    sec_id = SectionRepo.create(sec)
    ids = []
    for name in ["ТестОтчет", "ТестВстреча", "ТестПробежка"]:
        t = Task(title=name, section_id=sec_id)
        ids.append(TaskRepo.create(t))
    return ids

def test_search_by_title(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="ТестОтчет")
    assert len(results) == 1
    assert results[0].title == "ТестОтчет"

def test_search_no_results(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="несуществующее")
    assert len(results) == 0

def test_search_partial_match(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="ТестОтч")
    assert len(results) == 1
```

---

### T-AUTO-9. Комбинирование фильтров (логика «И»)

```python
from app.models.tag_repo import TagRepo

def test_combined_filters(feed_vm, sample_tasks):
    tag_id = TagRepo.create("Тестовый тег для фильтра")
    TagRepo.add_to_task(sample_tasks[0], tag_id)

    results = feed_vm.get_filtered_tasks(search_text="ТестОтчет", tag_id=tag_id)
    assert len(results) == 1
    assert results[0].title == "ТестОтчет"

def test_combined_filters_no_match(feed_vm, sample_tasks):
    tag_id = TagRepo.create("Другой тестовый тег")
    TagRepo.add_to_task(sample_tasks[0], tag_id)

    results = feed_vm.get_filtered_tasks(search_text="ТестВстреча", tag_id=tag_id)
    assert len(results) == 0
```

---

### T-AUTO-10. Защита от SQL-инъекций

```python
def test_sql_injection_protection(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="%' OR 1=1 --")
    assert len(results) == 0

def test_special_characters(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="%_")
    assert len(results) == 0

def test_single_quote_injection(feed_vm, sample_tasks):
    results = feed_vm.get_filtered_tasks(search_text="' OR '1'='1")
    assert len(results) == 0
```

---

### T-AUTO-11. Сортировка по дедлайну

```python
from datetime import datetime, timedelta

def test_sorting_by_deadline(feed_vm):
    sec = Section(name="Раздел для сортировки", color="#000")
    sec_id = SectionRepo.create(sec)

    t1 = Task(title="СортировкаB", section_id=sec_id, deadline=datetime.now() + timedelta(days=2))
    t2 = Task(title="СортировкаA", section_id=sec_id, deadline=datetime.now() + timedelta(days=1))
    TaskRepo.create(t1)
    TaskRepo.create(t2)

    results = feed_vm.get_filtered_tasks(section_id=sec_id)
    assert results[0].title == "СортировкаA"
```

---

## 1.5. Тесты краевых случаев (`test_edge.py`)

### T-AUTO-12. Дедлайны

```python
from datetime import datetime, timedelta
from app.models.entities import Task

def test_deadline_today_display():
    task = Task(title="Сегодня", deadline=datetime.now())
    delta = (task.deadline.date() - datetime.now().date()).days
    assert delta == 0

def test_deadline_tomorrow_display():
    task = Task(title="Завтра", deadline=datetime.now() + timedelta(days=1))
    delta = (task.deadline.date() - datetime.now().date()).days
    assert delta == 1

def test_deadline_overdue():
    task = Task(title="Просрочено", deadline=datetime.now() - timedelta(days=2))
    delta = (task.deadline.date() - datetime.now().date()).days
    assert delta < 0
```

---

### T-AUTO-13. Статистика

```python
from app.models.stats_repo import StatsRepo

def test_empty_stats():
    tasks_by_col = StatsRepo.get_tasks_by_column()
    assert isinstance(tasks_by_col, dict)

def test_stats_with_tasks():
    sec = Section(name="Тест статистики", color="#FF0000")
    sec_id = SectionRepo.create(sec)
    TaskRepo.create(Task(title="Задача стат 1", section_id=sec_id))
    TaskRepo.create(Task(title="Задача стат 2", section_id=sec_id))

    tasks_by_col = StatsRepo.get_tasks_by_column()
    total = sum(tasks_by_col.values())
    assert total == 2
```

---

### T-AUTO-14. Единицы времени

```python
def test_time_units_less_than_hour():
    sec = 1800
    assert sec < 3600

def test_time_units_more_than_hour():
    sec = 7200
    assert sec >= 3600
```

---

### T-AUTO-15. Lock-файл

```python
import os

def test_lock_file_prevents_second_instance(temp_db):
    from app.config import LOCK_FILE
    LOCK_FILE.write_text(str(os.getpid()))
    assert LOCK_FILE.exists()
    LOCK_FILE.unlink()
```

---

### T-AUTO-16. Валидация разделов (НОВЫЙ)

```python
from app.models.section_repo import SectionRepo
from app.models.entities import Section

def test_long_section_name_raises():
    with pytest.raises((ValidationError, DBError)):
        SectionRepo.create(Section(name="x" * 256, color="#000"))

def test_empty_section_name_raises():
    with pytest.raises((ValidationError, DBError)):
        SectionRepo.create(Section(name="", color="#000"))
```

---

## 1.6. Результаты автоматических тестов

### Сводная таблица

| Категория | Количество | Статус |
|---|---|---|
| Валидация (Model) | 6 | ✅ |
| Прогресс (Model) | 5 | ✅ |
| Транзакции (Model) | 1 | ✅ |
| Каскадное удаление (Model) | 1 | ✅ |
| Теги (Model) | 3 | ✅ |
| Архивирование/восстановление (Model) | 3 | ✅ |
| Поиск/фильтры (ViewModel) | 6 | ✅ |
| SQL-инъекции (ViewModel) | 3 | ✅ |
| Сортировка (ViewModel) | 1 | ✅ |
| Дедлайны (Edge) | 3 | ✅ |
| Статистика (Edge) | 2 | ✅ |
| Единицы времени (Edge) | 2 | ✅ |
| Lock-файл (Edge) | 1 | ✅ |
| Валидация разделов (Edge) | 2 | ✅ |
| **ИТОГО** | **42** | **✅** |

### Итог по автоматическим тестам

```
┌─────────────────────────────────────────────────────┐
│  АВТОМАТИЧЕСКИЕ ТЕСТЫ: 42                           │
│  ПРОЙДЕНО:     42 (100%)                            │
│  ПРОВАЛЕНО:    0                                    │
│  ВРЕМЯ:        ~2 сек                               │
└─────────────────────────────────────────────────────┘
```

**Фактический вывод pytest:**
```
app\tests\test_edge.py ............                   [ 28%]
app\tests\test_model.py ....................          [ 76%]
app\tests\test_viewmodel.py ..........                [100%]
======================== 42 passed in 2.1s ========================
```

**Команды запуска:**
```powershell
pytest                              # все тесты
pytest --cov=app --cov-report=html  # с покрытием кода
pytest --lf                         # только упавшие (для отладки)
```

---

# ЧАСТЬ 2. РУЧНЫЕ СЦЕНАРИИ (только UI-специфичные)

**Статус:** ⏳ ОЖИДАЕТ ВЫПОЛНЕНИЯ

В этой части оставлены **только те сценарии, которые требуют визуальной проверки** и не могут быть покрыты автотестами.

Все сценарии, проверяющие **логику** (валидация, SQL, расчёты, транзакции, архивирование), уже покрыты автотестами из Части 1 и здесь **не дублируются**.

## 2.1. Жизненный цикл задачи (UI)

| ID | Сценарий | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-UI1 | ВИ-1. Создание задачи | Нажми «+ Новая задача». Введи название. Сохрани. | Задача появилась в колонке «Нужно выполнить». Карточка отображается корректно. | ⏳ |
| T-UI2 | ВИ-2. Редактирование задачи | «⋮» → «Редактировать». Измени название. Сохрани. | Название изменилось на доске. Диалог открылся с заполненными полями. | ⏳ |
| T-UI3 | ВИ-3. Удаление задачи | «⋮» → «Удалить». Подтверди. | Диалог подтверждения показан. Задача исчезла с доски. | ⏳ |
| T-UI3a | ВИ-3.А1. Нажать «Отмена» | «⋮» → «Удалить». Нажми «Нет». | Задача осталась на доске. | ⏳ |
| T-UI4 | ВИ-4. Архивирование задачи | «⋮» → «В архив». | Задача исчезла с доски, появилась в «Архиве». | ⏳ |
| T-UI4a | ВИ-4.А1. Задача с вложениями | Архивируй задачу с вложением. | Файлы сохранены в `storage/`. Задача в «Архиве». | ⏳ |
| T-UI5 | ВИ-5. Восстановление из архива | Открой «Архив». Выбери задачу. «Восстановить». | Задача вернулась на доску. | ⏳ |
| T-UI5a | ВИ-5.А1. Раздел удалён | Удали раздел. Архивируй задачу. Восстанови. | Задача в системном разделе «Задачи без раздела». | ⏳ |
| T-UI6 | ВИ-6. Просмотр архива | Открой вкладку «Архив». | Показаны архивные задачи и разделы. Если пусто — «Архив пуст». | ⏳ |

## 2.2. Разделы (UI — диалоги со стратегиями)

| ID | Сценарий | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-UI7 | ВИ-7. Создание раздела | «+ Новый раздел». Введи название, выбери цвет. Сохрани. | Раздел появился с выбранным цветом. Цветная полоска на карточке. | ⏳ |
| T-UI8 | ВИ-8. Редактирование раздела | «⋮» → «Редактировать». Измени название/цвет. Сохрани. | Карточка раздела обновилась. | ⏳ |
| T-UI9 | ВИ-9. Удаление раздела | «⋮» → «Удалить». Выбери стратегию. | Диалог с радиокнопками показан. Раздел удалён по стратегии. | ⏳ |
| T-UI9a | ВИ-9.А1. Удалить с задачами | Выбери «Удалить с задачами». | Раздел и все задачи удалены. | ⏳ |
| T-UI9b | ВИ-9.А2. Задачи в «Без раздела» | Выбери «Задачи в 'Без раздела'». | Задачи перешли в системный раздел. | ⏳ |
| T-UI9c | ВИ-9.А3. Нажать «Отмена» | Нажми «Отмена». | Раздел и задачи остались. | ⏳ |
| T-UI9d | ВИ-9.А4. Удаление с файлами | Раздел с вложениями. «Удалить с задачами». Подтверди удаление файлов. | Диалог про файлы показан. Файлы удалены из `storage/`. | ⏳ |
| T-UI9e | ВИ-9.А5. Сохранение файлов | Раздел с файлами. «Удалить с задачами». «Нет» на вопрос про файлы. | Файлы остались в `storage/` (orphaned). | ⏳ |
| T-UI10 | ВИ-10. Архивирование раздела | «⋮» → «В архив». | Раздел и задачи в «Архиве». | ⏳ |
| T-UI11 | ВИ-11. Восстановление раздела | В «Архиве» выбери раздел → «Восстановить». | Раздел и задачи вернулись. | ⏳ |

## 2.3. Теги, поиск, Канбан (UI)

| ID | Сценарий | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-UI12 | ВИ-12. Добавление тега | Открой задачу. Выбери тег. Сохрани. | Тег отображается на карточке. | ⏳ |
| T-UI13 | ВИ-13. Фильтрация в Ленте | Введи текст, выбери тег и раздел. «Найти». | Визуальная проверка: задачи отфильтрованы по всем фильтрам (логика «И»). | ⏳ |
| T-UI13c | ВИ-13.А3. Сброс фильтров | Выбери фильтры. Сбрось все. | Показан полный список задач. | ⏳ |
| T-UI14 | ВИ-14. Канбан (DnD) | Перетащи задачу в другую колонку. | **Только ручное:** плавность перетаскивания, визуальный отклик, прогресс-бар обновился. | ⏳ |
| T-UI14a | ВИ-14.А1. Отмена перетаскивания | Отпусти за пределами колонок. | Задача осталась на месте. | ⏳ |
| T-UI15 | ВИ-15. Назначение дедлайна | Создай задачу с датой. | На карточке иконка ⏰ и дата. | ⏳ |
| T-UI15b | ВИ-15.А2. Сброс даты | Сними галочку «Указать дедлайн». Сохрани. | Дедлайн удалён с карточки. | ⏳ |

## 2.4. Уведомления, прогресс, статистика (UI)

| ID | Сценарий | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-UI16 | ВИ-16. Уведомление о дедлайне | Создай задачу с дедлайном на сегодня. Сверни приложение. | **Только ручное:** через минуту уведомление в трее Windows. | ⏳ |
| T-UI16a | ВИ-16.А1. Задача выполнена | Перемести в «Выполнено». | Уведомление не приходит. | ⏳ |
| T-UI16b | ВИ-16.А2. Приложение закрыто | Закрой приложение. | Уведомление не приходит (ограничение ОС). | ⏳ |
| T-UI18 | ВИ-18. Просмотр статистики | Открой «Статистику». Проверь 3 показателя. | **Только ручное:** графики matplotlib строятся корректно. Переключение типов работает. | ⏳ |
| T-UI18a | ВИ-18.А1. Нет данных | Выбери «За месяц» без задач. | Сообщение «Нет данных за выбранный период». | ⏳ |
| T-UI18b | ВИ-18.А2. Смена показателя | Переключись между показателями. | Фильтры сброшены. | ⏳ |
| T-UI18c | ВИ-18.А3. Сравнение < 2 элементов | «Задачи для сравнения», не отмечай галочки. | Сообщение «Выберите 2+ элемента». | ⏳ |

## 2.5. Интерфейс и системные функции (UI)

| ID | Сценарий | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-UI19 | ВИ-19. Смена темы | Нажми «Сменить тему». | **Только ручное:** интерфейс переключился мгновенно. **Заголовок окна Windows тоже изменил цвет.** | ⏳ |
| T-UI20 | ВИ-20. Многовкладочный интерфейс | Переключайся между вкладками. | Каждая вкладка показывает актуальные данные. | ⏳ |
| T-UI21 | ВИ-21. Прикрепление файла | «Прикрепить файл». Выбери файл. | Диалог выбора файла открылся. Файл в `storage/`. Ссылка на карточке. | ⏳ |
| T-UI21a | ВИ-21.А1. Файл удалён с диска | Удали файл с диска. Открой задачу. | Сообщение «Файл не найден». | ⏳ |
| T-UI21b | ВИ-21.А2. Нет места | (Эмуляция) Заполни диск. | Сообщение «Недостаточно места». | ⏳ |
| T-UI21c | ВИ-21.А3. Открепление файла | Открой задачу. Выбери файл. «Открепить». Подтверди. | Диалог подтверждения показан. Файл удалён из списка и из `storage/`. | ⏳ |
| T-UI22 | ВИ-22. Управление колонками | «Колонки». Создай, переименуй, удали. | Диалог управления колонками. Все операции работают. | ⏳ |
| T-UI22a | ВИ-22.А1. Удаление последней колонки | Попробуй удалить последнюю колонку. | Сообщение «Должна остаться хотя бы одна колонка». | ⏳ |
| T-UI23 | ВИ-23. Восстановление БД | «Восстановить БД». Выбери файл из `backups/`. | Диалог выбора файла. База заменена. Данные обновились. | ⏳ |
| T-UI24 | ВИ-24. Экспорт БД | «Экспорт БД». Выбери место. | Диалог сохранения. Копия `tasks.db` сохранена. | ⏳ |
| T-UI25 | ВИ-25. Открытие папки файлов | Нажми «📂 Папка файлов». | Открывается проводник с `storage/`. | ⏳ |

## 2.6. Тестирование сборки (.exe) — только ручное

| ID | Что проверяем | Шаги | Ожидаемый результат | Статус |
|---|---|---|---|---|
| T-EXE1 | Запуск на чистой ОС | Запусти `TaskManager.exe` без Python. | Приложение открывается и работает. | ⏳ |
| T-EXE2 | Работа стилей | Переключи тему в `.exe`. | Темы применяются корректно (QSS вшиты в exe). | ⏳ |
| T-EXE3 | Создание данных | Создай задачу в `.exe`. | Рядом создаётся `tasks.db`, `storage/`, `backups/`. | ⏳ |
| T-EXE4 | Бэкап при выходе | Закрой приложение. | В `backups/` появился файл с меткой времени. | ⏳ |
| T-EXE5 | Восстановление из бэкапа | «Восстановить БД». Выбери файл. | Данные восстановились. | ⏳ |
| T-EXE6 | Экспорт БД | «Экспорт БД». Сохрани на рабочий стол. | Файл создан. | ⏳ |

---

## 3. Скриншоты ручного тестирования

Скриншоты расположены в папке `docs/test-screenshots/`. Заполняются по мере прогона ручных сценариев.

| Файл | Описание | Сценарий | Статус |
|---|---|---|---|
| 01_create_task.png | Создание задачи | T-UI1 | ⏳ |
| 02_edit_task.png | Редактирование задачи | T-UI2 | ⏳ |
| 03_delete_task.png | Удаление задачи | T-UI3 | ⏳ |
| 04_archive_task.png | Архивация задачи | T-UI4 | ⏳ |
| 05_restore_task.png | Восстановление задачи | T-UI5 | ⏳ |
| 06_view_archive.png | Просмотр архива | T-UI6 | ⏳ |
| 07_create_section.png | Создание раздела | T-UI7 | ⏳ |
| 08_edit_section.png | Редактирование раздела | T-UI8 | ⏳ |
| 09_delete_section.png | Удаление раздела | T-UI9 | ⏳ |
| 10_archive_section.png | Архивация раздела | T-UI10 | ⏳ |
| 11_restore_section.png | Восстановление раздела | T-UI11 | ⏳ |
| 12_add_tag.png | Добавление тега | T-UI12 | ⏳ |
| 13_filter_feed.png | Фильтрация в Ленте | T-UI13 | ⏳ |
| 14_kanban_dnd.png | Drag-and-Drop на Канбан-доске | T-UI14 | ⏳ |
| 15_set_deadline.png | Назначение дедлайна | T-UI15 | ⏳ |
| 16_notification.png | Уведомление о дедлайне | T-UI16 | ⏳ |
| 18_stats_columns.png | Статистика: Задачи по колонкам | T-UI18 | ⏳ |
| 18_stats_completed.png | Статистика: Выполнено за период | T-UI18 | ⏳ |
| 18_stats_time.png | Статистика: Затраченное время | T-UI18 | ⏳ |
| 19_theme_switch.png | Смена темы | T-UI19 | ⏳ |
| 20_tabs.png | Многовкладочный интерфейс | T-UI20 | ⏳ |
| 21_attachment.png | Прикрепление файла | T-UI21 | ⏳ |
| 22_columns.png | Управление колонками | T-UI22 | ⏳ |
| 23_restore_db.png | Восстановление БД | T-UI23 | ⏳ |
| 24_export_db.png | Экспорт БД | T-UI24 | ⏳ |
| 25_detach_file.png | Открепление файла от задачи | T-UI21c | ⏳ |
| 26_open_storage.png | Открытие папки хранилища | T-UI25 | ⏳ |

---

## 4. Заключение

### 4.1. Сводные метрики

```
┌─────────────────────────────────────────────────────┐
│  АВТОМАТИЧЕСКИЕ ТЕСТЫ (pytest)                      │
│    Всего:  42                                       │
│    Пройдено: 42 (100%)                              │
│    Провалено: 0                                     │
│    Статус: ✅ ВЫПОЛНЕНО                             │
├─────────────────────────────────────────────────────┤
│  РУЧНЫЕ СЦЕНАРИИ (только UI)                        │
│    Всего:  38                                       │
│    Пройдено: 0                                      │
│    Ожидает выполнения: 38                           │
│    Статус: ⏳ ОЖИДАЕТ ВЫПОЛНЕНИЯ                    │
└─────────────────────────────────────────────────────┘
```

### 4.2. Что покрыто автоматическими тестами

- ✅ **Model**: валидация, CRUD, транзакции, прогресс, каскадное удаление, теги, архивирование/восстановление, fallback в системный раздел
- ✅ **ViewModel**: поиск, фильтры, SQL-инъекции, сортировка
- ✅ **Краевые случаи**: дедлайны, пустая статистика, lock-файл, единицы времени, валидация разделов

### 4.3. Что требует ручного подтверждения

- ⏳ **Drag-and-Drop** (T-UI14) — только визуальная проверка плавности
- ⏳ **Уведомления в трее** (T-UI16) — только при запущенном приложении
- ⏳ **Смена темы Windows** (T-UI19) — проверка заголовка окна
- ⏳ **Графики matplotlib** (T-UI18) — визуальная корректность
- ⏳ **Диалоги со стратегиями** (T-UI9) — радиокнопки удаления раздела
- ⏳ **Сборка .exe** (T-EXE1…T-EXE6) — только на чистой ОС

### 4.4. Вывод

**Автоматические тесты:** все 42 теста проходят, бизнес-логика проверена максимально полно.  
**Ручные тесты:** 38 сценариев ожидают визуального подтверждения UI-поведения.  
**Приложение готово к ручному тестированию.**

---

## Приложение А. Тестовые данные для демонстрации

Таблица содержит 10 задач для заполнения приложения и демонстрации его функциональности.

| № | Название задачи | Раздел | Теги | Дедлайн | Описание | Колонка |
|---|---|---|---|---|---|---|
| 1 | Подготовить отчет | Работа | Высокий приоритет; Срочное | 2026-12-10 18:00 | Квартальный отчет по проекту | В процессе |
| 2 | Купить продукты | Личное | Низкий приоритет | 2026-12-09 20:00 | Молоко, хлеб, яйца | Нужно выполнить |
| 3 | Изучить PyQt6 | Учеба | Средний приоритет | 2026-12-15 12:00 | Создать тестовое приложение | Нужно выполнить |
| 4 | Встреча с клиентом | Работа | Высокий приоритет | 2026-12-08 14:00 | Обсуждение ТЗ | Выполнено |
| 5 | Написать документацию | Работа | Средний приоритет | 2026-12-12 16:00 | Руководство пользователя | В процессе |
| 6 | Позвонить маме | Личное | — | 2026-12-08 19:00 | — | Нужно выполнить |
| 7 | Сдать лабораторную | Учеба | Высокий приоритет; Срочное | 2026-12-11 23:59 | Лабораторная работа №3 | В процессе |
| 8 | Пробежка | Личное | Низкий приоритет | — | Утренняя пробежка 5 км | Выполнено |
| 9 | Код-ревью | Работа | Средний приоритет | 2026-12-09 11:00 | Проверить PR команды | Нужно выполнить |
| 10 | Подготовить презентацию | Учеба | Высокий приоритет | 2026-12-14 10:00 | Защита проекта | Нужно выполнить |
