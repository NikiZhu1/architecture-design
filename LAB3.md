# Лабораторная работа №3. Принципы проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Жуланов Никита Сергеевич |
| **Группа** | РИС-23-2 |
| **Вариант** | Todoshi - Система автоматизированного планирования и распределения задач |
| **Ссылка на работу №1** | [ссылка](https://github.com/NikiZhu1/architecture-design/blob/main/README.md) |
| **Ссылка на работу №2** | [ссылка](https://github.com/NikiZhu1/architecture-design/blob/main/LAB2.md) |
| **Хранилище** | <ссылка> |
| **Выбранный вариант использования** | ВИ-XX [ФТ-XX] <название> |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

---

## Краткое описание выбранного варианта использования

<2–4 предложения: какой сценарий, почему выбран (наиболее насыщенный деловой
логикой), какие компоненты участвуют.>

---

## Оглавление

1. [Диаграмма контейнеров](#1-диаграмма-контейнеров)
2. [Диаграмма компонентов](#2-диаграмма-компонентов)
3. [Диаграмма последовательностей](#3-диаграмма-последовательности)
4. [Модель базы данных](#4-модель-базы-данных)
5. [Применение основных принципов разработки](#5-применение-основных-принципов-разработки)
6. [Дополнительные принципы разработки](#6-дополнительные-принципы-разработки)

---

## 1. Диаграмма контейнеров

Детализируемый контейнер: **Сервер приложения**

<img width="1765" height="782" alt="image" src="https://github.com/user-attachments/assets/8148f218-2e43-4022-a4df-a59d95556656" />

---

## 2. Диаграмма компонентов

Детализируемые компоненты: **PlanningController**, **SchedulingService**, **CalendarAdapter**, **TaskRepository**, **ScheduleRepository**, **Внешний календарь**.

<img width="1743" height="1039" alt="image" src="https://github.com/user-attachments/assets/fcb574a5-1abb-4f81-a3cd-ac6b33fade57" />

| № | Компонент | Роль | Функциональное требование | Файл с кодом |
|---|---|---|---|---|
| [1] | PlanningController | Контроллер | FR-04, FR-05 | `src/server/controllers/planning.controller.ts` |
| [2] | SchedulingService | Служба / предметная логика | FR-04, FR-05 | `src/server/services/scheduling.service.ts` |
| [3] | CalendarAdapter | Интеграция | FR-09, FR-05 | `src/server/integrations/calendar.adapter.ts` |
| [4] | TaskRepository | Хранилище | FR-02, FR-03, FR-05 | `src/server/repositories/task.repository.ts` |
| [5] | ScheduleRepository | Хранилище | FR-04, FR-06 | `src/server/repositories/schedule.repository.ts` |
| [6] | База данных (PostgreSQL) | Хранилище данных | — | `src/server/database/entities/` |
| [7] | Внешний календарь (Google Calendar API) | Внешняя система | FR-09, FR-05 | Внешний сервис, собственного файла в проекте нет |

---

## 3. Диаграмма последовательности

На диаграмме представлен вариант использования «Автоматическое планирование задач». Показано взаимодействие веб-приложения с серверными компонентами при формировании расписания с учётом задач, временных ограничений, существующих расписаний и событий из внешнего календаря.

![Диаграмма последовательности](./sequence.png)

**Пояснения к сценарию:**

Пользователь запускает планирование через веб-приложение, после чего сервер получает необходимые данные из базы данных и загружает события внешнего календаря. SchedulingService выполняет алгоритм распределения задач с учётом приоритетов и доступных временных интервалов. В точке ветвления alt проверяется, удалось ли разместить все задачи: если да, расписание сохраняется в базе данных и возвращается клиенту с кодом 200 OK, если нет, клиент получает код 409 Conflict и список неразмещённых задач. Веб-приложение отображает полученный результат пользователю.

---

## 4. Модель базы данных

![Базы данных](./er.png)

**Пояснения:**

На ER-диаграмме представлены сущности Users, ToDos, TimePlans, ScheduledTasks, UserCalendars и TimeSlots, которые отвечают за хранение пользователей, задач, планов и расписания. Связи между ними разделяют исходные задачи, созданные пользователем, и задачи, уже распределённые по временным интервалам. Также хранятся настройки календаря и доступные периоды для планирования. Кратности связей определяются тем, что один пользователь может иметь несколько задач, календарей и планов, а один план может включать несколько запланированных задач.

---

## 5. Применение основных принципов разработки

В проекте нет классов с точными именами `PlanningController`, `SchedulingService`, `CalendarAdapter`, `TaskRepository`, `ScheduleRepository`. Их функциональные аналоги:

- `ToDoController` — контроллер планирования;
- `ToDoPlanningService` — сервис планирования;
- `UserCalendarService` — адаптация и обработка календарей;
- `ToDoRepository` — хранилище задач;
- `ScheduledTaskRepository` — хранилище запланированных сегментов.

### 5.1 KISS — «делай проще»

**Где:** `WebApplication1/Controllers/ToDoController.cs`.

```csharp
[HttpPost("plan")]
public async Task<IActionResult> PlanAsync(
    [FromBody] List<PlanningEventDto>? events,
    [FromQuery] string? timeZoneId = null)
{
    var authorizedUserId = GetAuthorizedUserId();
    if (authorizedUserId is null)
        return Unauthorized("Invalid token");

    var planningEvents = events?
        .Select(x => new PlanningCalendarEvent(
            x.Title,
            x.Start,
            x.End))
        .ToList();

    var result = await toDoPlanningService.PlanAsync(
        authorizedUserId.Value,
        timeZoneId,
        planningEvents);

    return Ok(result);
}
```

**Что даёт:** контроллер выполняет только проверку пользователя, преобразование DTO и вызов сервиса. Сложная логика планирования не смешивается с обработкой HTTP-запроса.

### 5.2 YAGNI — «не понадобится — не делай»

**Где:** `WebApplication1/BusinessLogic/Services/UserCalendarService.cs`.

```csharp
private static string NormalizeFormat(string format)
{
    if (string.IsNullOrWhiteSpace(format))
        throw new ArgumentException("Format is required.");

    var normalized = format.Trim().ToLowerInvariant();

    if (normalized != IcsFormat && normalized != GoogleFormat)
        throw new ArgumentException(
            "Format must be either 'ics' or 'google'.");

    return normalized;
}
```

**Что даёт:** сервис поддерживает только реально необходимые форматы календарей — `ics` и `google`. Код не содержит преждевременных адаптеров для форматов, которые пока не используются.

### 5.3 DRY — «не повторяйся»

**Где:** `WebApplication1/JsonConverters/FlexibleDateTimeJsonConverters.cs`.

```csharp
public sealed class FlexibleNullableDateTimeJsonConverter
    : JsonConverter<DateTime?>
{
    private readonly FlexibleDateTimeJsonConverter _inner = new();

    public override DateTime? Read(
        ref Utf8JsonReader reader,
        Type typeToConvert,
        JsonSerializerOptions options)
    {
        if (reader.TokenType == JsonTokenType.Null)
            return null;

        return _inner.Read(
            ref reader,
            typeof(DateTime),
            options);
    }

    public override void Write(
        Utf8JsonWriter writer,
        DateTime? value,
        JsonSerializerOptions options)
    {
        if (value is null)
        {
            writer.WriteNullValue();
            return;
        }

        _inner.Write(writer, value.Value, options);
    }
}
```

**Что даёт:** логика разбора дат находится в одном `FlexibleDateTimeJsonConverter`. Nullable-конвертер повторно использует её вместо копирования всех форматов и правил парсинга.

### 5.4 SRP — принцип единственной ответственности

**Где:** `WebApplication1/DataAccess/Repositories/ToDoRepository.cs`.

```csharp
internal class ToDoRepository(AppContext context)
    : IToDoRepository
{
    public async Task AddAsync(ToDo toDo)
    {
        await context.ToDos.AddAsync(toDo);
        await context.SaveChangesAsync();
    }

    public async Task<ToDo?> GetByIdAsync(int id)
    {
        return await context.ToDos
            .FirstOrDefaultAsync(x => x.Id == id);
    }

    public async Task<IEnumerable<ToDo>> GetByUserIdAsync(int userId)
    {
        return await context.ToDos
            .Where(x => x.UserId == userId)
            .ToListAsync();
    }
}
```

**Что даёт:** `ToDoRepository` отвечает только за сохранение и чтение задач через Entity Framework Core. Бизнес-правила планирования и проверка прав пользователей находятся в других слоях.

### 5.5 OCP — принцип открытости/закрытости

**Где:** `WebApplication1/Controllers/ToDoController.cs` и `BusinessLogic/Services/Interfaces/IToDoPlanningService.cs`.

```csharp
public class ToDoController(
    IToDoService toDoService,
    ITimePlanService timePlanService,
    IToDoPlanningService toDoPlanningService)
    : ControllerBase
{
    [HttpPost("plan")]
    public async Task<IActionResult> PlanAsync(
        [FromBody] List<PlanningEventDto>? events,
        [FromQuery] string? timeZoneId = null)
    {
        var planningEvents = events?
            .Select(x => new PlanningCalendarEvent(
                x.Title,
                x.Start,
                x.End))
            .ToList();

        var result = await toDoPlanningService.PlanAsync(
            GetAuthorizedUserId()!.Value,
            timeZoneId,
            planningEvents);

        return Ok(result);
    }
}
```

```csharp
public interface IToDoPlanningService
{
    Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default);
}
```

**Что даёт:** контроллер закрыт от изменений при добавлении нового алгоритма планирования. Можно создать другую реализацию `IToDoPlanningService`, не изменяя код контроллера.

### 5.6 LSP — принцип подстановки Барбары Лисков

**Где:** `DataAccess/Repositories/Interfaces/IScheduledTaskRepository.cs` и `DataAccess/Repositories/ScheduledTaskRepository.cs`.

```csharp
public interface IScheduledTaskRepository
{
    Task AddAsync(ScheduledTask scheduledTask);
    Task AddRangeAsync(IEnumerable<ScheduledTask> scheduledTasks);
    Task UpdateAsync(ScheduledTask scheduledTask);
    Task DeleteAsync(int id);
    Task DeleteByIdsAsync(IEnumerable<int> ids);
    Task<ScheduledTask?> GetByIdAsync(int id);
    Task<IEnumerable<ScheduledTask>> GetByTaskIdAsync(int taskId);
}
```

```csharp
internal class ScheduledTaskRepository(AppContext context)
    : IScheduledTaskRepository
{
    public async Task<ScheduledTask?> GetByIdAsync(int id)
    {
        return await context.ScheduledTasks
            .FirstOrDefaultAsync(x => x.Id == id);
    }

    public async Task<IEnumerable<ScheduledTask>> GetByTaskIdAsync(
        int taskId)
    {
        return await context.ScheduledTasks
            .Where(x => x.TaskId == taskId)
            .ToListAsync();
    }
}
```

**Что даёт:** `ScheduledTaskRepository` можно подставить вместо любой другой реализации `IScheduledTaskRepository`. Клиенты работают с контрактом репозитория и не зависят от конкретного способа хранения данных.

### 5.7 ISP — принцип разделения интерфейсов

**Где:** `BusinessLogic/Services/Interfaces/IToDoPlanningService.cs` и `ITimeSlotService.cs`.

```csharp
public interface IToDoPlanningService
{
    Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default);
}
```

```csharp
public interface ITimeSlotService
{
    Task AddAsync(TimeSlot timeSlot);
    Task<bool> UpdateAsync(TimeSlot timeSlot);
    Task<bool> DeleteAsync(int id);
    Task<TimeSlot?> GetByIdAsync(int id);
    Task<IEnumerable<TimeSlot>> GetByTimePlanIdAsync(int timePlanId);
}
```

**Что даёт:** разные клиенты зависят только от узких интерфейсов своей области. Планировщику не требуется подключать методы работы со слотами, а потребителю временных слотов — методы планирования задач.

### 5.8 DIP — принцип инверсии зависимостей

**Где:** `WebApplication1/BusinessLogic/Services/ToDoPlanningService.cs`.

```csharp
internal sealed class ToDoPlanningService(
    IToDoRepository toDoRepository,
    ITimeSlotRepository timeSlotRepository,
    IScheduledTaskRepository scheduledTaskRepository)
    : IToDoPlanningService
{
    public async Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default)
    {
        var allToDos =
            (await toDoRepository.GetByUserIdAsync(userId)).ToList();

        var existingScheduled =
            (await scheduledTaskRepository
                .GetByTaskIdsAsync(allToDos.Select(x => x.Id)))
            .ToList();

        // Алгоритм планирования...
    }
}
```

```csharp
serviceCollection.AddScoped<IToDoRepository, ToDoRepository>();
serviceCollection.AddScoped<ITimeSlotRepository, TimeSlotRepository>();
serviceCollection.AddScoped<IScheduledTaskRepository,
    ScheduledTaskRepository>();
```

**Что даёт:** бизнес-логика зависит от абстракций репозиториев, а не от Entity Framework Core или конкретной базы данных. Реализацию можно заменить, например на тестовую или работающую с другим хранилищем.

---

## 6. Дополнительные принципы разработки

### 6.1 BDUF — масштабное проектирование прежде всего

**Что это:** <1–2 предложения.>
**Применимость в проекте:** <…>
**Заключение:** применяем либо отклоняем, потому что <…>.

### 6.2 SoC — разделение ответственности

**Что это:** <…>
**Применимость в проекте:** <…>
**Заключение:** <…>.

### 6.3 MVP — минимально жизнеспособный продукт

**Что это:** <…>
**Применимость в проекте:** <…>
**Заключение:** <…>.

### 6.4 PoC — доказательство концепции

**Что это:** <…>
**Применимость в проекте:** <…>
**Заключение:** <…>.
